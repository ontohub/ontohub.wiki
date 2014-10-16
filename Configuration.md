# Serverside

We have 3 Server.

ontohub.org is according to the branch ontohub.org. It is our most stable system.

The second server is staging.ontohub.org. It is the representation of the branch with the same name.
This represents the development state on staging so there are more new features than on ontohub.org but maybe with more bugs.

develop.ontohub.org is the 3rd server. On this we test our feature branches in on a webserver. The state is according to the branch of the same name. There you get the newest features first and but because we are testing some features there might be more bugs on this server than on the other 2.

## Crontabs

the crontab of the user ontohub on the server are looking on our servers like this:

ontohub.org

```
# m h  dom mon dow   command

RAILS_ENV=production
SHELL=/usr/local/rvm/bin/rvm-shell

15 */6  * * *   ~/current/script/rails runner 'SidetiqWorker.new.perform'
```

staging.ontohub.org and develop.ontohub.org

```
# m h  dom mon dow   command

RAILS_ENV=production
SHELL=/usr/local/rvm/bin/rvm-shell

0 *  * * *  ~/current/script/rails runner 'SidetiqWorker.new.perform'

*/2 *  * * *  ~/update_ontohub.sh
```

# Ontohubside

The configuration on the Ontohub application side is to make on a few yaml files.

## ontohub.org
In this section you can find links to files which configures the ontohub site
### settings.yaml

https://github.com/ontohub/ontohub/blob/ontohub.org/config/settings.yml

### Environment specific overwrites
#### production

https://github.com/ontohub/ontohub/blob/ontohub.org/config/settings/production.yml

#### development

https://github.com/ontohub/ontohub/blob/ontohub.org/config/settings/development.yml

#### test

https://github.com/ontohub/ontohub/blob/ontohub.org/config/settings/test.yml

## staging.ontohub.org

### settings.yaml

https://github.com/ontohub/ontohub/blob/staging.ontohub.org/config/settings.yml

### Environment specific overwrites
#### production
can be found under:

https://github.com/ontohub/ontohub/blob/staging.ontohub.org/config/settings/production.yml

#### development

https://github.com/ontohub/ontohub/blob/staging.ontohub.org/config/settings/development.yml

#### test

https://github.com/ontohub/ontohub/blob/staging.ontohub.org/config/settings/test.yml

## develop.ontohub.org

### settings.yaml

https://github.com/ontohub/ontohub/blob/develop.ontohub.org/config/settings.yml

### Environment specific overwrites
#### production
can be found under:

https://github.com/ontohub/ontohub/blob/develop.ontohub.org/config/settings/production.yml

#### development

https://github.com/ontohub/ontohub/blob/develop.ontohub.org/config/settings/development.yml

#### test

https://github.com/ontohub/ontohub/blob/develop.ontohub.org/config/settings/test.yml