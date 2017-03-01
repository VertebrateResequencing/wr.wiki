# Welcome to the wr wiki!

The [README.md](https://github.com/VertebrateResequencing/wr/blob/master/README.md) contains a basic starting guide for using `wr`, and as explained there, `wr` itself has detailed help texts for advanced usage.

## Gotchas

Using `wr` with OpenStack requires that you source your openstack rc file; see `wr cloud deploy -h`. One thing mentioned there and worth reiterating is that any URLs in the rc file should be IP addresses, not host names.

`wr cloud deploy` has a default `--os`, but it may not be suitable for your particular installation of OpenStack. Don't forget that you can change the default by setting cloudos in your `wr` config file.

### Sanger

If you're at the Sanger Institute and want to use `wr` with OpenStack, you'll need to use a flavor regex of:

> ^m.*$

It'll be easiest if you set this as the value of cloudflavor in your config file (~/.wr_config.yml).

You'll probably also want to use Sanger's DNS IPs, to resolve local domains:

    wr cloud deploy --network_dns "172.18.255.1,172.18.255.2,172.18.255.3"