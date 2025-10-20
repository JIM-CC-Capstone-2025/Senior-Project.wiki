# Overview

This report involved the implementation of services on our Proxmox environment and looking into alternative options for gathering data.

# Progress Completed:

## Setup of our ELK Stack

* Kibana and Elasticsearch are configured
 
* Kibana dashboard is up and working

* Elasticsearch is receiving information

* Keys have been generated and are stored in kibana.yml to allow for alerts to be set up

* Default Elastic Alerts have been installed

* Web, soc, db, jump and firewall have filebeat and metricbeat installed and configured

* Kibana is tracking logs, and the status of each machine, such as CPU usage, RAM usage, and disk space

## Setup of our Webserver and DB VMs

### Webserver

### Database

We have installed our MariaDB server and have begun integrating it with our webserver so we can begin collecting data.

We intend to create scripts that will run periodically every day to create 2-4 new users randomly throughout the day, as well as perform some other general functions.

## Alternative options for gathering data

With the significant setback last week, we have begun looking into different options for getting enough honeypot data. Initially, we were expecting to have many weeks to gather data from anyone on the internet, but seeing as this is going to be significantly reduced we have considered options including 1.) continuing with the original plan, 2.) testing ourselves, and 3.) Furkan has offered his pentesting classes as attackers for us to collect data. 

### Option 1.

### Option 2.

### Option 3.
