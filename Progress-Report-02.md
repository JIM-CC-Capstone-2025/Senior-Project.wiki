# Navigation
## Overview 

* [Project Timeline](#project-timeline)
  * [Phase 1](#phase-1-AWS-Infrastructure-Setup)
  * [Phase 2](#phase-2)
  * [Phase 3](#phase-3)
  * [Phase 4](#phase-4)
# Project Timeline

We have created a visual representation of our timeline.
<img width="1920" height="3578" alt="image" src="https://github.com/user-attachments/assets/7b66c89d-73aa-4ca5-9047-9c5bb7d5172f" />

## Phase 1:AWS Infrastructure Setup

Here is where we deploy our core infrastructure and ensure we have AWS access. Here is where we will test connectivity, launch our ec2 instances, configure ssh access and networking. We also will deploy our VPC, subnets and create security groups.

## Phase 2:Core Services Deployment

In this phase, we will be deploying all the services our infrastructure will be running. We will deploy our JIM telecommunications website on our web-jim machine. We will also configure our mySQL database filled with fake data, and set up our ELK stack on soc-jim. We will also configure our honeypot on jump-jim and add basic customer service portal functionality.

## Phase 3:Security and Monitoring

This is where we setup our monitoring software and configure our security. In this phase, we will deploy elastic agents across all our boxes, ensuring comprehensive logs and alerts and setup. We will automate our data exports, and add intentional vulnerabilities to our honeypot. Finally(time permitting) we may set up advanced services such as VoIP.

## Phase 4:Data Collection

This phase focuses on our system gaining data through attacks. Here is where we will open security groups to external access, promote our honeypot for attacks, and monitor and export data continuously. We also will be adding weekly data exports and analysis. If we do not gain enough data, we will open our system to controlled attack testing.

## Phase 5:Analysis and Presentation

In our final phase, we will be analyzing all of the collected data and preparing our capstone presentation. Here we will analyze attack patterns and intelligence, document our findings into a final report, create recommendations for a real world implementation, and prepare our presentation

# Github Organization

Within our github repository, we assigned IP Addresses, necessary specs for each machine, subnets, services, roles and external access for each machine within a table.

| VM Name | RAM | Storage | Network | IP Address | External Access | Primary Services | Role in Honeypot |
|---------|-----|---------|---------|------------|-----------------|------------------|------------------|
| **web-jim** | 8 GB | 32 GB | Public Subnet | 10.0.1.100 | Yes (Elastic IP) | NGINX, PHP, Customer Portal | Primary attack vector and public entry point |
| **db-jim** | 4 GB | 32 GB | Private Subnet | 10.0.2.10 | No | MySQL, Customer Data | Lateral movement target and data repository |
| **soc-jim** | 16 GB | 100 GB | SOC Subnet | 10.0.3.10 | No | ELK Stack, Monitoring | Centralized logging and threat analysis |
| **jump-jim** | 8 GB | 32 GB | Private Subnet | 10.0.2.30 | No | SSH, Telnet, Management Tools | Internal honeypot for privilege escalation |

# AWS SSH Access Failure

While configuring our ec2 instances with our provided AWS account, we ran into an SSH error. We have created a report on our issue, and also our steps in attempting to configure our EC2 instances. As our accounts were given to us, we have reached out to Adam inquiring on what the root of the issue is. Here is our report, https://docs.google.com/document/d/1Mjd1cSdq7rQ6e_jdp4VWWbaFVOMaeKUCwomDHTtUWas/edit?usp=sharing


# JIM Telecommunications Task Checklist

We created a tasklist(https://docs.google.com/document/d/1H38K4cc4qewIBFAi8FwpeMVa929rwQ80wK9rRmLpe5k/edit?tab=t.0#heading=h.e8tb1u55dreu) for the steps remaining for our infrastructure setup.