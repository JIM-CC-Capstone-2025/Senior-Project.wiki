## Project Overview



## VM Infrastructure

| VM Name | RAM | Storage | Network | IP Address | External Access | Primary Services | Role in Honeypot |
|---------|---------------|-----|---------|---------|------------|-----------------|------------------|------------------|
| **web-jim** | 8 GB | 32 GB | Public Subnet | 10.0.1.100 | Yes (Elastic IP) | NGINX, PHP, Customer Portal | Primary attack vector and public entry point |
| **db-jim** | 4 GB | 32 GB | Private Subnet | 10.0.2.10 | No | MySQL, Customer Data | Lateral movement target and data repository |
| **soc-jim** | 16 GB | 100 GB | Private Subnet | 10.0.2.20 | No | ELK Stack, Monitoring | Centralized logging and threat analysis |
| **jump-jim** | 8 GB | 32 GB | Private Subnet | 10.0.2.30 | No | SSH, Telnet, Management Tools | Internal honeypot for privilege escalation |
