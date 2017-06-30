# Welcome to the wr wiki!

The [README.md](https://github.com/VertebrateResequencing/wr/blob/master/README.md) contains a basic starting guide for using `wr`, and as explained there, `wr` itself has detailed help texts for advanced usage.

## Gotchas

Using `wr` with OpenStack requires that you source your openstack rc file; see `wr cloud deploy -h`. One thing mentioned there and worth reiterating is that any URLs in the rc file should be IP addresses, not host names.

`wr cloud deploy` has a default `--os`, but it may not be suitable for your particular installation of OpenStack. Don't forget that you can change the default by setting cloudos in your `wr` config file.

If you run in to problems, the first thing to do is check your log file. By default this will be `~/.wr_production/log` (or log.openstack for a cloud deployment).

### Sanger

If you're at the Sanger Institute and want to use `wr` with OpenStack, you'll need to use a flavor regex of:

> ^m.*$

You'll probably also want to use Sanger's DNS IPs, to resolve local domains.

It'll be easiest if you set these and other cloud options in your config file (~/.wr_config.yml):

    cloudflavor: "^m.*$"
    clouddns: "172.18.255.1,172.18.255.2,172.18.255.3"
    # (the following are the defaults and don't need to be set)
    cloudcidr: "192.168.0.0/18"
    cloudgateway: "192.168.0.1"
    cloudos: "Ubuntu Xenial"
    clouduser: "ubuntu"
    cloudram: 2048

If you use docker, you will have to configure it to not conflict with the Sanger's network or the network that wr will create for you. For example, the script you supply to `wr cloud deploy --script` might start:

    sudo mkdir -p /etc/docker/
    sudo bash -c "echo '{ \"bip\": \"192.168.3.3/24\", \"dns\": [\"8.8.8.8\",\"8.8.4.4\"], \"mtu\": 1380 }' > /etc/docker/daemon.json"
    [further commands for installing docker]

## S3 Mounts

`wr add` has a --mounts option that lets you mount S3 buckets prior to executing your commands. The mounts option can first be tested with `wr mount`. For this to work, you will need a working `~/.s3cfg` or `~/.aws/credentials` file: if a tool like `s3cmd` works for you, so will `wr mount`. Using --mounts on a cloud deployment will work automagically by copying over your s3 config file(s) to spawned servers.

Mounts can be done a number of different ways, and make the commands you add cleaner and simpler.

For example, instead of doing something like (on an image where s3cmd has been installed and configured):

    echo 's3cmd get s3://inbucket/path/input.file && myexe -i input.file > output.file && s3cmd put output.file s3://outbucket/path/output.file' | wr add

You could (not requiring s3cmd be installed):

    echo 'myexe -i inputs/input.file > outputs/output.file' | wr add --mounts '[{"Mount":"inputs","Targets":[{"Path":"inbucket/path"}]},{"Mount":"outputs","Targets":[{"Path":"outbucket/path","Write":true}]}]'

Or even nicer:

    echo 'myexe -i input.file > output.file' | wr add --mounts '[{"Targets":[{"Path":"inbucket/path"},{"Path":"outbucket/path","Write":true,"Cache":true}]}]'

(Note that for direct use as an output directory like this, we ought to enable caching on the writable target. Without caching we can only do serial writes and for more complicated commands things may not work as expected.)

You could have a text file with many of these short and sweet command lines, and specify the --mounts just once as an option to `wr add`. Performance will also be higher than using `s3cmd` or `s3fs` et al.

If an individual command will read the same data multiple times, enable per-command caching (which gets deleted once the cmd completes):

    --mounts '[{"Targets":[{"Path":"inbucket/path","Cache":true}]}]'

If multiple different commands could run on the same machine and access the same data, put the cache in a fixed location (where it won't ever get deleted by wr; be careful about doing this for writable mounts!; this is also slower than than the previous scenario if you don't read whole files):

    --mounts '[{"Targets":[{"Path":"inbucket/path","CacheDir":"/tmp/mounts_cache"}]}]'

### Sanger

NPG have put a public bucket together containing lots of reference-related files that you might want to use. Eg. If you will run samtools to do something with cram files you might:

    --mounts '[{"Targets":[{"Path":"inbucket/path"},{"Path":"npg-repository","CacheDir":"/tmp/mounts_cache"}]}]'

And then in the JSON you supply to `wr add -f` say something like:

    {"cmd":"samtools view ...","env":["REF_PATH=cram_cache/%2s/%2s/%s"]}

Inside the npg-repository bucket you'll also find reference indexes for use by bwa, samtools and other software. For tools like samtools that need the index file and the original fasta file in the same directory, you can take advantage of the multiplexing possible in --mounts:

    --mounts '[{"Targets":[{"Path":"inbucket/path"},{"Path":"npg-repository/references/Homo_sapiens/GRCh38_15_noEBV/all/fasta"},{"Path":"npg-repository/references/Homo_sapiens/GRCh38_15_noEBV/all/samtools"}]}]'

(Now your cmd will see Homo_sapiens.GRCh38_15_noEBV.fa and Homo_sapiens.GRCh38_15_noEBV.fa.fai in the current directory, along with your input files.)