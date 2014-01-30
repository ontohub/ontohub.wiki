# Deploy current code to ontohub.org

Checkout the ontohub.org branch in your local ontohub git repository clone, then execute:

    cap production deploy

# Install an ontohub instance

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

## Configuration

### Apache

#### Passenger

Be sure, you use the right Ruby and passenger versions for the following file contents. They are determinable with ```ruby -v``` and ```gem list passenger```.

Put the following inside ```/etc/apache2/mods-available/passenger.load```:

    LoadModule passenger_module /usr/local/rvm/gems/ruby-2.1.0/gems/passenger-4.0.37/buildout/apache2/mod_passenger.so

And this into ```/etc/apache2/mods-available/passenger.conf```:
    
    <IfModule mod_passenger.c>
        PassengerRoot /usr/local/rvm/gems/ruby-2.1.0/gems/passenger-4.0.37
        PassengerDefaultRuby /usr/local/rvm/gems/ruby-2.1.0/wrappers/ruby
    </IfModule>

