* [Prerequisites](#prereqs)
* [Server setup](#server)
* [PXE setup](#pxe)
* [Client setup](#client)
* [Troubleshooting database connection problems](#db-trouble)

After completing the above steps, head on over to [[Getting started]] to
learn how to use the Razor command line.
***

<a id="prereqs"/>
## Prerequisites

* install [jRuby 1.7.4](http://jruby.org/) - we recommend
  [rbenv](https://github.com/sstephenson/rbenv) to manage different Rubies
  on your machine; it also has a very simple plugin to install different
  Ruby versions.
* install and set up a [PostgreSQL](http://www.postgresql.org/) server
  * create a `razor` user in PostgreSQL
  * create a `razor_dev` and a `razor_test` database in PostgreSQL
  * verify that the user under which you are going to run the Razor server
    can connect to the razor_dev database by running `psql -h 127.0.0.1 -l
    -U razor razor_dev` - if that prints a list of databases including
    `razor_dev` you are done. Otherwise, you'll most likely need to wrangle
    with Postgres' `pg_hba`.
* install [bundler](http://bundler.io/): run `gem install bundler`
* install [git](http://git-scm.com/) (we are going to run the server from
  source)
* install [libarchive](http://www.libarchive.org/). It is used to unpack ISO images
  that are imported with `create-repo`. Since we are using this library via 
  [FFI](https://github.com/ffi/ffi), make sure you have the development version installed; on Red Hat
  distributions (RHEL/CentOS/Fedora), you need to install the libarchive-devel package

<a id="server"/>
## Server setup

Run the following commands

    ```bash
    git clone https://github.com/puppetlabs/razor-server.git
    cd razor-server
    bundle install
    cp config.yaml.sample config.yaml
    # At the very least, change development.database_url and repo_store_root
    vi config.yaml
    # If the command below complains, read 'Troubleshooting DB connection problems' below
    rake db:migrate
    torquebox deploy
    torquebox run --bind-address 0.0.0.0
    ```

The two important configuration settings in `config.yaml` are
* the `database_url` in the `development` section; set that to something
  like `'jdbc:postgresql:razor_dev?user=razor&password=secret'`
* the `repo_store_root`. This should point to a directory where the Razor
  server can store OS repos, and should therefore have a good amount of
  available space

You should now be able to go to `http://localhost:8080/api` and get the API
entrypoint which will give you a JSON document that talks about
`collections` and `commands`.

You also need to set up a microkernel. You can download a
[prebuilt microkernel](http://links.puppetlabs.com/razor-microkernel-001.tar)
that has been built using the code in the
[razor-el-mk](https://github.com/puppetlabs/razor-el-mk) and is based on
[Fedora 18](http://get.fedoraproject.org/). The microkernel needs to be
manually put into your repo_store_root directory at this point and cannot
be added using the api. If you downloaded the prebuilt microkernel above,
simply extract it into your repo_store_root directory. It will create a
subdirectory called microkernel with its contents.

<a id="pxe"/>
## PXE setup

You will have to have your machines all set to PXE boot; Razor expects that
machines boot into iPXE - once that is set up, there is no need to modify
this setup.

Put the following files into your TFTP server's directory (usually
`/var/lib/tftpboot` or `/tftpboot`)
* the iPXE [undionly.kpxe firmware](http://boot.ipxe.org/undionly.kpxe)
  There are lots of options on how to get your machines to boot iPXE. The
  [ipxe](http://ipxe.org/) website has more information on that.
* save the Razor ipxe bootstrap script as `bootstrap.ipxe`. Your server
  will generate this when you go to
  `http://razor:8080/api/microkernel/bootstrap?nic_max=N`. Do not use
  `localhost` as the hostname in this URL, as the hostname gets embedded in
  the bootstrap script, and must be the hostname that your machines will
  use to reach the server when they boot. The `nic_max` parameter indicates
  the maximum number of NICs for which `bootstrap.ipxe` will report MAC's
  [back to the server](Node-identity). It is optional and defaults to
  4. This is also the maximum number of NICs on which `bootstrap.ipxe` will
  attempt to perform DHCP.

Set your DHCP server to boot machines into `undionly.kpxe` if they are not
using iPXE, and to boot `bootstrap.ipxe` if they are (you can distinguish
them, e.g. using the fact that iPXE sets DHCP option 175).

### Using dnsmasq as your PXE and TFTP server

If you are using [dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html),
the following configuration settings should suffice

    # This works for dnsmasq 2.45
    # iPXE sets option 175, mark it for network IPXEBOOT
    dhcp-match=IPXEBOOT,175
    dhcp-boot=net:IPXEBOOT,bootstrap.ipxe
    dhcp-boot=undionly.kpxe
    # TFTP setup
    enable-tftp
    tftp-root=/var/lib/tftpboot

You then need to copy `undionly.kpxe` and `bootstrap.ipxe` to
`/var/lib/tftpboot`

### Using isc-dhcp as your DHCP server

If you are using isc-dhcp server as your DHCP server the following
configuration settings can be used to redirect servers to your tftp server
to either get iPXE boot running or directly start the razor bootstrap if
they are already running iPXE:

    # This works for ISC DHCP Server 4.1-ESV-R4 (ubuntu 12.04 LTS default)
    subnet 192.168.1.0 netmask 255.255.255.0 {
      range 192.168.1.200 192.168.1.250;
      option subnet-mask 255.255.255.0;
      if exists user-class and option user-class = "iPXE" {
        filename "bootstrap.ipxe";
      } else {
        filename "undionly.kpxe";
      }
      next-server 192.168.1.100;
    }

Obviously next-server and subnet IPs have to be adapted to your environment.

### Using libvirt machines

To simply try out Razor, virtual machines are perfect. If you are using
[libvirt](http://libvirt.org/), have a look at
[[Running machines in libvirt]]

<a id="client"/>
## Client setup

The command line client lives in a
[separate repo](https://github.com/puppetlabs/razor-client). We will check
it out from there:

```shell
git clone https://github.com/puppetlabs/razor-client
cd razor-client
bundle install
alias razor="$PWD/bin/razor -u http://razor:8080/api"
```

Make sure that the hostname in the URL above is correct and points to where
your Razor server is running. You can run the client on any machine, not
just the server. Run `razor --help` to get a list of all the collections
and commands the server knows about.

The client can be run under MRI Ruby; any 1.9.3 compatible Ruby should
do. Since `jruby` is quite slow to start up, MRI actually is much more
comfortable for the client.

<a id="db-trouble"/>
## Troubleshooting database connection problems

The one thing about PostgreSQL that can be infuriating is getting a
connection to the database to work. Here are some helpful hints on how to
troubleshoot database connection problems. They all assume that the
database is running on `localhost`, that the database user is `razor`, and
that the database is called `razor_dev` - everything else is an advanced
setup.

1. Check that the JDBC URL in your `config.yaml` is enclosed in single quotes

1. Check that your `pg_hba.conf` (usually in
   `/var/lib/pgsql/data/pg_hba.conf`) allows connections via TCP for the
   user `razor` to the `razor_dev` database. You need a line that starts
   with `host` and ends with `md5` somewhere in there. For example, the
   following will work: ```host all all 127.0.0.1/32 md5```

1. Check that `psql` can connect to the database by running ```psql -h
   127.0.0.1 -l -U razor razor_dev```; this will print a list of all the
   databases on your PostgreSQL server

1. Check that sequel is happy with your JDBC URL: ```sequel
   'jdbc:postgresql:razor_dev?user=razor&password=secret' -c 'puts
   DB.get{now{}}'``` will print the current time and date

1. Check that the above is the JDBC URL for `development.database_url` in
   your `config.yaml` file
