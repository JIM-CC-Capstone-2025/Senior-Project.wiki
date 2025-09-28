## Project Overview


## VM Infrastructure

| VM Name | Instance Type | RAM | Storage | Network | IP Address | External Access | Primary Services | Role in Honeypot |
|---------|---------------|-----|---------|---------|------------|-----------------|------------------|------------------|
| **web-jim** | t3.small | 2 GB | 32 GB | Public Subnet | 10.0.1.100 | Yes (Elastic IP) | NGINX, PHP, Customer Portal | Primary attack vector and public entry point |
| **db-jim** | t3.small | 2 GB | 32 GB | Private Subnet | 10.0.2.10 | No | MySQL, Customer Data | Lateral movement target and data repository |
| **soc-jim** | t3.large | 8 GB | 80 GB | Private Subnet | 10.0.2.20 | No | ELK Stack, Monitoring | Centralized logging and threat analysis |
| **jump-jim** | t3.small | 2 GB | 32 GB | Private Subnet | 10.0.2.30 | No | SSH, Telnet, Management Tools | Internal honeypot for privilege escalation |
