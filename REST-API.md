Normally you use the `wr` sub-commands on the command line or status web interface to interact with wr's job queue.
Alternatively you could write your own clients in go, using the jobqueue API directly. This would give you the maximum performance and the full feature set.

For clients written in other languages, however, you can use wr's REST API, sending and receiving JSON over HTTP. The REST API is quite limited at the moment. If you find you need more functionality, please submit an issue.

# Quick Start

Add jobs to the queue with some defaults for the properties:

``` console
$ wr manager start
info: wr manager started on localhost:46407, pid 9046
info: wr's web interface can be reached at http://localhost:46408
$ curl -H "Content-Type: application/json" -X POST -d '[{"cmd":"sleep 5 && echo mymsg && false","memory":"5M"},{"cmd":"sleep 5","cpus":1}]' 'http://localhost:46408/rest/v1/jobs/?rep_grp=myid&cpus=2&memory=3G&time=5s'
[{"Key":"58cef10e7a340c3b7fa09ea304a3cb98","RepGroup":"myid","DepGroups":null,"Dependencies":null,"Cmd":"sleep 5 && echo mymsg && false","State":"ready","Cwd":"","CwdBase":"/tmp","HomeChanged":false,"Behaviours":"","Mounts":"","ExpectedRAM":5,"ExpectedTime":5,"RequestedDisk":0,"Cores":2,"PeakRAM":0,"Exited":false,"Exitcode":0,"FailReason":"","Pid":0,"Host":"","Walltime":0,"CPUtime":0,"Started":-62135596800,"Ended":-62135596800,"StdErr":"","StdOut":"","Attempts":0,"Similar":0},{"Key":"ea4266bc0fc7dd493caeb2fff1963e4a","RepGroup":"myid","DepGroups":null,"Dependencies":null,"Cmd":"sleep 5","State":"ready","Cwd":"","CwdBase":"/tmp","HomeChanged":false,"Behaviours":"","Mounts":"","ExpectedRAM":3072,"ExpectedTime":5,"RequestedDisk":0,"Cores":1,"PeakRAM":0,"Exited":false,"Exitcode":0,"FailReason":"","Pid":0,"Host":"","Walltime":0,"CPUtime":0,"Started":-62135596800,"Ended":-62135596800,"StdErr":"","StdOut":"","Attempts":0,"Similar":0}]
```

[ 5 seconds later... ]

Get the status of all incomplete jobs:

``` console
$ curl http://localhost:46408/rest/v1/jobs/
[{"Key":"58cef10e7a340c3b7fa09ea304a3cb98","RepGroup":"myid","DepGroups":null,"Dependencies":null,"Cmd":"sleep 5 && echo mymsg && false","State":"buried","Cwd":"/wr_cwd/5/8/c/ef10e7a340c3b7fa09ea304a3cb98230367222/cwd","CwdBase":"/tmp","HomeChanged":false,"Behaviours":"","Mounts":"","ExpectedRAM":100,"ExpectedTime":1800,"RequestedDisk":0,"Cores":2,"PeakRAM":5,"Exited":true,"Exitcode":1,"FailReason":"command exited non-zero","Pid":32051,"Host":"vr-2-2-02","Walltime":5.004527953,"CPUtime":0,"Started":1505901690,"Ended":1505901695,"StdErr":"","StdOut":"","Attempts":1,"Similar":0}]
```

Get the status of all jobs within a given reporting group:

