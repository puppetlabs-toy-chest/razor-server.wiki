Razor is an advanced provisioning application that can deploy both
bare metal and virtual systems. It's aimed at solving the problem of how to
bring new metal into a state that your existing DevOps/configuration
management workflows can take over.

Newly added machines in a Razor deployment PXE boot from a special
Razor microkernel image, then check in, provide Razor with inventory
information, and wait for further instructions. Razor consults
user-created policy rules to choose which preconfigured model to apply to a
new node. The new node then begins to follow the model's directions, giving
feedback to Razor as it completes various steps. Models can include steps
for handoff to a DevOps system such as
[Puppet](https://github.com/puppetlabs/puppet) or to any other system
capable of controlling the node, such as a vCenter server taking possession
of ESX systems.

***

#### Getting in Touch
We'd like to hear from you. Find us here for feedback and questions:

* IRC: `#puppet-razor` on [freenode](http://freenode.net/)
* Razor mailing list: [puppet-razor](http://groups.google.com/group/puppet-razor)
* Bug and issue tracking: [Razor in JIRA](https://tickets.puppetlabs.com/browse/RAZOR)

***

This Razor technical preview is a [0.x release](http://sember.org). This means that we might make
backwards incompatible changes, especially to the database schema, that
could require you to rebuild all the machines that Razor is managing. Therefore, the
current code base is perfectly suitable for evaluation and smaller lab
setups, but not recommended for production use. Download the
[latest release](http://links.puppetlabs.com/razor-server-latest.zip)
([gpg signature](http://links.puppetlabs.com/razor-server-latest.zip.sig))
and [[install it|Installation]].


#### Pages

* [[Installation]]: Get a Razor environment up and running
* [[Getting Started]]: Create basic objects, load a repo, and declare a broker to get started with Razor
* [[Common Problems and Solutions]]: Discover solutions to some of the more common issues
* [[Installing Windows]]: Set up Razor to automated Windows installation
* [[IPMI Support]]: Configure and use the preview IPMI support
* [[Writing Tasks]]: Control how nodes get installed
* [[Writing Broker Types]]: Get management involved
* [[Developer Setup]]: Set up your environment to start developing Razor code
* [[Node Identity]]: Learn how to identify nodes with Razor
* [[Securing the Server]]: Control how Razor is accessed
* [API Reference and Use](https://github.com/puppetlabs/razor-server/blob/master/doc/api.md): Find out how to use the Razor query and command APIs
* Reference
  * [[Configuration]]
  * [[Tags]]
  * [[Repos]]
  * [[Tasks]]
  * [[Brokers]]
  * [[Policies]]
  * [[Nodes]]

For `alias` and `aliasmatch` to work, each will need a corresponding '< Directory /path/to/directory>' or '<Location /path/to/directory>' block.
