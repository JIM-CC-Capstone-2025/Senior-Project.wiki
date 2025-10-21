# Preliminary Results

This report involved the implementation of services on our Proxmox environment and looking into alternative options for gathering data.

# Progress Completed:

## AWS Budget

Our proposed budgets included the following:

| Name | Total Cost | Info | Link |
| --- | --- | --- | --- |
| Low Range | $29.64 | This minimal-cost approach prioritizes leveraging existing infrastructure and free/low-cost services to maximize resource allocation while maintaining project functionality through a hybrid cloud-local architecture. | [Here](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/Progress-Report-01#low-range-budget-analysis)
| Mid-Range | $168.90 | This mid-tier approach consolidates all infrastructure within AWS, providing centralized management and enhanced monitoring capabilities while maintaining cost consciousness through regular SOC data exports. | [Here](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/Progress-Report-01#mid-range-budget-analysis) |
| Mid-High Range | $224.38 | This premium approach consolidates entire infrastructure within AWS while providing enhanced performance through additional RAM and storage resources. Focuses on optimal performance and comprehensive monitoring for a production-ready demonstration. | [Here](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/Progress-Report-01#mid-high-range-budget-analysis) |
| High-End Budget | $349.48 | This premium-tier approach maximizes infrastructure capabilities through multi-node architecture and comprehensive monitoring. Designed for enterprise-grade performance with advanced logging capabilities and minimal operational constraints. | [Here](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/Progress-Report-01#high-end-budget-analysis) |

We were approved for the High-End budget and moved forward with using AWS.

## AWS Issues

During our AWS environment setup stage, we encountered a significant issue that prevented us from being able to connect to our EC2 instances in any meaningful capacity. We needed to be able to SSH into our boxes to begin installing services and progressing with our project, but were unable.

We tried various troubleshooting methods - both by ourselves and requesting help from Furkan Paligu and Adam Goldstein. A summary of our issues can be found [here](https://docs.google.com/document/d/1Mjd1cSdq7rQ6e_jdp4VWWbaFVOMaeKUCwomDHTtUWas/edit?tab=t.0). We believe we have narrowed down the root cause of the issue to be an organizational permissions issue that prevents us from accessing our boxes and our boxes from reaching the internet. We approached Adam Goldstein to see if he could find a solution; Adam stated that he would take a look at get back to us and after multiple follow ups with no useful help, we abandoned the AWS approach.

## Setbacks

### AWS Setback (Migration to Proxmox)

After abandoning AWS, we decided to continue in Proxmox on the cyber.local network. This comes with some advantages and disadvantages:

- Advantages
    - Immediate access and control over all virtual machines
    - Faster iteration cycles for configuration and testing
    - No cloud service costs during development period
    - Direct network visibility for troubleshooting
    - Flexibility to migrate back to AWS if connectivity issues are resolved
- Disadvantages
    - We must consider how we want to make this honeypot accessible to the internet, as allowing attackers to access it is the main intent. 

This migration does not generally affect our intended infrastructure, except for the new creation of a firewall. However, this is not that significant of a change and will not be an issue.

### Webserver and Database Setbacks

This is likely the biggest setback we have experienced thus far; our files for the webserver and database configurations were lost due to a laptop hardware failure and must be recreated. 

Lost Components:
- Complete NGINX web server configuration files
- PHP application code for customer portal
- MySQL database schema and structure
- Sample telecommunications customer data
- Database user accounts and permissions
- Integration scripts between web application and database

Aside from some minor aspects, we have recovered a good portion of our frontend sections of the webserver and are working to finish the backend work. 

Since the hardware failure, we have made significant progress in rebuilding:

**Completed**:

* Website Frontend: Complete HTML/CSS redesign of JIM Telecommunications site with homepage, services, about, and contact pages
* Images: Most of the webpage's images have been found and added to the webpage.
* Backend Application: PHP-based customer portal with login, dashboard, billing, and support ticket systems (still in need of testing)

**Planned Implementation**:

* Database Infrastructure: MySQL schema designed with tables for customers, service plans, invoices, and payment methods - ready for deployment on db-jim
* Sample Data Generation: Scripts prepared to populate database with realistic telecommunications data for customer accounts
* Vulnerability Integration: Intentional security weaknesses (SQL injection, XSS, file upload) to be implemented for honeypot research purposes

<div align="center">
<img width="420" height="auto" alt="image" src="https://github.com/user-attachments/assets/c93d1ba0-d01d-48eb-adbd-6875416eb06c" />
<br>
<b>Screenshot of the recovered homepage</b> 
</div><br>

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

The web-jim VM has been configured with working internet on the DMZ network. After this basic user accounts were created, and various core dependencies were installed. Nginx was then installed, and updated with our most recent webpage. 

Various work still needs to be done to connect our systems to the jim-db server and ensure our systems are working as intended. After confirming working functionality, work will be done to introduce vulnerabilities into our environment, such as outdated version of Nginx with known vulnerabilities.

### Database

We have installed our MariaDB server and have begun integrating it with our webserver so we can begin collecting data.

We intend to create scripts that will run periodically every day to create 2-4 new users randomly throughout the day, as well as perform some other general functions.

## Alternative options for gathering data

With the significant setback last week, we have begun looking into different options for getting enough honeypot data. Initially, we were expecting to have many weeks to gather data from anyone on the internet, but seeing as this is going to be significantly reduced we have considered options including 1.) continuing with the original plan, 2.) testing ourselves, and 3.) Furkan has offered his pentesting classes as attackers for us to collect data. 

### Option 1.

If we continue with the original plan, we have no to way to guarantee that we will collect enough data with the time remaining. Due to setbacks, we have a fraction of the time that we had originally planned and this path heavily depends on external sources, leaving us at the mercy of strangers.

### Option 2.

By testing ourselves, we could try to generate as much data as possible and use this as the basis of our report.

Alternatively, we could consider a way to systematically implement exploits and abuse them ourselves to test data. We could consider some type of remediation avenue, where we implement a version of a software with a CVE, use the CVE to exploit the service, collect data, and then implement a patch. 

### Option 3.

Furkan has floated the idea of us giving our environment to the eth hack 1 or 2 classes depending on firewall configuration. This would allow us to collect data on current college students actively learning and participating within the realm of ethical hacking. At the current state, we could probably give it to the eth hack 1 students as their is no active firewall rules that segregate connections, if we were to implement a firewall, we would purposefully add one or two vulnerabilities and see if students in eth hack 2 would be able to discover these exploits and use them to gain root access.

### Secret 4th option

We could do some combination of the three and use this data as the basis of our final report.