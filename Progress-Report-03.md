# Navigation
## Overview
This report involved a significant infrastructure pivot from AWS to Proxmox due to persistent connectivity issues. Despite this setback, we have made some progress in establishing our honeypot environment with functional networking, firewall configurations, and the foundation for our telecommunications services. The goal is to remain on track for the December 8th capstone presentation, with an adjusted timeline accommodating the platform migration.
## Progress completed:
### Infrastructure Migration: AWS to Proxmox
#### Decision Rationale
After extensive troubleshooting efforts spanning two weeks, Team JIM made the strategic decision to migrate from AWS to Proxmox for honeypot infrastructure deployment. Despite investigation of IAM permissions, security group configurations, VPC routing, and testing from multiple network locations, we were unable to resolve SSH connectivity issues preventing access to our EC2 instances.

The Proxmox migration offers several advantages for our development phase:

* Immediate access and control over all virtual machines
* Faster iteration cycles for configuration and testing
* No cloud service costs during development period
* Direct network visibility for troubleshooting
* Flexibility to migrate back to AWS if connectivity issues are resolved<html>


### Current Infrastructure Status
<p class="whitespace-normal break-words">We have successfully deployed our honeypot environment within the Champlain College Proxmox infrastructure (cyber.local). All core virtual machines are operational with the following specifications:</p>

VM Name | RAM | Storage | Network | IP Address | Status
-- | -- | -- | -- | -- | --
web-jim | 8 GB | 32 GB | Public Subnet (DMZ) | 10.0.1.100 | Running
db-jim | 4 GB | 32 GB | Private Subnet (LAN) | 10.0.2.10 | Running
soc-jim | 16 GB | 100 GB | SOC Subnet | 10.0.3.10 | Running
jump-jim | 8 GB | 32 GB | Private Subnet (LAN) | 10.0.2.30 | Running
fw-jim | 2 GB | 16 GB | WAN/DMZ/LAN | Multiple interfaces | Running


### Network Architecture
Our Proxmox deployment maintains the same logical network segmentation as originally designed for AWS:
```
Internet (WAN: 10.0.17.0/24)
    |
    ▼
fw-jim (10.0.17.200)
    |
    ├── DMZ Subnet (192.168.2.0/24)
    │   └── web-jim (192.168.2.100)
    │
    ├── LAN Subnet (192.168.1.0/24)
    │   ├── db-jim (192.168.1.10)
    │   └── jump-jim (192.168.1.30)
    │
    └── SOC Subnet (192.168.3.0/24)
        └── soc-jim (192.168.3.10)
```

### Future AWS Consideration:
While Proxmox serves our immediate development needs, we have not permanently abandoned AWS deployment. If AWS connectivity issues are resolved or if we determine cloud hosting provides significant advantages for the data collection phase, we will consider migration. Our current Proxmox configurations are documented to facilitate potential future AWS deployment.

## Web Server and Database Recovery

### Infrastructure Loss Incident

During this reporting period, we experienced a significant setback due to a team member's laptop hardware failure. This incident resulted in the loss of our web server and database configurations, which had been in active development on a local virtual machine prior to deployment in the Proxmox environment.

**Lost Components:**
- Complete NGINX web server configuration files
- PHP application code for customer portal
- MySQL database schema and structure
- Sample telecommunications customer data
- Database user accounts and permissions
- Integration scripts between web application and database

While we have screenshots and documentation of the previous website design, the actual implementation code and database structure must be rebuilt from scratch.

### Website Recovery Status

**Current Progress:**

We have successfully recovered the HTML/CSS structure of our JIM Telecommunications website. The frontend design, which presents a professional telecommunications company interface, has been restored and is functional. Key components include:

- **Homepage Design:** Professional telecom company branding with navigation
- **Service Sections:** Internet services and cloud solutions descriptions
- **Customer Portal UI:** Login interface and account management sections
- **Responsive Layout:** Mobile-friendly design with modern CSS styling
- **Visual Assets:** Company logo, service icons, and hero images

**Screenshot Reference:**

The recovered website matches our previous design specifications, presenting JIM Telecommunications as a legitimate regional telecommunications provider serving Rutland County, Vermont.

**Remaining Work:**

The frontend HTML is complete, but backend functionality requires complete reimplementation:

1. **PHP Backend Development:**
   - Customer authentication system
   - Session management
   - Database connection handling
   - Account management functionality
   - Billing information display

2. **Database Reconstruction:**
   - MySQL schema design for customer data
   - Billing records structure
   - Employee account tables
   - Service records and usage logs
   - Intentional vulnerability insertion for honeypot purposes

3. **Integration Work:**
   - Connect PHP application to MySQL database
   - Implement SQL queries for customer portal
   - Configure proper (and intentionally vulnerable) authentication
   - Set up logging for all database interactions

4. **Security Considerations:**
   - Intentional SQL injection vulnerabilities in login forms
   - Cross-site scripting (XSS) opportunities in user input fields
   - Weak session management for session hijacking opportunities
   - File upload functionality with minimal validation

### ELK Stack Progress

**Kibana**
- Currently running on localhost using port 5601
- Kibana is currently working, detecting the elasticsearch instance and displaying at webpage http://localhost:5601
- Need to configure dashboard to allow for us to track logs, and statuses of machines

**Elasticsearch**
- currently running at http://192.168.1.3:9200
- running on ip because other machines' agents need to be able to reach and communicate with our elasticsearch database

**Logging/filebeat**
- Currently installed on soc-jim
- Not configured yet, work in progress
- Testing on soc-jim before deploying filebeat on other devices

### Recovery Timeline

**Week of October 14-20:**
- Complete MySQL database schema design
- Generate realistic sample customer data
- Implement basic PHP backend for customer portal

**Week of October 21-27:**
- Integrate web application with database
- Add intentional security vulnerabilities
- Configure comprehensive logging
- Deploy to web-jim in Proxmox environment

**Week of October 28 - November 3:**
- Complete testing of all website functionality
- Verify intentional vulnerabilities are exploitable
- Ensure proper logging captures attack attempts
- Final deployment preparation



