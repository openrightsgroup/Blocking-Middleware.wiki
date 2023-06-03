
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

Add letsencrypt and a reverse proxy (haproxy, nginx, apache) to provide
HTTPS in front of localhost:8080.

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



## Probes

### Probe registration

Set up probess in the database using the `backend/create_probe.php` script:

```
docker-compose --profile=prod exec api php -f backend/create_probe.php \
    <probe uuid> <secret> <type> <owner email>
```

* *probe uuid*: a system identifier for the probe (alphanumeric chars only)
* *secret*: a shared secret to use for probe authentication
* *type*: "mobile" or "fixed"
* *owner email*: contact email address used for contacting the host of the probe 

Create a rabbitmq user for the new probe, using the same credentials:

```
docker-compose --profile=prod exec amqp rabbitmqctl add_user <probe uuid> <secret>
docker-compose --profile=prod exec amqp rabbitmqctl set_permissions <probe uuid> '^$' 'org.blocked' 'url.*'
```

### Probe installation

The probe application can be run on a linux system with python 2 or python3, or it can be run inside docker.

The probe is available from [GitHub OrgProbe](https://github.com/openrightsgroup/orgprobe).  A docker-compose file is
provided for running instances of the probe under docker.


### Probe configuration

The probe requires a configuration file containing the address and the
credentials of the API server.

orgprobe.ini:

```
[api]
host=<API SERVER HOSTNAME>

[amqp]
host=<API SERVER HOSTNAME>
userid=<PROBE ID>
passwd=<SECRET>
vhost=/
prefetch=16

[probe]
uuid=<PROBE ID>
secret=<SECRET HERE>
lifetime=300
queue=org
heartbeat=60

```

The config file can be copied into the docker image and launched from docker-compose.  If the probe application is
installed onto a local linux system, the probe processes can be managed using supervisord or systemd.

Multiple instances of the same probe can be run in parallel to increase throughput.  They will all connect to the same
RabbitMQ queues, and jobs will be passed to each of the probe instances.  The probe instance count can be managed using
the docker-compose _scale_ feature, supervisord's _numprocs_ or systemd instantiated units
(orgprobe@instance1.service).

## ISP Setup

The first time a probe connects to the API, the API will use the public IP address of the probe to determine which ISP
the probe is running on.  An entry in the database ISPs table will be created for the new ISP.  This entry will have a
name automatically derived from the public AS information for the probe's IP, and can be renamed to a human readable
name (TODO: create an admin command for this).  The names derived from the AS information are added to an isp_aliases
table, allowing them to be matched against an ISP later.

When a new ISP is added and renamed, the `create_queues.php` command needs to be run to create queues in rabbitmq for
the new ISP.

```
docker-compose --profile=prod exec api php -f backend/create_queues.php

```



## Frontend site setup

## Optional system components