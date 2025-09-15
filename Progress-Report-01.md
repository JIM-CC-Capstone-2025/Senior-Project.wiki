# Navigation
* [Overview](#overview)
## Overview
## Budget Planning
### Budget 01 - Low-range					
| VM Name  | RAM (GB) | Storage (GB) | AWS Services Needed | Price/Month | Notes                                                     |
|----------|----------|--------------|---------------------|-------------|-----------------------------------------------------------|
| fw-jim   |        1 |           16 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| db-jim   |        2 |           32 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| soc-jim  |       16 |          100 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| jump-jim |        4 |           32 |                 n/a |          $0 | Hosted on cyber.local, connects to web-jim through proxy. |
| web-jim  |        2 |           32 |                 EC2 |      $14.82 |                                                           |

**Duration**: 8 weeks
**Total Budget**: $29.64 ($14.82/month)
**Infrastructure**: AWS Shared Account + Cyber.local Proxmox Environment
**Budget Strategy**:
This minimal-cost approach prioritizes leveraging existing infrastructure and free/low-cost services to maximize resource allocation while maintaining project functionality.

**Strengths of This Budget**:

* Cost Efficiency:
    * Hybrid Infrastructure: Smart use of cyber.local environment reduces AWS dependency
    * Shared Resources: AWS shared account minimizes individual costs
    * Scalable VM Allocation: Can adjust resources based on actual needs within cyber.local
* Technical Benefits:
    * Local Development: Faster iteration and testing in cyber.local environment
    * Cloud Integration: AWS components provide real-world deployment experience
    * Cost Control: Predictable monthly spending with minimal variable costs

**Potential Challenges**:
* Infrastructure Limitations:
    * AWS Feature Restrictions: Limited access to premium AWS services and features
    * Performance Constraints: Shared resources may impact performance during peak usage
    * Connectivity Dependencies: Proxy setup between AWS and cyber.local adds complexity

Operational Risks:
    * Single Points of Failure: Heavy reliance on cyber.local infrastructure
    * Security Considerations: Potential exposure of backend systems on campus network
    * Scalability Ceiling: Limited ability to handle unexpected load increases

**Risk Mitigation Strategies**

* Backup Planning: Ensure critical components have fallback options
* Performance Monitoring: Regular testing to identify bottlenecks early
* Security Hardening: Implement proper network segmentation and access controls
* Documentation: Thorough setup documentation for troubleshooting



## Semester Roadmap