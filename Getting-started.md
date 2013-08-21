This page explains the most important commands for getting started. We assume that you have a Razor server up and running (if not, go to [[Installation]])

**Note:** The command line client is still part of the Razor server repo, though that will soon change. To use the client, you need to have a Ruby interpreter (which does not have to be jRuby)

To set up the client, run the following commands (assuming your Razor server is running on the host called `razor`):

    git clone https://github.com/puppetlabs/razor-server razor-client
    cd razor-client
    alias razor="$PWD/bin/razor -u http://razor:8080/api"
