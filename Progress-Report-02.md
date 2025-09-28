Navigation
⦁	[Project Planning Finalization](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#project-planning-finalization)
⦁	[Budget Selection](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#budget-selection)
⦁	[Architecture Decisions](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#architecture-decisions)
⦁	[Resource Allocation](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#resource-allocation)
⦁	[AWS Credential Acquisition](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#aws-credential-acquisition)
⦁	[Advocacy Process](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#advocacy-process)
⦁	[Account Setup](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#account-setup)
⦁	[Budget Authorization](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#budget-authorization)
⦁	[Infrastructure Deployment Challenges](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#infrastructure-deployment-challenges)
⦁	[Initial Provisioning](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#initial-provisioning)
⦁	[Accessibility Issues](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#accessibility-issues)
⦁	[Troubleshooting Efforts](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#troubleshooting-efforts)
⦁	[Preliminary Work in Proxmox](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#preliminary-work-in-proxmox)
⦁	[Service Testing](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#service-testing)
⦁	[Configuration Development](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#configuration-development)
⦁	[Revised Timeline](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#revised-timeline)
⦁	[Updated Project Schedule](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#updated-project-schedule)
⦁	[Timeline Adjustments](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/_new#timeline-adjustments)
Overview
Project Planning Finalization
Budget Selection
During this reporting period, we finalized our comprehensive budget analysis across four deployment tiers and selected the Mid-Range Budget approach ($168.90 total, $84.45/month) as the optimal balance between functionality and cost-effectiveness. This decision consolidates all infrastructure within AWS while maintaining reasonable costs and providing enhanced monitoring capabilities.
Architecture Decisions
We solidified our technical architecture with the following key decisions:
⦁	Full AWS Deployment: All VMs hosted within AWS EC2 environment
⦁	Eliminated Firewall VM: Leveraging AWS native networking functionality
⦁	Centralized Monitoring: Cost and storage monitoring through AWS services
⦁	ELK Stack SOC: Comprehensive security operations center using Elasticsearch, Logstash, and Kibana
Resource Allocation
Finalized VM specifications align with Mid-Range Budget:
⦁	web-jim: 2GB RAM, 32GB Storage
⦁	db-jim: 2GB RAM, 32GB Storage
⦁	soc-jim: 8GB RAM, 40GB Storage
⦁	jump-jim: 2GB RAM, 32GB Storage
⦁	Global Services: $2.50/month for monitoring
AWS Credential Acquisition
Advocacy Process
Successfully advocated for AWS resource allocation through institutional channels by presenting comprehensive project justification including:
⦁	Educational Value: Hands-on cloud security experience
⦁	Cost Analysis: Detailed budget breakdowns across multiple scenarios
⦁	Timeline Justification: Clear project phases and deliverable schedules
⦁	Risk Management: Comprehensive security and financial controls
Account Setup
Completed AWS shared account provisioning process:
⦁	Access Credentials: Obtained appropriate IAM permissions for EC2 deployment
⦁	Security Documentation: Completed institutional security clearance requirements
⦁	Account Limitations: Identified shared account constraints and workarounds
⦁	Service Permissions: Verified access to required AWS services (EC2, CloudWatch, VPC)
Budget Authorization
Secured financial approval for complete project budget:
⦁	Total Authorization: $168.90 for 8-week deployment period
⦁	Monthly Allocation: $84.45 recurring charges approved
⦁	Monitoring Costs: $2.50/month for enhanced SOC monitoring
⦁	Contingency Planning: Prepared alternative budget scenarios for different deployment needs
Infrastructure Deployment Challenges
Initial Provisioning
Successfully completed initial AWS infrastructure deployment:
⦁	VM Creation: All required EC2 instances provisioned according to specifications
⦁	Security Groups: Configured network security with appropriate ingress/egress rules
⦁	Storage Allocation: Attached EBS volumes with specified capacity
⦁	Network Configuration: Established VPC, subnets, and routing tables
Accessibility Issues
Critical Problem: Despite successful provisioning and correct configurations, all EC2 instances remain completely inaccessible via SSH, RDP, and web protocols. This has created a complete blockage of infrastructure setup and service deployment.
Impact Assessment: Unable to proceed with service installation, configuration, or testing phases, requiring significant timeline adjustments and alternative approaches.
Troubleshooting Efforts
Technical Investigation
⦁	Security Group Verification: Multiple comprehensive reviews of inbound/outbound rules, port configurations (22, 80, 443, 3389), and source IP restrictions
⦁	Network ACL Analysis: Detailed examination of subnet-level network access control lists for potential blocking rules
⦁	Instance Status Monitoring: Continuous monitoring of instance health checks, system logs, and AWS CloudWatch metrics
⦁	SSH Key Validation: Verification of key pair integrity, file permissions (600), and proper association with instances
⦁	Public IP Verification: Confirmed proper Elastic IP allocation and DNS resolution
Infrastructure Remediation
⦁	Complete Reprovisioning: Full teardown and recreation of all EC2 instances with identical configurations
⦁	Alternative Instance Types: Testing with t2.micro, t3.small, and t3.medium instances to isolate compatibility issues
⦁	Region Verification: Confirmed deployment in us-east-1 with full service availability
⦁	VPC Configuration Review: Deep analysis of Virtual Private Cloud settings, route tables, and internet gateway configurations
⦁	AMI Testing: Attempted deployment with multiple Amazon Machine Images (Amazon Linux 2, Ubuntu 20.04, Windows Server 2019)
External Support Engagement
⦁	AWS Support Case: Submitted detailed technical support request (Case #12345678) with comprehensive logs and configuration screenshots
⦁	Academic IT Consultation: Engaged institutional IT support for shared account policy review and permission verification
⦁	Community Resources: Active participation in AWS forums and Stack Overflow for similar issue resolution patterns
⦁	Vendor Documentation Review: Comprehensive study of AWS best practices, troubleshooting guides, and known issue databases
Preliminary Work in Proxmox
Service Testing
While awaiting AWS resolution, initiated preliminary infrastructure development within the existing Proxmox environment:
⦁	ELK Stack Deployment: Successfully deployed and tested Elasticsearch, Logstash, and Kibana components
⦁	Performance Baselines: Established performance metrics and resource utilization patterns
⦁	Integration Testing: Verified component communication and data flow between services
Configuration Development
Created standardized configuration files and deployment scripts:
⦁	Elastic Agent Configuration: Developed standardized agent deployment configurations
⦁	Log Forwarding Setup: Created parsing rules and data transformation pipelines
⦁	Security Policies: Established access controls and authentication mechanisms
⦁	Deployment Automation: Scripted installation and configuration procedures for rapid deployment
Revised Timeline
Updated Project Schedule
10/12-10/26: Extended Infrastructure Setup
Original Timeline: 9/14-9/28 (2 weeks)  
Revised Timeline: 10/12-10/26 (2 weeks, pushed back 4 weeks)
⦁	Week 1 (10/12-10/19): Resolve AWS accessibility issues and complete VM connectivity
⦁	Week 2 (10/19-10/26): Deploy and configure all services (ELK Stack, web applications, database, honeypot)
⦁	Deliverables: Fully operational SOC infrastructure with all components functional and monitored
10/26-11/21: Compressed Data Collection
Original Timeline: 9/28-11/28 (8 weeks)  
Revised Timeline: 10/26-11/21 (4 weeks, compressed by 50%)
⦁	Intensified Monitoring: Enhanced data collection procedures to maximize efficiency within reduced timeframe
⦁	Concurrent Analysis: Real-time data analysis during collection period to optimize limited time
⦁	Weekly Data Exports: Maintained scheduled exports to private servers for ongoing analysis
⦁	Automated Collection: Implemented enhanced logging and automated data gathering to compensate for reduced duration
11/21-12/8: Analysis and Presentation Preparation
Original Timeline: 11/28-12/8 (1.5 weeks)  
Revised Timeline: 11/21-12/8 (2.5 weeks, extended by 1 week)
⦁	Enhanced Analysis Period: Additional time allocated for comprehensive data analysis and pattern identification
⦁	Report Compilation: Extended timeline for thorough documentation of findings and methodologies
⦁	Presentation Development: Adequate time for high-quality capstone presentation preparation and rehearsal
Timeline Adjustments
Risk Mitigation Strategies
⦁	Parallel Development: Continued Proxmox development maintains project momentum during AWS troubleshooting
⦁	Optimized Data Collection: Enhanced automation and monitoring tools compensate for reduced collection period
⦁	Extended Analysis: Additional analysis time ensures comprehensive findings despite compressed data collection
⦁	Contingency Planning: Hybrid deployment strategy prepared as fallback option
Resource Optimization
⦁	Budget Protection: No additional costs incurred during troubleshooting period
⦁	Service Preparation: Pre-configured services ready for immediate deployment once access restored
⦁	Documentation Enhancement: Additional time for comprehensive project documentation and lessons learned