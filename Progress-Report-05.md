# Navigation

- [Progress Completed](#progress-completed)
- [Webpage Development](#webpage-development)
  - [Dashboard Evolution](#dashboard-evolution)
  - [Enhanced Dashboard Features](#enhanced-dashboard-features)
  - [Additional Supporting Pages](#additional-supporting-pages)
- [SOC Development](#soc-development)
- [Firewall Configurations](#firewall-configurations)
- [jump02-jim Configuration](#jump02-jim-configuration)
- [Assignment Development & Penetration Testing](#assignment-development--penetration-testing)
- [System Prepping](#system-prepping)
- [VM Deployment](#vm-deployment)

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

#### Dashboard Evolution

The initial dashboard implementation was minimal, displaying only basic customer information in a simple card layout. After review, we determined it needed significantly more functionality and polish.

#### Enhanced Dashboard Features

We redesigned the dashboard as a multi-tabbed interface with five main sections:

**Overview Tab**: Displays account summary information, data usage visualization with a colored progress bar showing monthly consumption, and quick action buttons linking to common tasks like paying bills and contacting support.

<img alt="image" src="https://github.com/user-attachments/assets/b998deb0-1e45-4b58-ad1f-cd0339d33dfa" />


**My Services Tab**: Shows all active service plans in a professional table format with service type, plan name, monthly cost, activation date, and color-coded status badges. Includes links to upgrade services or request changes.

<img src="https://github.com/user-attachments/assets/88af02f1-33e3-4e06-b810-d2c45beac96d" />

**Billing Tab**: Presents invoice history in tabular format with payment status indicators and dates. Displays saved payment methods with masked card numbers. Originally the "Add Payment Method" button was non-functional, which we addressed with a separate page.

<img src="https://github.com/user-attachments/assets/dbcdfafe-6cf2-4314-a53d-379cfe54881f" />

**Support Tab**: Lists recent support tickets with subjects, messages, status badges, and timestamps. Includes contact information for phone and email support.

<img src="https://github.com/user-attachments/assets/ae6f6819-00a9-429c-83af-1624b189903a" />


**Account Settings Tab**: Provides an editable form for updating contact information (email, phone, address details) with real-time database updates. Originally included non-functional security buttons which we later implemented as separate pages.

<img src="https://github.com/user-attachments/assets/e9c6aff5-2b7d-4d36-b82a-a23f514d1d01" />

The dashboard integrates the JIM Telecommunications logo in the header and uses JavaScript for seamless tab switching without page reloads.

#### Additional Supporting Pages

To complete the dashboard functionality, we developed several additional PHP files:

**support.php**: Standalone support ticket page featuring the JIM logo and consistent navigation. Allows customers to submit new support tickets with subject and message fields. Displays ticket history with status indicators and creation timestamps. Includes intentional XSS vulnerabilities through unsanitized message storage.

**add-payment.php**: Dedicated page for adding payment methods. Accepts card number, expiry date, CVV, and billing address. Stores information directly in the database without encryption (intentional vulnerability for honeypot purposes). Includes success messaging and proper navigation back to dashboard.

**change-password.php**: Password change functionality that verifies current password, validates new password confirmation and minimum length requirements, then updates the customer record. Passwords are stored in plaintext (intentionally insecure) to facilitate honeypot research.

**invoice.php**: Invoice viewer displaying company letterhead, customer billing information, itemized service charges, and payment details. Includes print functionality and is intentionally vulnerable to unauthorized access through unvalidated invoice ID parameters.

**contact-submit.php**: Processes contact form submissions from the public website, stores inquiries in the database, and displays a thank you message with options to return to the homepage.

### SOC Development

Our SOC box is now collecting both DB logs and Apache Logs. DB logs were easy to setup, we had already had filebeat installed on our DB box, it was a matter of enabling the db module. Running that command enabled the modules.d file that I modified with the paths of the db log files. I verified that these showed up in our Kibana instance, which they did. Ngnix was a little harder. Same process in enabling the module using filebeat, however nginx splits its logs separate files. This is easily specifiable in the modules.d log by using a *. However when I attempted to do this it didn't populate Kibana and crashed filebeat. I tested the configuration multiple times, and it passed each time, however it still kept crashing filebeat. I finally deleted and readded the modules.d file, and it fixed it. Best guess is some error in the syntax that I couldn't find. Finally restarting filebeat worked, and it populated in Kibana. We also redeployed Jump, so metricbeat is logging computer components and filebeat is logging SSH logs.

<img width="499" height="145" alt="image" src="https://github.com/user-attachments/assets/9e2577e0-178c-4c03-94f8-24334fec04da" />

Nginx Log

<img width="807" height="201" alt="image" src="https://github.com/user-attachments/assets/96cccfac-6ffa-4b84-ae38-4d9ceef62800" />

Db Logs

<img width="639" height="307" alt="image" src="https://github.com/user-attachments/assets/a099712f-9434-46f5-9bd3-4bc942144e27" />

Jump02 SSH log

### Firewall Configurations

The local firewall on `soc-jim` was adjust to disabled ping, SSH, HTTP, and HTTPs access. This was done in the goal to make the SOC box as invisible as possible. 


<div align="center">
<img src="https://github.com/user-attachments/assets/21977e64-5c86-45f5-988b-463005dbad42" />
<br>
<b>Firewall rules on `soc-jim`</b> 
</div><br>

Additionally `fw-jim` has been adjusted, preventing outside web access to `web01-jim`. 

### `jump02-jim` Configuration

`jump02-jim` was remade on a Debian9 box to utilize an old SSH CVE that allows for user enumeration. The box was initially set up without using network mirrors and then [this](https://github.com/JIM-CC-Capstone-2025/Senior-Project/blob/main/openssh/script.sh) script was run on the box to complete the SSH setup.

Next, users were created and a new firewall rule was created to allow for port forwarding SSH to the new box.

<img width="388" height="228" alt="image" src="https://github.com/user-attachments/assets/bf3eefcf-9135-4e76-9ada-e6af08d47a20" />

### Assignment Development & Penetration Testing

As requested, a extra credit assignment and a sample techjournal were created - they can both be found [here.](https://github.com/JIM-CC-Capstone-2025/Senior-Project/wiki/Scenario)

The assignment expects that users will use `nmap`, `ssh`, their favorite brute-forcing tool, and a tool like `hashcat`. 

### System Prepping

We disabled the users on our environment, minus SOC and vyos and created new users with passwords found in rockyou.txt in preparation for deployment to the Ethical Hacking 1 class. Generic user accounts were also created.

### VM Deployment
After confirming working functionality and vulnerabilities, the VM environment was cloned into the ETHHACK-01 section within Proxmox, and students were deployed a new `kali-jim` VM for working within our environment. This required additional reconfiguration on various course gateways and firewalls. These were quality checked along with the various VMs.

<img width="259" height="167" alt="image" src="https://github.com/user-attachments/assets/33a25e58-f8fe-4059-9ff0-d29883772eb4" />
