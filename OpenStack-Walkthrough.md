For an example of using wr to do some real work in an OpenStack+S3 environment,
this walkthrough shows how you would carry out the "Worked Example" given at the
bottom of http://www.htslib.org/workflow.

Prerequisites: A linux machine that has API access to an OpenStack environment
and that can also reach an S3-like object store which is also accessible within
that OpenStack environment. s3cmd (or some other tool capable of creating
buckets and adding files to your S3) also needs to be installed on your linux
machine.

## Install wr

First install the latest version of wr on your local linux machine:

    mkdir wr
    cd wr
    curl -s -L https://github.com/VertebrateResequencing/wr/releases/latest | egrep -o '/VertebrateResequencing/wr/releases/download/v[0-9\.]*/wr-linux-x86-64.zip' | head -n 1 | wget --base=http://github.com/ -q -i - -O wr.zip
    unzip wr.zip

## Configuration

### S3

Create a standard `~/.s3cfg` file with your S3 credentials in it, if you don't
already have one. It might look like:

    [default]
    access_key = YOURACCESSKEY
    secret_key = yoursecretkey
    encrypt = False
    host_base = cog.sanger.ac.uk
    host_bucket = %(bucket)s.cog.sanger.ac.uk
    use_https = True

Ask your S3 administrator for the correct values to fill in here. (The host_*
values in the example above are only suitable for use within the Sanger
Institute).

### OpenStack

Ask your OpenStack administrator for details on how to access your "Horizon"
web interface to OpenStack, for which you'll need a user name and password.

Once logged in, go to the "Compute" tab, then the "Access & Security" tab and
finally the "API Access" tab. From there click the "Download OpenStack RC File"
button. Transfer this file to your linux machine if necessary and source it.
This might look like:

    source ~/[tenancyname]-openrc.sh

It might ask you to enter the same password you used to log in to the web
interface.

Having sourced the file, the necessary OpenStack environment variables will be
available to wr when it needs them later.

### wr

wr's default configuration values may be good enough, but you should ask your
OpenStack/ system administrator if there are any DNS IPs you should use in
particular, or if you should only use certain OpenStack "flavors". You also need
to be aware of the names of images that are available in your OpenStack
installation, and of the username needed to log in to them.

Since all of these installation-specific things typically don't change, it is
convenient to set the appropriate values in wr's config file.

Start by copying the default config file to where wr will find it:

    cp wr_config.yml ~/.wr_config.yml

Then look through it and edit any values as necessary. For example, you might
change these ones:

    cloudflavor: "^m.*$"
    clouddns: "172.18.255.1,172.18.255.2,172.18.255.3"
    cloudos: "Ubuntu Xenial"
    clouduser: "ubuntu"
    cloudram: 2048

Now when wr creates OpenStack instances for you, they will by default be running
your Ubuntu Xenial image, have at least 2GB of ram, only use flavours that start
with the letter 'm', and use the given IP addresses to resolve DNS requests
(those in the above example are only suitable for use within the Sanger
Institute).

## Upload input data to S3

If you don't already have a "bucket" (root folder) to store your data in S3, use
a tool like s3cmd to create one, eg.:

    s3cmd mb s3://mybucket

Note that bucket names need to be globally unique and its best if you stick to
just letters and numbers (avoid any punctuation characters).

S3 is an object store and has no concept of POSIX-style directories. However we
can fake having directories by uploading objects (files) with forward slashes
in their name.

