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

Our SOC box is now collecting both DB logs and Apache Logs. DB logs were easy to setup, we had already had filebeat installed on our DB box, it was a matter of enabling the db module. Running that command enabled the modules.d file that I modified with the paths of the db log files. I verified that these showed up in our Kibana instance, which they did. Ngnix was a little harder. Same process in enabling the module using filebeat, however nginx splits its logs separate files. This is easily specifiable in the modules.d log by using a *. However when I attempted to do this it didn't populate Kibana and crashed filebeat. I tested the configuration multiple times, and it passed each time, however it still kept crashing filebeat. I finally deleted and readded the modules.d file, and it fixed it. Best guess is some error in the syntax that I couldn't find. Finally restarting filebeat worked, and it populated in Kibana.

<img width="499" height="145" alt="image" src="https://github.com/user-attachments/assets/9e2577e0-178c-4c03-94f8-24334fec04da" />

Nginx Log



### Firewall Configurations

The local firewall on `soc-jim` was adjust to disabled ping, SSH, HTTP, and HTTPs access. This was done in the goal to make the SOC box as invisible as possible. 


<div align="center">
<img src="https://github.com/user-attachments/assets/21977e64-5c86-45f5-988b-463005dbad42" />
<br>
<b>Firewall rules on `soc-jim`</b> 
</div><br>

Additionally `fw-jim` has been adjusted, preventing outside web access to `web01-jim`. 

### `jump02-jim` Configuration
### Penetration testing
### Assignment Development
### System Prepping

We disabled the users on our environment, minus SOC and vyos and created new users with passwords found in rockyou.txt in preperation for deployment to the Ethical Hacking 1 class.

### VM Deployment
