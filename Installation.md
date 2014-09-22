* [Prerequisites Setup](#prerequisites-setup)
* [Razor Server Setup](#razor-server-setup)
* [Razor Client Setup](#razor-client-setup)
* [PXE Setup](#pxe-setup)
* [Troubleshoot Database Connection Problems](#troubleshooting-database-connection-problems)

This section describes how to get Razor set up and running. Once you've completed these steps, head over to [[Getting Started]] to learn how to use the Razor command line.

**Note**: If you're a Puppet Enterprise user, you should install Razor via the PE tarball. See [Install Razor](https://docs.puppetlabs.com/pe/latest/razor_install.html) for more information.

******

## Prerequisites Setup

- Install and set up a [PostgreSQL](http://www.postgresql.org/) server.
  1. Create a user in PostgreSQL.
  2. Create a database in PostgreSQL. You can name it whatever you like. For these steps, we'll refer to it as razor.
  3. Verify that the user who will run the Razor server can connect to the razor database by running `psql -h 127.0.0.1 -l -U razor razor`. If this command prints a list of databases including `razor`, you're done. Otherwise, you'll most likely need to wrangle with the PostgreSQL access control rules in `pg_hba.conf`.
    - *NOTE*: The JDBC PostgreSQL driver (upstream) only supports TCP connections, not Unix domain sockets.
- Install [libarchive](http://www.libarchive.org/). It's used to unpack
  ISO images that are imported with `create-repo`. Since we're using this
  library via [FFI](https://github.com/ffi/ffi), make sure you have the
  development version installed; on Red Hat distributions
  (i.e., RHEL/Fedora), you need to install the libarchive-devel package.

The following is an example Puppet manifests installing Postgres using [puppetlabs-postgresql module](https://github.com/puppetlabs/puppetlabs-postgresql):

```puppet
class { 'postgresql::globals':
  manage_package_repo => true,
  version             => '9.2',
}->

class { 'postgresql::server': }

postgresql::server::db { 'razor':
  user     => 'razor',
  password => postgresql_password('razor', 'mypass'),
}
```

## Razor Server Setup

There are two ways you can set up your server:

* [From a release (recommended)](#installation-from-a-release): The easiest 
  way to get a Razor server going.
* [From source (development)](#installation-from-source): The right 
  approach when you want to help with the development of Razor, or want to 
  follow its development closely.

In both methods, you'll have to modify `config.yaml`. The two important
configuration settings in `config.yaml`:
* The `database_url` in the `production` section; set that to something
  like `'jdbc:postgresql:razor?user=razor&password=secret'`.
* The `repo_store_root`. This should point to a directory where the Razor
  server can store OS repos, and should therefore have a good amount of
  available space.

### Installation From a Release

#### Install Using the Puppet Module

The simplest way to install a release is using the [Puppet module](https://forge.puppetlabs.com/puppetlabs/razor):

```bash
puppet module install puppetlabs/razor
puppet apply -e 'include razor'
```

*Note:* Installing this way will not update your `config.yaml` or install the database for you.
Those actions must be performed separately.

#### Install Manually

Find the latest release
[here](http://links.puppetlabs.com/razor-server-latest.zip)
([gpg signature](http://links.puppetlabs.com/razor-server-latest.zip.sig)).

These instructions have been tested on a CentOS 6.4 machine - let us know
if you use them successfully on other distributions. If you write puppet
modules for other distributions, please share.

Besides the prerequisites [above](#prerequisites-setup), you'll need to install
TorqueBox and a razor-server release.

##### Install TorqueBox

To install [TorqueBox](http://torquebox.org/getting-started/3.0.1/), run the
following:

```bash
curl -L -O http://torquebox.org/release/org/torquebox/torquebox-dist/3.0.1/torquebox-dist-3.0.1-bin.zip
unzip torquebox-dist-3.0.1-bin.zip -d $HOME
```

Then set a few environment variables in the user's `.bashrc`:

```bash
echo 'export TORQUEBOX_HOME=$HOME/torquebox-3.0.1' >> ~/.bashrc
echo 'export JBOSS_HOME=$TORQUEBOX_HOME/jboss' >> ~/.bashrc
echo 'export JRUBY_HOME=$TORQUEBOX_HOME/jruby' >> ~/.bashrc
echo 'export PATH=$JRUBY_HOME/bin:$PATH' >> ~/.bashrc
exec $SHELL -l
```

Note that TorqueBox ships with its own copy of JRuby. You can find out about other ways 
to set up TorqueBox on the [TorqueBox site](http://torquebox.org/).

##### Install the Razor Server Release

Installing the server consists of a few steps. 

1. Download the release; you can verify it using a
[detached GPG signature](http://links.puppetlabs.com/razor-server-latest.zip.sig).

 ```bash
curl -L -O http://links.puppetlabs.com/razor-server-latest.zip
unzip razor-server-latest.zip -d razor-server
cd razor-server
 ```
  
2.  Adapt the configuration, especially `database_url` and `repo_store_root`:

 ```bash
cp config.yaml.sample config.yaml
vi config.yaml
 ```

3. Load the database schema:

 ```bash
jruby bin/razor-admin -e production migrate-database
 ```
 Note: If you encounter an error with this command (mentioning `fast_gettext`), 
try running it from the `razor-server` folder.

4. Finally, deploy and start the application:

 ```bash
torquebox deploy --env production
torquebox run --bind-address=0.0.0.0
 ```

The server can be stopped and started by killing `torquebox`. 
To do so, kill the program and (press Control-C) in the terminal where it's running and reissue the
`torquebox run --bind-address=0.0.0.0` command or touch `$(torquebox
env JBOSS_HOME)/deployments/razor-server-knob.yml.deployed`.

### Verify Your Installation

After you've followed one of the above installation methods, you should be
able to go to `http://localhost:8080/api` and get the API entrypoint that
will give you a JSON document that talks about `collections` and
`commands`.

### Install the Microkernel

You also need to set up a microkernel. You can download a
[prebuilt microkernel](http://links.puppetlabs.com/razor-microkernel-latest.tar)
that has been built using the code in the
[razor-el-mk](https://github.com/puppetlabs/razor-el-mk) and is based on
[Fedora 19](http://get.fedoraproject.org/). The microkernel needs to be
manually put into your repo_store_root directory and cannot
be added using the API. If you downloaded the prebuilt microkernel above,
simply extract it into your repo_store_root directory. Doing so will create a
subdirectory called microkernel with its contents.



## Razor Client Setup

The Razor client is a command line utility that executes commands against the
Razor server. To install the client, issue: `gem install razor-client`. Run 
the following to get a list of all the collections and commands the server 
knows about.

    razor -u http://razor:8080/api --help

Make sure that the hostname in the URL above is correct and points to where
your Razor server is running.

The client can be run under MRI Ruby; any 1.9.3 compatible Ruby should
work. Since `jruby` is quite slow to start up, MRI actually is much more
comfortable for the client.

The source for the client lives in a
[separate repo](https://github.com/puppetlabs/razor-client).

## PXE Setup

You must also set your machines to PXE boot. Without PXE booting, Razor has no way to interact with a system. This is OK if the node has already been enrolled with Razor and is installed, but it will prevent any changes on the server (for example, an attempt to reinstall the system) from having any effect on the node. Razor relies on "seeing" when a machine boots and starts all its interactions with a node during a node's boot.

This should be a one-time setup.

Put the following files into your TFTP server's directory (usually
`/var/lib/tftpboot` or `/tftpboot`):
* The iPXE [undionly.kpxe firmware](http://boot.ipxe.org/undionly.kpxe).
  There are lots of options for getting your machines to boot iPXE. The
  [ipxe](http://ipxe.org/) website describes how to do this.
* Save the Razor iPXE bootstrap script as `bootstrap.ipxe`. Your server
  will generate this when you go to
  `http://razor:8080/api/microkernel/bootstrap?nic_max=N`. Do not use
  `localhost` as the hostname in this URL, as the hostname gets embedded in
  the bootstrap script, and must be the hostname that your machines will
  use to reach the server when they boot. The `nic_max` parameter indicates
  the maximum number of NICs for which `bootstrap.ipxe` will report MACs
  [back to the server](Node-identity). It is optional and defaults to 4.
  This is also the maximum number of NICs on which `bootstrap.ipxe` will
  attempt to perform DHCP.

Set your DHCP server to boot machines into `undionly.kpxe` if they are not
using iPXE, and to boot `bootstrap.ipxe` if they are (you can distinguish
them, e.g. using the fact that iPXE sets DHCP option 175).

### Using ISC DHCP as Your DHCP Server (recommended)

If you are using a ISC DHCP server as your DHCP server, the following
configuration settings can be used to redirect servers to your TFTP server
to either get iPXE boot running or directly start the Razor bootstrap if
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

*Note* next-server and subnet IPs have to be adapted to your environment.

### Using dnsmasq as Your PXE and TFTP Server

In [dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html),
set these configurations settings. Note that this works for dnsmasq 2.45. Also, iPXE sets option 175; mark it for network IPXEBOOT.

    dhcp-match=IPXEBOOT,175
    dhcp-boot=net:IPXEBOOT,bootstrap.ipxe
    dhcp-boot=undionly.kpxe
    # TFTP setup
    enable-tftp
    tftp-root=/var/lib/tftpboot

Copy `undionly.kpxe` and `bootstrap.ipxe` to `/var/lib/tftpboot`.

### Using libvirt Machines

To simply try out Razor, virtual machines are perfect. If you're using
[libvirt](http://libvirt.org/), have a look at
[[Running machines in libvirt]].

### Using Razor without PXE

It is also possible to use Razor without PXE at all; unfortunately, this
requires building your own iPXE binaries with Razor's `bootstrap.ipxe`
embedded. The ins and outs are documented on the
[iPXE website](http://ipxe.org/docs)

For example, to generate an ISO that has Razor's `bootstrap.ipxe` embedded
do the following:

    curl -o /tmp/bootstrap.ipxe http://razor:8080/api/microkernel/bootstrap
    git clone http://git.ipxe.org/ipxe.git
    cd ipxe/src
    make EMBED=/tmp/bootstrap.ipxe bin/ipxe.iso

You can then use the resulting ISO image to boot machines; you will still
need DHCP so that machines have network access, but no TFTP server or any
special setup on your DHCP server.

## Developer's Setup

If you plan on developing for Razor, use the following from-source method,
which will allow you to use a development environment to view code changes.

### Installation From Source

Besides the prerequisites [above](#prerequisites-setup), you also need to install these additional
tools:

* [jRuby 1.7.8](http://jruby.org/): we recommend using 
  [rbenv](https://github.com/sstephenson/rbenv) to install and manage different Ruby versions on your machine.
* [Bundler](http://bundler.io/): run `gem install bundler`.
* [Git](http://git-scm.com/): we are going to run the server from
  source.

Run the following commands:

```bash
git clone https://github.com/puppetlabs/razor-server.git
cd razor-server
bundle install
cp config.yaml.sample config.yaml
vi config.yaml
# At the very least, change production.database_url and repo_store_root
```
```bash
./bin/razor-admin -e production migrate-database
torquebox deploy --env production
torquebox run --bind-address 0.0.0.0
```

If your TorqueBox runs, but is not giving any useful answer on requests to the http://localhost:8080/api URL, for example, if you get error 404 Resource not found, stop TorqueBox. Then, redeploy TorqueBox using the --env parameter and give the environment you want to use. After a restart, TorqueBox should answer as expected.

When you want to update the server, simply run `git pull` and touch
`$(torquebox env JBOSS_HOME)/deployments/razor-server-knob.yml.deployed`.

## Troubleshooting Database Connection Problems

The one thing about PostgreSQL that can be infuriating is getting a
connection to the database to work. Here are some helpful hints for
troubleshooting database connection problems. They all assume that the
database is running on `localhost`, that the database user is `razor`, and
that the database is called `razor_dev`. Everything else is an advanced
setup.

1. Check [that your `pg_hba.conf`](http://www.postgresql.org/docs/9.2/interactive/client-authentication.html)
   allows connections via TCP for the user and database that you are using.
   The simplest, and least secure, version is: `host all all 127.0.0.1/32 md5`.

2. Check that `psql` can connect to the database by running `psql -h
   127.0.0.1 -l -U razor`; this will print a list of all the
   databases on your PostgreSQL server.

3. Check that sequel is [happy with your database connection URL](http://sequel.jeremyevans.net/rdoc/files/doc/opening_databases_rdoc.html):
   `sequel 'jdbc:postgresql:razor?user=razor&password=secret' -c 'puts DB.get{now{}}'`
   will print the current time and date as understood by the database.

4. Check that the above is the sequel URL for `development.database_url` in
   your `config.yaml` file.
