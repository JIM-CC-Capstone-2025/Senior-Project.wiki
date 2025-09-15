# Navigation
* [Low Range Budget Analysis](#low-range-budget-analysis)
  * [Project Overview](#project-overview)
  * [Budget Strategy](#budget-strategy)
  * [Strengths of This Budget](#strengths-of-this-budget)
  * [Potential Challenges](#potential-challenges)
* [Mid-Range Budget Analysis](#mid-range-budget-analysis)
  * [Project Overview](#project-overview-1)
  * [Budget Strategy](#budget-strategy-1)
  * [Strengths of This Budget](#strengths-of-this-budget-1)
  * [Potential Challenges](#potential-challenges-1)
* [Mid-High Range Budget Analysis](#mid-high-range-budget-analysis)
  * [Project Overview](#project-overview-2)
  * [Budget Strategy](#budget-strategy-2)
  * [Strengths of This Budget](#strengths-of-this-budget-2)
  * [Potential Challenges](#potential-challenges-2)
* [High-End Budget Analysis](#high-end-budget-analysis)
  * [Project Overview](#project-overview-3)
  * [Budget Strategy](#budget-strategy-3)
  * [Strengths of This Budget](#strengths-of-this-budget-3)
  * [Potential Challenges](#potential-challenges-3)
## Overview

# Low Range Budget Analysis				
| VM Name  | RAM (GB) | Storage (GB) | AWS Services Needed | Price/Month | Notes                                                     |
|----------|----------|--------------|---------------------|-------------|-----------------------------------------------------------|
| fw-jim   |        1 |           16 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| db-jim   |        2 |           32 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| soc-jim  |       16 |          100 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| jump-jim |        4 |           32 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| web-jim  |        2 |           32 |                 EC2 |      $14.82 |                                                           |

## Project Overview
**Duration:** 8 weeks  
**Total Budget:** $29.64 ($14.82/month)  
**Infrastructure:** AWS Shared Account + Cyber.local Proxmox Environment  
**Global Services:** None

## Budget Strategy
This minimal-cost approach prioritizes leveraging existing infrastructure and free/low-cost services to maximize resource allocation while maintaining project functionality through a hybrid cloud-local architecture.

## Strengths of This Budget

### Cost Efficiency
- **Hybrid Infrastructure:** Smart use of cyber.local environment reduces AWS dependency
- **Shared Resources:** AWS shared account minimizes individual costs
- **Scalable VM Allocation:** Can adjust resources based on actual needs within cyber.local
- **Maximum Resource Utilization:** Low overhead allows budget focus on core functionality

### Technical Benefits
- **Local Development:** Faster iteration and testing in cyber.local environment
- **Cloud Integration:** AWS components provide real-world deployment experience
- **Cost Control:** Predictable monthly spending with minimal variable costs
- **Learning Opportunity:** Experience with hybrid cloud architectures

## Potential Challenges

### Infrastructure Limitations
- **AWS Feature Restrictions:** Limited access to premium AWS services and features
- **Performance Constraints:** Shared resources may impact performance during peak usage
- **Connectivity Dependencies:** Proxy setup between AWS and cyber.local adds complexity

### Operational Risks
- **Single Points of Failure:** Heavy reliance on cyber.local infrastructure
- **Campus Network Dependency:** Potential downtime during maintenance or outages
- **Security Considerations:** Potential exposure of backend systems on campus network
- **Scalability Ceiling:** Limited ability to handle unexpected load increases

### Monitoring Gaps
- **No Built-in Monitoring:** Lack of cost and storage monitoring services
- **Manual Oversight Required:** Need for custom monitoring solutions


***

# Mid-Range Budget Analysis

| VM Name  | RAM (GB) | Storage (GB) | AWS Services Needed | Price/Month | Notes                                                     |
|----------|----------|--------------|---------------------|-------------|-----------------------------------------------------------|
| fw-jim   | n/a      | n/a          |                 n/a |       $0.00 | Being replaced through Amazon's networking functionality. |
| db-jim   |        2 |           32 |                 EC2 |      $14.82 |                                                           |
| soc-jim  |        8 |           40 |                 EC2 |      $39.99 |                                                           |
| jump-jim |        2 |           32 |                 EC2 |      $14.82 |                                                           |
| web-jim  |        2 |           32 |                 EC2 |      $14.82 |                                                           |

## Project Overview
**Duration:** 8 weeks  
**Total Budget:** $168.90 ($84.45/month)  
**Infrastructure:** Full AWS Deployment  
**Global Services:** Cost monitoring, Storage monitoring for SOC ($2.50/month)

## Budget Strategy
This mid-tier approach consolidates all infrastructure within AWS, providing centralized management and enhanced monitoring capabilities while maintaining cost consciousness through regular SOC data exports.

## Strengths of This Budget

### Unified Infrastructure
- **Single Platform:** All VMs hosted within AWS ecosystem
- **Integrated Monitoring:** Built-in cost and storage monitoring capabilities
- **Simplified Architecture:** Eliminates complex proxy configurations between environments

### Operational Benefits
- **Enhanced Reliability:** No dependency on campus infrastructure availability
- **Professional Tooling:** Access to enterprise-grade AWS monitoring and management tools
- **Scalability:** Easier resource adjustment within AWS environment

### Security & Compliance
- **Consolidated Security:** Single security perimeter to manage and monitor
- **AWS Native Tools:** Leverage AWS security services and compliance frameworks

## Potential Challenges

### Cost Management
- **Higher Monthly Spend:** 5.7x increase over low-range budget
- **AWS Dependency:** Complete reliance on AWS pricing and service availability
- **Cost Overrun Risk:** Potential for expenses to exceed projections without careful monitoring

### Technical Limitations
- **Shared Account Constraints:** Still operating within shared AWS account limitations
- **Resource Competition:** Potential conflicts with other users on shared infrastructure

***

# Mid-High Range Budget Analysis

| VM Name  | RAM (GB) | Storage (GB) | AWS Services Needed | Price/Month | Notes                                                    |
|----------|----------|--------------|---------------------|-------------|----------------------------------------------------------|
| fw-jim   |      n/a |          n/a |                 n/a |          $0 | Being replaced through Amazon's networking functionality |
| db-jim   |        2 |           32 | EC2                 |      $14.82 |                                                          |
| soc-jim  |        8 |           80 | EC2                 |      $43.19 |                                                          |
| jump-jim |        4 |           32 | EC2                 |      $27.09 |                                                          |
| web-jim  |        4 |           32 | EC2                 |      $27.09 |                                                          |

## Project Overview
**Duration:** 8 weeks  
**Total Budget:** $224.38 ($112.19/month)  
**Infrastructure:** Full AWS Deployment with Enhanced Resources  
**Global Services:** Cost monitoring, Storage monitoring for SOC ($8.00/month)

## Budget Strategy
This premium approach consolidates entire infrastructure within AWS while providing enhanced performance through additional RAM and storage resources. Focuses on optimal performance and comprehensive monitoring for a production-ready demonstration.

## Strengths of This Budget

### Performance Optimization
- **Enhanced Web Server Performance:** Extra RAM ensures stable performance under load
- **Sufficient Storage Capacity:** Above bare minimum storage prevents frequent log cleanup
- **Reduced Operational Overhead:** Less active monitoring required due to resource buffer

### Operational Excellence
- **Localized Infrastructure:** All VMs within single accessible AWS environment
- **Comprehensive Monitoring:** Enhanced storage monitoring ($8/month) for detailed insights
- **Streamlined Project Management:** Access to full range of AWS tools and resources
- **Production-Ready Architecture:** Sufficient resources for stakeholder demonstrations

### Maintenance Benefits
- **Reduced Log Management:** Less frequent SOC VM log emptying requirements
- **Performance Headroom:** Buffer capacity prevents resource-related issues
- **Professional Presentation:** Consistent performance during critical demonstrations

## Potential Challenges

### Cost Considerations
- **Significant Investment:** 7.6x increase over low-range budget
- **AWS Lock-in:** Complete dependency on AWS ecosystem and pricing
- **Resource Utilization Risk:** Potential for over-provisioning beyond actual needs

### Operational Dependencies
- **Single Platform Risk:** Complete reliance on AWS availability and performance
- **Shared Account Limitations:** Still constrained by shared AWS account policies
- **Cost Escalation Potential:** Risk of expenses exceeding projections without careful governance


***

# High-End Budget Analysis

| VM Name  | RAM (GB) | Storage (GB) | AWS Services Needed | Price/Month | Notes                                               |
|----------|----------|--------------|---------------------|-------------|-----------------------------------------------------|
| fw-jim   |      n/a |          n/a |                 n/a |          $0 | Replaced through Amazon's networking functionality. |
| db-jim   |        4 |           32 | EC2                 |      $27.09 |                                                     |
| soc-jim  |       16 |          100 | EC2                 |         $69 |                                                     |
| jump-jim |        8 |           32 | EC2                 |      $39.35 |                                                     |
| web-jim  |        8 |           32 | EC2                 |      $39.35 |                                                     |

## Project Overview
**Duration:** 8 weeks  
**Total Budget:** $349.48 ($174.74/month)  
**Infrastructure:** Full AWS Deployment with Premium Resources  
**Global Services:** Cost monitoring, Storage monitoring for SOC ($10.00/month)

## Budget Strategy
This premium-tier approach maximizes infrastructure capabilities through multi-node architecture and comprehensive monitoring. Designed for enterprise-grade performance with advanced logging capabilities and minimal operational constraints.

## Strengths of This Budget

### Advanced Architecture
- **Multi-node SoC Server:** Distributed architecture providing enhanced reliability and performance
- **Enterprise-grade Logging:** Stronger logging and analysis capabilities through distributed infrastructure
- **Localized VM Management:** All resources within single accessible AWS environment
- **Premium Storage Monitoring:** $10/month monitoring for comprehensive insights and analytics

### Operational Excellence
- **Minimal Log Management:** Significantly reduced need for active log offloading and maintenance
- **Enhanced Reliability:** Multi-node architecture provides redundancy and fault tolerance
- **Professional Tooling:** Access to full spectrum of AWS enterprise tools and resources
- **Performance Headroom:** Substantial resource buffer for peak load scenarios

### Learning & Development Value
- **Advanced Architecture Experience:** Hands-on experience with distributed systems design
- **Enterprise Monitoring:** Exposure to production-grade monitoring and observability tools
- **Scalability Patterns:** Understanding of multi-node deployment strategies

## Potential Challenges

### Financial Considerations
- **Premium Investment:** 11.8x increase over low-range budget ($349.48 vs $29.64)
- **Significant Monthly Commitment:** $174.74/month represents substantial ongoing cost
- **AWS Dependency:** Complete reliance on AWS ecosystem and pricing structure

### Operational Complexity
- **Advanced Architecture Management:** Multi-node systems require sophisticated operational knowledge
- **Over-engineering Risk:** Potential for complexity beyond capstone project requirements
- **Resource Optimization:** Challenge to fully utilize premium resource allocation

### Risk Factors
- **Budget Overrun Potential:** High baseline costs increase risk of exceeding financial limits
- **Shared Account Constraints:** Premium resources still limited by shared AWS account policies

# Timeline
## 9/14-9/28
**Infrastructure Setup**
- During this period, we will implement our infrastructure on AWS
- This includes our firewall, web server, webpage, Database, SOC, and our honeypot
- Our SOC will be a local box, separated from our web boxes, and will be composed of an ELK Stack
- All boxes will have an Elastic Agent and will send logs to our SOC box

## 9/28-11/28
**Data Collection**
- During this period, we are letting infrastructure run
- The point of this period to let our SOC collect data
- We want our infrastructure to being poked and prodded at
- We will periodically (likely weekly) export data to private servers.
- This period is the most important, as we will use the data collected for our presentation

**Data Analysis**
- We will analyze the data exported each week.
- We are looking for data indicating intrusions, files being imported and exported, and and persistence mechanisms.
- Using this data, we will compile our report(s).


## 11/28-12/8
**Capstone Presentation**
- During this period, we will use the data collected during the Data Collection phase to present our findings
- Here we will explore topics such as, bad actor identity, what data was targeted, what forms of intrusion were used
- We also will look at things like, what did our logs says, did our SOC detect any intrusions, what was left behind by bad actors