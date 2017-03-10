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
    sudo bash -c "echo '{ \"bip\": \"192.168.3.3/24\", \"dns\": [\"8.8.8.8\",\"8.8.4.4\"], \"mtu\": 1400 }' > /etc/docker/daemon.json"
    [further commands for installing docker]
