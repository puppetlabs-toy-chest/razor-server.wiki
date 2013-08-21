## Prerequisites

* install [jRuby](http://jruby.org/) - we recommend [rbenv](https://github.com/sstephenson/rbenv) to manage different Rubies on your machine; it also has a very simple plugin to install different Ruby versions.
* install and set up a [PostgreSQL](http://www.postgresql.org/) server
  * create a `razor` user in PostgreSQL
  * create a `razor_dev` and a `razor_test` database in PostgreSQL
  * verify that the user under which you are going to run the Razor server can connect to the razor_dev database by running `psql -l -U razor razor_dev` - if that prints a list of databases including `razor_dev` you are done. Otherwise, you'll most likely need to wrangle with Postgres' `pg_hba`.
* install [bundler](http://bundler.io/): run `gem install bundler`
* install [git](http://git-scm.com/) (we are going to run the server from source)

## Server setup

Run the following commands

    git clone https://github.com/puppetlabs/razor-server.git
    cd razor-server
    bundle install
    cp config.yaml.sample config.yaml
    # At the very least, change development/database_url and image_store_root
    vi config.yaml
    rake db:migrate
    torquebox deploy
    torquebox run --bind-address 0.0.0.0

The two important configuration settings in `config.yaml` are
* the `database_url` in the `development` section; set that to something like `'jdbc:postgresql:razor_dev?user=razor&password=secret'`
* the `image_store_root`. This should point to a directory where the Razor server can store OS images, and should therefore have a good amount of available space

You should now be able to go to `http://localhost:8080/api` and get the API entrypoint which will give you a JSON document that talks about `collections` and `commands`.

You also need to set up a microkernel. You can download a [prebuilt microkernel](http://links.puppetlabs.com/razor-microkernel-001.tar) that has been built using the code in the [razor-el-mk](https://github.com/puppetlabs/razor-el-mk) and is based on [Fedora 18](http://get.fedoraproject.org/)

## PXE setup


* Get the 