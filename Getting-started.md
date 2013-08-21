* [Creating basic objects](#basic-creation)
* [Investigating what's on your server](#investigating)

***

This page explains the most important commands for getting started. We assume that you have a Razor server up and running (if not, go to [[Installation]])

**Note:** The command line client is still part of the Razor server repo, though that will soon change. To use the client, you need to have a Ruby interpreter (which does not have to be jRuby)

To set up the client, run the following commands (assuming your Razor server is running on the host called `razor`):

    git clone https://github.com/puppetlabs/razor-server razor-client
    cd razor-client
    alias razor="$PWD/bin/razor -u http://razor:8080/api"

<a id="basic-creation"/>
## Creating basic objects

To use Razor, you will need to create a few basic objects on the server. Most importantly, you'll want to load at least one image into the server and declare a broker:

    razor create-image --name=some-os --image-url http://some.where/some-os.iso

All the objects you use with Razor are identified by a name, which has to be unique (i.e., there can only be one image called 'sles-11') The image contains the actual bits that are used when installing a node; the instructions for installation are contained in installers, and Razor comes with a few predefined installers to get you started. They can be found in the `installers/` directory in the `razor-server` repo.

Besides images and installers, you'll also need a broker; brokers are responsible for handing a node off to a config management system, usually [Puppet](https://github.com/puppetlabs/puppet). We'll set up a simple `noop` broker, that does nothing:

    razor create-broker --name=noop --broker-type=noop

With that set up, we can create a policy. Policies tie all the other bits and pieces in Razor together, and are what gets ultimately applied to a host. Since a command line to create a policy would be quite a mouthful, we store the policy in a JSON file:

    # policy.json
    {
      "name": "some-os-for-small",
      "image": { "name": "some-os" },
      "installer": { "name": "some-os-installer" },
      "broker": { "name": "noop" },
      "enabled": true,
      "hostname": "host${id}.example.com",
      "root_password": "secret",
      "max_count": "20",
      "line_number": "100",
      "tags": [{ "name": "small", "rule": ["<=", ["fact", "processorcount"], 2]]}]
    }

and create it on the server:

    razor create-tag --json policy.json

With that, the first 20 nodes with no more than two processors that boot will get the some-os-for-small policy applied to them.

<a id="investigating"/>
## Investigating what's on your server