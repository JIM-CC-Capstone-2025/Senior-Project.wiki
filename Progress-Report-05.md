# Navigation
## Progress completed
At this point our environment was completed, and readied for passing on to attackers. This included:
* Webpage development:
    * Creating a log in dashboard, and various user functions within the JIM Telecom webpage.
    * Various CSS improvements.
* SOC development: 
    * Set up and tested Nginx log collection.
* Firewall configurations:
    * Set up firewall to prevent outside access to web server.
    * Local firewall on `soc-jim` to prevent any network traffic outside of logging.
* `jump02-jim` configuration:
    * Introduced outdated and vulnerable packages.
* Penetration testing:
    * Ran through several potential attack scenarios, confirming ability for exfiltration within systems.
* Assignment development:
    * Developed various deliverables for students.
* System prepping:
    * Removed/disabled our standard users/accounts.
    * Changed temporary passwords within various system.
* VM Deployments:
    * Deployed VMs to the ETHHACK environment.

### Webpage Development
### SOC Development

Our SOC box is now collecting both DB logs and Apache Logs. DB logs were easy to setup, we had already had filebeat installed on our DB box, it was a matter of enabling the nginx module. Running that command enabled the modules.d file that I modified with the paths of the nginx log files. 

### Firewall Configurations
### `jump02-jim` Configuration
### Penetration testing
### Assignment Development
### System Prepping
### VM Deployment
