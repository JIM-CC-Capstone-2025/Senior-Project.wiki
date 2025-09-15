# Navigation
* [Overview](#overview)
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

## Risk Mitigation Strategies

1. **Backup Planning:** Ensure critical components have fallback options
2. **Performance Monitoring:** Regular testing to identify bottlenecks early
3. **Security Hardening:** Implement proper network segmentation and access controls
4. **Documentation:** Thorough setup documentation for troubleshooting
5. **Custom Monitoring:** Implement lightweight monitoring solutions for cost tracking

## Value Proposition

This budget maximizes educational outcomes while minimizing financial investment. The hybrid approach provides valuable experience with both local virtualization and cloud services, demonstrating resourcefulness and technical adaptability.

## Recommendation

**Ideal for capstone projects that:**
- Prioritize learning over operational polish
- Demonstrate technical problem-solving skills
- Require minimal ongoing operational costs
- Focus on proof-of-concept rather than production readiness

This budget is **suitable for students with strong technic


***

# Mid-Range Budget Analysis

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

## Risk Mitigation Strategies

1. **Proactive Monitoring:** Leverage included cost monitoring to track spending daily
2. **Storage Optimization:** Use storage monitoring to identify and eliminate waste
3. **Regular SOC Exports:** Scheduled data exports to prevent storage cost accumulation
4. **Budget Alerts:** Configure AWS billing alerts at 75% and 90% thresholds

## Value Proposition

This budget represents a **balanced approach** between cost control and operational simplicity. The consolidated AWS infrastructure reduces complexity while providing professional-grade monitoring and management capabilities essential for a production-ready capstone demonstration.

**ROI Justification:** The additional $139.26 investment provides operational reliability, professional tooling experience, and eliminates infrastructure management overhead, allowing focus on core project objectives.

## Recommendation

**Recommended for capstone projects requiring:**
- Consistent uptime and performance
- Professional presentation to stakeholders  
- Experience with enterprise cloud operations
- Simplified deployment and maintenance workflows

This budget tier strikes an optimal balance between educational value and fiscal responsibility.

***

# Mid-High Range Budget Analysis - Capstone Project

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

## Risk Mitigation Strategies

1. **Enhanced Monitoring:** Leverage comprehensive storage monitoring for proactive management
2. **Resource Right-sizing:** Regular assessment to ensure optimal resource allocation
3. **Cost Controls:** Implement strict budget alerts at multiple thresholds
4. **Performance Baselines:** Establish metrics to justify enhanced resource investment
5. **Backup Strategies:** Ensure critical data protection within AWS ecosystem

## Value Proposition

This budget represents a **premium investment in operational excellence** and performance reliability. The enhanced resources eliminate common bottlenecks while comprehensive monitoring provides visibility into system behavior and cost optimization opportunities.

**Performance Guarantee:** The additional resource allocation ensures consistent performance during critical demonstrations and reduces risk of system-related project delays.


***
