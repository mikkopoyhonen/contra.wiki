# Contriboard

http://wiki.en.it-processmaps.com/index.php/ITIL_Service_Operation

### Abstract

Contriboard is meant to be simple, light and fast to learn tool for everyone from development teams to kids learning their own time schedule or just playing around with tickets. 
Contriboard is web application which can be used with any device or browser. In Contriboard you may for example create boards with different backgrounds, create tickets to the board and share the board with other people.  


## Components

### Servers
Contriboard service is being run at [Amazon EC2](https://aws.amazon.com/ec2/?sc_channel=PS&sc_campaign=acquisition_ND&sc_publisher=google&sc_medium=ec2_b&sc_content=ec2_e&sc_detail=amazon.ec2&sc_category=ec2&sc_segment=85667382560&sc_matchtype=e&sc_country=ND&s_kwcid=AL!4422!3!85667382560!e!!g!!amazon.ec2&ef_id=VVGtCwAAAdVNpS3K:20150814064701:s) environment. 

### Programs

**Docker**

[Docker](https://www.docker.com/whatisdocker) is being used to run components in containers. MongoDB, Redis, Contriboard-Client, Contriboard IO and Contriboard API are the main components of each Contriboard environment and they are being run in docker container.

**Contriboard-API**

**Contriboard-IO**

**Contriboard-Client**

**MongoDB**

**Redis**

**Github**

**AWS Management console**

**Slugrunner**

**Image service**

**Jenkins**

**Contriboard-ansible**

**HaProxy**

[HaProxy](http://www.haproxy.org/#desc) is used to handle API/IO traffic and forward requests to right servers.

**Keepalived**

[Keepalived](http://www.keepalived.org/) is used to check availability of Haproxy slave and master servers. And allows another server to take control if other crashes or is unavailable. This gives the service a great amount of redundancy. 

**Jarmo**

**Grafana**

**Influxdb**


## Environments

### Production

### System under testing (SUT-CB)

### Foreman

## Building up environments

### Production

### Sut-CB

### Foreman


## Updating environments

### Production

### Sut-CB

### Foreman
