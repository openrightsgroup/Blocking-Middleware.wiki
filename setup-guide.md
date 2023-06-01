
# Setup Guide
(Work in progress)


Outline

* Middleware
    * Docker
    * Configuration
    * Rules configuration
    * Cron jobs
    * Optional components
        * Elasticsearch
        * DynamoDB
        * Postfix integration
* ISP setup
    * Probe registration
* Probes
    * Raspi image
    * Docker container
    * Probe configuration
* Frontend site setup
    * API Credentials
    * Frontend site modules
* Optional system components
    * Management VPN
    * Nagios/Icinga VPN    


## Middleware

### Docker

Clone
[Blocking-Middleware](https://github.com/openrightsgroup/Blocking-Middleware/)
into a suitable location such as `/srv/blocking-middleware`.

See
[Blocking-middleware README](https://github.com/openrightsgroup/Blocking-Middleware/blob/master/README.md)

Review and modify any default passwords in docker-compose.yml.

Using docker-compose, start the system using the _prod_ profile:

```
docker-compose --profile=prod up
```

### Configuration

Inside the blocking-middleware_api container, edit 1.2/libs/config.php

```
docker-compose --profile=prod exec api /bin/bash
$ apt install nano
$ nano 1.2/libs/config.php
```

Review and update settings.  [Configuration
reference](https://github.com/openrightsgroup/Blocking-Middleware/wiki/configuration)

### Rules configuration

Copy `config/<datecode>.json`.

Add top-level entries for each monitored ISP, and `re` match rules for the _block_ responses on those lines.

See [probe rules configuration](https://github.com/openrightsgroup/Blocking-Middleware/wiki/probe_rules)

### Cron Jobs

On the docker host, create /etc/cron.d/blocked and define the following job:

```
DOCKERCMD=/usr/bin/docker-compose --project-directory /srv/blocking-middleware --profile=prod api exec
LOGDIR=/var/log/blocking-middleware

*/10 * * * * root $DOCKERCMD "php -f backend/requeue.php reported copyright wpplugin" >> $LOGDIR/requeue.log 2>&1

```


## ISP Setup

### Probe registration

Set up ISPs in the database using the `backend/create_probe.php` script:

```
docker-compose --profile=prod exec api php -f backend/create_probe.php \
    <probe uuid> <secret> <type> <owner email>
```

* *probe uuid*: a system identifier for the probe (alphanumeric chars only)
* *secret*: a shared secret to use for probe authentication
* *type*: "mobile" or "fixed"
* *owner email*: contact email address used for contacting the host of the probe 


## Probes

## Frontend site setup

## Optional system components