``` console
$ curl 'http://localhost:46408/rest/v1/jobs/myid?std=true'
[{"Key":"58cef10e7a340c3b7fa09ea304a3cb98","RepGroup":"myid","DepGroups":null,"Dependencies":null,"Cmd":"sleep 5 && echo mymsg && false","State":"buried","Cwd":"/wr_cwd/5/8/c/ef10e7a340c3b7fa09ea304a3cb98230367222/cwd","CwdBase":"/tmp","HomeChanged":false,"Behaviours":"","Mounts":"","ExpectedRAM":100,"ExpectedTime":1800,"RequestedDisk":0,"Cores":2,"PeakRAM":5,"Exited":true,"Exitcode":1,"FailReason":"command exited non-zero","Pid":32051,"Host":"vr-2-2-02","Walltime":5.004527953,"CPUtime":0,"Started":1505901690,"Ended":1505901695,"StdErr":"","StdOut":"mymsg","Attempts":1,"Similar":0},{"Key":"ea4266bc0fc7dd493caeb2fff1963e4a","RepGroup":"myid","DepGroups":null,"Dependencies":null,"Cmd":"sleep 5","State":"complete","Cwd":"/wr_cwd/e/a/4/266bc0fc7dd493caeb2fff1963e4a112429081/cwd","CwdBase":"/tmp","HomeChanged":false,"Behaviours":"","Mounts":"","ExpectedRAM":100,"ExpectedTime":1800,"RequestedDisk":0,"Cores":1,"PeakRAM":6,"Exited":true,"Exitcode":0,"FailReason":"","Pid":32054,"Host":"vr-2-2-02","Walltime":5.00431672,"CPUtime":0,"Started":1505901690,"Ended":1505901695,"StdErr":"","StdOut":"","Attempts":1,"Similar":0}]
```

Get the status of particular jobs by their Keys:

``` console
$ curl 'http://localhost:46408/rest/v1/jobs/58cef10e7a340c3b7fa09ea304a3cb98,ea4266bc0fc7dd493caeb2fff1963e4a'
[{"Key":"58cef10e7a340c3b7fa09ea304a3cb98","RepGroup":"myid","DepGroups":null,"Dependencies":null,"Cmd":"sleep 5 && echo mymsg && false","State":"buried","Cwd":"/wr_cwd/5/8/c/ef10e7a340c3b7fa09ea304a3cb98230367222/cwd","CwdBase":"/tmp","HomeChanged":false,"Behaviours":"","Mounts":"","ExpectedRAM":100,"ExpectedTime":1800,"RequestedDisk":0,"Cores":2,"PeakRAM":5,"Exited":true,"Exitcode":1,"FailReason":"command exited non-zero","Pid":32051,"Host":"vr-2-2-02","Walltime":5.004527953,"CPUtime":0,"Started":1505901690,"Ended":1505901695,"StdErr":"","StdOut":"mymsg","Attempts":1,"Similar":0},{"Key":"ea4266bc0fc7dd493caeb2fff1963e4a","RepGroup":"myid","DepGroups":null,"Dependencies":null,"Cmd":"sleep 5","State":"complete","Cwd":"/wr_cwd/e/a/4/266bc0fc7dd493caeb2fff1963e4a112429081/cwd","CwdBase":"/tmp","HomeChanged":false,"Behaviours":"","Mounts":"","ExpectedRAM":100,"ExpectedTime":1800,"RequestedDisk":0,"Cores":1,"PeakRAM":6,"Exited":true,"Exitcode":0,"FailReason":"","Pid":32054,"Host":"vr-2-2-02","Walltime":5.00431672,"CPUtime":0,"Started":1505901690,"Ended":1505901695,"StdErr":"","StdOut":"","Attempts":1,"Similar":0}]
```

# GET /rest/v1/jobs/

Gets the status of jobs in the queue. With no identifier supplied, gets the status of all incomplete jobs in the queue. Alternatively, suffix a comma-separated list of identifiers (job rep groups or keys) to get the status of those jobs only (including complete ones).

Possible url query parameters are:

* **std=true** : retrieve any stdout/err of failed jobs
* **limit=[int]** : group similar jobs together to reduce the number of objects returned, showing this number of jobs per group
* **state=[delayed|ready|reserved|running|buried|dependent|complete]** : only get the status of jobs in this state (ignored if using job keys for identifiers)
