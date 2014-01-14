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

* install and set up a [PostgreSQL](http://www.postgresql.org/) server
  * create a `razor` user in PostgreSQL
  * create a `razor_prd`, `razor_dev` and a `razor_test` database in
    PostgreSQL
  * verify that the user under which you are going to run the Razor server
    can connect to the razor_dev database by running `psql -h 127.0.0.1 -l
    -U razor razor_dev` - if that prints a list of databases including
    `razor_dev` you are done. Otherwise, you'll most likely need to wrangle
    with Postgres' `pg_hba`.
    - *NOTE*: The JDBC PostgreSQL driver (upstream) only supports TCP connections, not Unix domain sockets.  The normal "ident" setup cannot work.
* install [libarchive](http://www.libarchive.org/). It is used to unpack
  ISO images that are imported with `create-repo`. Since we are using this
  library via [FFI](https://github.com/ffi/ffi), make sure you have the
  development version installed; on Red Hat distributions
  (RHEL/CentOS/Fedora), you need to install the libarchive-devel package

[This gist](https://gist.github.com/lutter/6618013) shows what is needed to
fulfill these prerequisites on CentOS 6.4

<a id="server"/>
## Server setup

There are two ways in which you can set up your server:

* [Install server from a release](#server-install-from-release): this is
  the easiest way to get a Razor server going
* [Install server from source](#server-install-from-source): this is the
  right approach when you want help with thedevelopment of Razor, or want
  to follow its development closely

In both methods, you'll have to modify `config.yaml`. The two important
configuration settings in `config.yaml` are
* the `database_url` in the `development` section; set that to something
  like `'jdbc:postgresql:razor_dev?user=razor&password=secret'`
* the `repo_store_root`. This should point to a directory where the Razor
  server can store OS repos, and should therefore have a good amount of
  available space

<a id="server-install-from-source"/>
### Installation from source

Besides the prerequisites [above](#prereqs), you will need a few additional
tools:

* install [jRuby 1.7.8](http://jruby.org/) - we recommend
  [rbenv](https://github.com/sstephenson/rbenv) to manage different Rubies
  on your machine; it also has a very simple plugin to install different
  Ruby versions.
* install [bundler](http://bundler.io/): run `gem install bundler`
* install [git](http://git-scm.com/) (we are going to run the server from
  source)

Run the following commands

    ```bash
    git clone https://github.com/puppetlabs/razor-server.git
    cd razor-server
    bundle install
    cp config.yaml.sample config.yaml
    # At the very least, change development.database_url and repo_store_root
    vi config.yaml
    rake db:migrate
    torquebox deploy --env production
    torquebox run --bind-address 0.0.0.0
    ```

If you run into any issues from the `rake db:migrate` command, make sure
your database is set up right; some tips on that can be found at
[[Installation#db-trouble]]

If your torquebox runs, but is not giving any useful answer on requests to the http://localhost:8080/api URL (error 404 Resource not found) stop torquebox and redploy using the --env parameter giving the environment you want to use. After a restart torquebox should answer as expected.

When you want to update the server, simply run `git pull` and touch
`$(torquebox env JBOSS_HOME)/deployments/razor-server-knob.yml.deployed`

<a id="server-install-from-release"/>
### Installation from a release

#### Install using the Puppet module

The simplest way to install a release is using the Puppet module:

<pre>
] puppet module install puppetlabs/razor
] puppet apply -e 'include razor'
</pre>

This will not update your `config.yaml`, or install the database for you.  Perform those actions normally.

#### Install manually

Find the latest release
[here](http://links.puppetlabs.com/razor-server-latest.zip)
([gpg signature](http://links.puppetlabs.com/razor-server-latest.zip.sig))

These instructions have been tested on a CentOS 6.4 machine - let us know
if you use them successfully on other distributions. If you write puppet
modules for any of this, please share.

Besides the prerequisites [above](#prereqs), we'll need to install
Torquebox and a razor-server release.

#### Install Torquebox

To install [Torquebox](http://torquebox.org/getting-started/3.0.1/) run the
following

    curl -L -O http://torquebox.org/release/org/torquebox/torquebox-dist/3.0.1/torquebox-dist-3.0.1-bin.zip
    unzip torquebox-dist-3.0.1-bin.zip -d $HOME

and set a few environment variables in the user's `.bashrc`:

    echo 'export TORQUEBOX_HOME=$HOME/torquebox-3.0.1' >> ~/.bashrc
    echo 'export JBOSS_HOME=$TORQUEBOX_HOME/jboss' >> ~/.bashrc
    echo 'export JRUBY_HOME=$TORQUEBOX_HOME/jruby' >> ~/.bashrc
    echo 'export PATH=$JRUBY_HOME/bin:$PATH' >> ~/.bashrc
    exec $SHELL -l

Note that Torquebox ships with its own copy of JRuby; there are other ways
to set up Torquebox. Details can be found on the
[Torquebox site](http://torquebox.org/)

#### Install the razor-server release

Installing the server consists of a few steps. First download the release;
you can verify it using a
[detached GPG signature](http://links.puppetlabs.com/razor-server-latest.zip.sig)

    curl -L -O http://links.puppetlabs.com/razor-server-latest.zip
    unzip razor-server-0.10.0-full.knob -d razor-server-0.10.0
    cd razor-server-0.10.0

Then adapt the configuration, especially `database_url` and `repo_store_root`:

    cp config.yaml.sample config.yaml
    vi config.yaml

Load the database schema:

    jruby bin/razor-admin -e production migrate-database

Finally deploy and start the application:

    torquebox deploy --env production
    torquebox run --bind-address=0.0.0.0

The server can be stopped and started by killing `torquebox` by pressing
Control-C in the terminal in which it is running and reissuing the
`torquebox run --bind-address=0.0.0.0` command or by touching `$(torquebox
env JBOSS_HOME)/deployments/razor-server-knob.yml.deployed`

### Verify your installation
After you've followed one of the above installation methods, you should be
able to go to `http://localhost:8080/api` and get the API entrypoint which
will give you a JSON document that talks about `collections` and
`commands`.

### Install the microkernel
You also need to set up a microkernel. You can download a
[prebuilt microkernel](http://links.puppetlabs.com/razor-microkernel-latest.tar)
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

Simply install it with `gem install razor-client`. Run the following to get
a list of all the collections and commands the server knows about.

    razor -u http://razor:8080/api --help

Make sure that the hostname in the URL above is correct and points to where
your Razor server is running.

The client can be run under MRI Ruby; any 1.9.3 compatible Ruby should
do. Since `jruby` is quite slow to start up, MRI actually is much more
comfortable for the client.

The source for the client lives in a
[separate repo](https://github.com/puppetlabs/razor-client).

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