For wr's benefit we'll first "create" inputs and outputs directories in your
bucket (hopefully this won't be necessary in future versions of wr):

    touch .dir
    s3cmd put .dir s3://mybucket/inputs/.dir
    s3cmd put .dir s3://mybucket/outputs/.dir
    rm .dir

Instead of using s3cmd again to put our input files in to the inputs directory,
we'll take the opportunity to practice using wr's mounts:

    ./wr mount --mounts '[{"Targets":[{"Path":"mybucket/inputs","Write":true}]}]' &

Now we'll cd to the mount point we just created and run the commands to get our
input data:

    cd mnt
    curl ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR507/SRR507778/SRR507778_1.fastq.gz | gzip -d | head -100000 > y1.fastq
    curl ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR507/SRR507778/SRR507778_2.fastq.gz | gzip -d | head -100000 > y2.fastq
    curl ftp://ftp.ensembl.org/pub/current_fasta/saccharomyces_cerevisiae/dna/Saccharomyces_cerevisiae.R64-1-1.dna_sm.toplevel.fa.gz | gzip -d > yeast.fasta
    cd ..

Don't forget to un-mount!

    fg
    <ctrl-c>

We can confirm our input data is in our S3 bucket by checking with s3cmd:

    s3cmd ls s3://mybucket/inputs/

(NB: You should test upload performance from your local linux machine to S3
compared to from an OpenStack instance to S3. The latter may be much faster, and
so you might choose to do your uploading of data using wr within OpenStack. This
is the case at the Sanger Institute.)

## Deploy wr to the cloud

    ./wr cloud deploy

This command will create a whole bunch of resources in OpenStack for you,
including a network, security group, security key and 1 initial server, on which
wr is installed and wr's queue manager is started. It gives you a URL you can
visit in your browser to see wr's status web interface. It also gives you the
IP address of the OpenStack instance it created.

### Figure out how to install your desired software

Before we can run our analysis, we will need to install our analysis software
on the OpenStack instances that wr brings up. In our case, we need samtools and
bwa.

First ssh to the instance that wr created for us, using the ip address it told
us about:

    ssh -i ~/.wr_production/cloud_resources.openstack.key ubuntu@[ipaddress]

Now check to see if our default image happens to have our software already
installed:

    which samtools
    which bwa

If these don't return paths to the executables, you'll have to figure out how to
install the software, and make note of what you did. For samtools and bwa, these
commands worked on the image I was using:

    sudo apt-get update
    sudo apt-get install -y gcc make autoconf zlib1g-dev libbz2-dev liblzma-dev libncurses5-dev
    wget "https://github.com/samtools/samtools/releases/download/1.4/samtools-1.4.tar.bz2"
    tar -xvjf samtools-1.4.tar.bz2
    rm samtools-1.4.tar.bz2
    cd samtools-1.4
    ./configure
    make
    sudo make install
    cd
    rm -fr samtools-1.4

    wget "https://downloads.sourceforge.net/project/bio-bwa/bwa-0.7.15.tar.bz2?r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fbio-bwa%2Ffiles%2F&ts=1492592278&use_mirror=netcologne" -O bwa-0.7.15.tar.bz2
    tar -xvjf bwa-0.7.15.tar.bz2
    cd bwa-0.7.15
    make
    sudo mv bwa /usr/local/bin/
    cd
    rm -fr bwa*

Record all these commands in a file on your local linux machine, eg. by putting
them in a text file called `software_install.sh`.

(Alternatively, if it is a time consuming install process, you might use Horizon
to create a new image based on this OpenStack instance, that you'd use
subsequently like `wr cloud deploy --os myimage`.)

Exit from the OpenStack server:

    exit

Now destroy all the OpenStack resourced previously created by the deploy:

    ./wr cloud teardown

And then deploy again but this time using your software installation script:

    ./wr cloud deploy -s software_install.sh

(In future versions of wr it will make more sense to have a generic deployment with no extra software installed with -s, and instead when you later add commands that need certain software, you'll be able to specify on a per-command basis to use a certain software installation script.)

## Add your commands

At it's heart, wr is a job (command) queue. You add jobs to its queue, and then
wr does whatever is necessary to run your jobs on the available compute
resources. In our case, having done a cloud deployment, that means wr will spawn
new OpenStack instances (picking the cheapest flavor capable of running the
command) to run the commands we queue up, and then when the commands complete wr
will terminate those instances (known as auto scaling up and down).

In this walkthrough we have some samtools and bwa commands we want to run. Some
of the intermediate files produced along the way to the final output files could
be useful in the future, so we'd want to keep them. Because of this we can think
of our work as being formed of multiple steps:

1. Produce a samtools reference index
2. Produce a bwa reference index
3. Align a particular pair of fastqs with bwa mem, sort with samtools, convert
   to cram with samtools

Steps 1 and 2 are independent, while step 3 can only proceed once steps 1 and 2
have completed.

To achieve this work flow we will make use of wr's dependency features, along
with its built-in S3 mounting capability.

(In production you might generate the more complicated wr add JSON and specify
all your commands in one go, but for this walk through we'll break this out in
to 3 separate calls to `wr add` so we can use the simpler command line options.
When naming your dependency groups you should also think about the future and
try to come up with names unique to this workflow.)

Add the command for step 1:

    echo "samtools faidx yeast.fasta" | ./wr add -m 4G -i step1 -g samtools.faidx.yeast -e samtools.faidx.yeast --mounts '[{"Targets":[{"Path":"mybucket/inputs","Write":true}]}]'

To explain the options given to `./wr add`:

* `-m 4G` is our way of specifying that we think `samtools faidx` might need 4GB of memory to run. (If wr learns and knows better it will ignore this.)
* `-i step1` is purely for display purposes: this command will show on the status webpage under the 'step1' heading.
* `-g samtools.faidx.yeast` lets us specify a resource requirements group on which wr's resource usage learning will act. The next time we add any command with this same `-g`, wr will take in to account the actual resources used when it ran previous commands with that `-g`. We choose a name that we think we could use again on future commands, and that is specific enough that those future commands are likely to have the same resource requirements.
* `-e samtools.faidx.yeast` lets us specify a dependency group. Other commands (such as our step 3 command, see later) will be able to refer to this group name to become dependent on this command completing.
* `--mounts` takes the same value we used before when we used `./wr mount` to upload the input data. For this command, for convenience, we want the output files to be stored along side the reference fasta file.

Add the command for step 2 (you don't have to wait for step 1 to complete):

    echo "bwa index yeast.fasta" | ./wr add -m 4G -i step2 -g bwa.index.yeast -e bwa.index.yeast --mounts '[{"Targets":[{"Path":"mybucket/inputs","Write":true}]}]'

Add the command for step 3 (agin, you don't have to wait):

    echo "bwa mem yeast.fasta y1.fastq y2.fastq | samtools sort -O bam -l 0 -T /tmp - | samtools view -T yeast.fasta -C -o yeast.cram -" | ./wr add -m 4G -i step3 -g bwatocram.yeast -d "samtools.faidx.yeast,bwa.index.yeast\tgroups" --mounts '[{"Targets":[{"Path":"mybucket/inputs"},{"Path":"mybucket/outputs","Write":true}]}]'

To explain some of these `./wr add` options:

* We don't bother setting an `-e` option since no commands in our workflow depend on this. Though, perhaps we ought to plan for the future and imagine that we might want to add commands that do depend on this, in which case we should add an `-e` option after all.
* `-d "samtools.faidx.yeast,bwa.index.yeast\tgroups"` is how we specify that this command should wait until steps 1 and 2 complete.
* The `--mounts` option here multiplexes 2 of our s3 bucket "directories" together. The first is our inputs directory, which is read-only. The second is our outputs directory, where we specify "Write":true. Any writes that our command carries out will end up in this S3 directory. (Reads could come from either, preferring those paths specified earliest.)

Now watch wr's status web page (or use `./wr status`) to monitor your commands
as they get run.

You'll note that (depending on the speed of spawning another OpenStack instance)
steps 1 and 2 run simultaneously while step 3 waits in 'dependent' state until
they both complete, before it too starts to run.

wr will learn how much memory step 3 actually takes, so the next time you add a
command with `-g bwatocram.yeast -m 4G`, it will consider the real value instead
of 4GB (unless you also set `-o 2`), and potentially run the command on a
cheaper flavor.

Once complete, if you don't plan on doing any more work soon, teardown so you're
not wasting resources:

    ./wr cloud teardown

Confirm that your result cram is available:

    s3cmd ls s3://mybucket/outputs/