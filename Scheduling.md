When you add jobs to wr, the manager schedules those jobs to be run in your compute environment using the requested job scheduler. Below is an outline of what actually happens under the hood, using the OpenStack scheduler as an example (the OpenStack scheduler happens to be wr code run by the manager process).

## wr add

When you run `wr add`, your commands become "jobs" that are added to a job queue, with a reservation group based on your command's resource requirements. This job queue is held in memory by the manager.

(As a failsafe, the state of jobs is also recorded on disk in an ACID transactional embedded database, which is also where completed jobs are stored permanently.)

## wr manager

The manager constantly takes these actions:

1. When jobs become "ready" in the queue (eg. as soon as they're first added), count how many are in each reservation group (possibly altering that first if resource usage learning is in place), and ask the scheduler to schedule that many `wr runner --server <ip of manager's host:manager's port> --scheduler_group <reservation group>` commands.

2. In case something silently goes wrong with scheduler/runners, arrange to force a repeat of this after 1min even if no new jobs get added (working on jobs still "ready" in the queue at that time).

## OpenStack scheduler (based on the local scheduler)

The local scheduler has its own independent queue. When a schedule request comes in from the manager, it queues that request in the form "this command needs to be run X times, and needs Y resources", updating X if a new schedule request comes in for a command already in the queue. Recall that "this command" is a `wr runner` command, not one of the commands you added with `wr add`.

The priority of items in the queue is based on how "large" Y is: the max of the percentage of available memory it needs and percentage of cpus it needs.

It takes these actions:

1. Fail the schedule request if Y resources do not exist in the whole system.

2. Start an automated process that regularly (every 1min) processes the queue.

3. Process the queue in response to the regular event, or a new schedule request (if not currently processing; if we are, arrange that the processing will be immediately triggered once after current processing ends).

Processing the queue involves:

1. At most every 1 min, check that all OpenStack servers we have spawned and expect to be up, can still be ssh'd to, trigger user warnings if not (and remove user warnings if things get better).
2. Loop through commands in the queue in priority order:
* End loop if we've considered every command in the queue.
* If we are already running >=X of this command, loop again.
* Figure out how many Y sized things can fit into remaining resources, based on known quota limits and how much we're currently using or have allocated that we will use.
* If there's no more space for this Y, loop again.
* Initiate the running of this command X times.
* Wait for that running process to allocate or actually use Y resources (but not for the command to finish running, or even start running).
* Keep looping.

To run a command with Y resource requirements:

1. Check existing ssh-able servers to see if they have space for Y.
2. If 1 has, allocate that Y resources are now used on that server, and run the command on that server in an ssh session.
3. Otherwise, see if there's space on a sever we have queued to spawn, and if so assign it to that "standin" server.
4. Otherwise, figure out the cheapest flavor that supports Y, and spawn a new server, except that we wait for prior spawn requests to complete first, forming a spawn queue.
5. When a server has spawned (but not yet finished powering up), trigger the spawning of the next server in the queue.
6. Wait for boot up, run user boot script, copy over wr executable.
7. Allocate this job and any standin jobs to this server, then run the command via an ssh session.

## wr runner

Now we're in the sitation that the scheduler has started to run `wr runner` on an OpenStack server somewhere.

It takes these actions:

1. Connect to the manager, using our knowledge of its IP:port.
2. Reserve the next highest priority job in the manager's job queue that has this runner's --scheduler_group as its reservation group.
3. Run the command line, send a message to the manager to note that the job has started to run, keep track of memory and disk usage, and regularly contact the manager to "touch" the job being executed.
4. When the command exits, tell the manager about its final state.
5. Reserve another job and loop back to 3. Exit if there are no more jobs in the group after waiting for 2 seconds.

## wr manager

Back on the manager, when a runner reserves a job, it becomes "reserved" in the manager's queue, which starts a countdown. When the runner sends the message that it started to run the command, it becomes "running" in the manager's queue. When the countdown finishes, the jobs is considered "lost". The countdown is restarted every time the runner "touches" the job.

When a job is lost, if the runner manages to eventually touch it again (eg. it couldn't during the countdown due to a temporary networking issue), it will go back to "running" state automatically.

When lost, you will see it lost in status and can investigate. If it is permanently lost (eg. the OpenStack server it was running on simply doesn't exist anymore, or has suffered a kernel panic or similar), you can confirm the job is dead, which buries it. Then you can retry when desired.

## OpenStack scheduler

Back in the OpenStack scheduler code, when all the commands it ran via ssh sessions on a spawned server exit (ie. when all those runners can no longer find matching jobs in the manager's queue), a countdown is started (of length equal to the --cloud_keepalive argument to `wr manager start`), and on completion the server is destroyed, which is how scale down occurs.

When a single command exits, the scheduler deallocates Y resources from it and triggers a processing of the queue, which will now see the free space on the server and have the potential to run a new command there.