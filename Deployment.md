# Deploy current code to ontohub.org

Checkout the ontohub.org branch in your local ontohub git repository clone, then execute:

    cap production deploy

# [UNFINISHED] Install an ontohub instance

This guide assumes a fresh and updated [Ubuntu 13.10 Server](http://www.ubuntu.com/start-download?distro=server&bits=64&release=latest) installation. Unless stated otherwise, the shell commands have to be executed as root.

## Install dependencies

### Repositories for redis and hets

    add-apt-repository -y ppa:chris-lea/redis-server
    add-apt-repository -y ppa:hets/hets
    apt-get update

### PostgreSQL, Apache, redis, Tomcat, Hets

    apt-get install -y postgresql apache2 apache2-dev libapr1-dev libaprutil1-dev libcurl4-openssl-dev \
                       git tomcat6 tomcat6-admin redis-server hets

#### Update hets to nightly version

    hets -update

### Ruby version manager plus current Ruby

    curl -sSL https://get.rvm.io | bash -s stable --ruby
    source /usr/local/rvm/scripts/rvm

### Passenger (Rails (Rack) module for Apache)

    gem install passenger
    passenger-install-apache2-module -a

### Users

    useradd -G rvm -s /bin/bash -m ontohub
    useradd -g ontohub -s /bin/sh -d /srv/http/ontohub/shared/data/git_user git

### Basic database setup

    su postgres -c psql
    create user ontohub;
    create database ontohub;
    grant all on database ontohub to ontohub;
    \q

## Install ontohub code on the server

**Choose one of the following methods.** *Option 1* just clones the ontohub master branch on the server and *Option 2* enables you to maintain the settings in git and deploy via capistrano. The latter is recommended.

Prepare the code directory as follows:

    mkdir -p /srv/http/ontohub
    chown ontohub:ontohub /srv/http/ontohub

### Clone ontohub code (Option 1)

    su ontohub -c "git clone https://github.com/ontohub/ontohub /srv/http/ontohub/current"

### Deployment with capistrano (Option 2)

Any commands in this section happen as user on your local machine. It is assumed, you have a recent Ruby installation.

Be aware of the hostname, your production deployment machine uses. You should be able to login as user ontohub with an SSH key into your machine (`ssh ontohub@<hostname>`).

#### Clone

To clone the code and create a branch for your deployment, run:

    git clone https://github.com/ontohub/ontohub
    cd ontohub
    git checkout -b <hostname>
    gem install bundler
    bundle

#### Prepare own publicly accessable git repository

In the current capistrano configuration, you would need a publicly accessable git repository, the server fetches from. You can fork the ontohub repository on GitHub or create your own empty repository somewhere else.

Add your repository URL as a remote to your local ontohub clone:

    git remote add <remote-name> <url>

#### Adjust settings

Change the hostname in `config/settings/production.yml` to the one of your deployment machine and the capistrano `repo_url` setting in `config/deploy.rb` to your public repository URL.

Now commit the settings:

    git commit -am 'Changed hostname and git repo.'

Push the changes to your own repo:

    git push <remote-name> <hostname>

You need a master branch. For now, just push your host-specific one to master.

    git push <remote-name> master

#### Deploy

You can deploy this codebase to your server with:

    cap production deploy

(This should work&trade; now without any errors).

## Configuration

### Apache

#### Passenger

Be sure, you use the right Ruby and passenger versions for the following file contents. They are determinable with `ruby -v` and `gem list passenger`.

Put the following inside `/etc/apache2/mods-available/passenger.load`:

    LoadModule passenger_module /usr/local/rvm/gems/ruby-2.1.0/gems/passenger-4.0.37/buildout/apache2/mod_passenger.so

And this into `/etc/apache2/mods-available/passenger.conf`:
    
    <IfModule mod_passenger.c>
        PassengerRoot /usr/local/rvm/gems/ruby-2.1.0/gems/passenger-4.0.37
        PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.1.0/wrappers/ruby
    </IfModule>

Enable this configuration by `a2enmod passenger`.

#### Virtual host

This has to be placed into `/etc/apache2/sites-available/ontohub.conf`:

    <VirtualHost *:80>
      ServerName ontohub.org
      DocumentRoot /srv/http/ontohub/current/public
    
      <Directory /srv/http/ontohub/public>
        AllowOverride all 
        Options -MultiViews
      </Directory>
    </VirtualHost>

Enable this configuration by `a2ensite ontohub`.

#### Restart

Apache has to be restarted. Run `service apache2 restart`.

### Git daemon

Create an upstart script (i.e. `/etc/init/git-daemon.conf`):

    start on startup
    stop on shutdown
    setuid nobody
    setgid nogroup
    exec /usr/bin/git daemon \
        --reuseaddr \
        --export-all \
        --syslog \
        --base-path=/srv/http/ontohub/shared/data/git_daemon
    respawn

### Tomcat with Solr
    
    cd /root
    version=4.6.1
    wget http://apache.openmirror.de/lucene/solr/$version/solr-$version.tgz
    tar xzf solr-$version.tgz
    cp solr-$version/dist/solr-solrj-$version.jar /var/lib/tomcat6/webapps/solr.war
    ln -s /srv/http/ontohub/current/solr/conf /var/lib/tomcat6/webapps/solr/

The war-Package should be automatically loaded.
