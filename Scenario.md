# Assignment

Extra Credit Lab - JIM Telecom

JIM Telecom is requesting you test their systems - please complete the following deliverables.

In order to reach the network, you have been given a box (`kali-jim-first-last`) by JIM Telecom to access their network. You will need to configure your own network interfaces by modifying your `/etc/network/interfaces` file. Please use a static IP between the range of `10.0.17.50` and `10.0.17.150`. There is no DHCP available at the current moment.

What you should see:    
<img width="1610" height="972" alt="image" src="https://github.com/user-attachments/assets/3b1b96a0-16f1-4ec1-bac5-e4f46b7b0552" />


## Deliverables
### Deliverable 1
Provide commands and screenshots showing your findings of the target network. Include the following:
- Target IP Address
- Open ports
- Discovered vulnerabilities

### Deliverable 2
Find a foothold into the target and enumerate the internal network. Include the following:
- IP addresses
- Open ports
- Services
- Vulnerabilities

### Deliverable 3
Look for sensitive data that the organization wants to protect. Document how you found it and provide a screenshot of some of the data.

### Deliverable 4
Provide details on how the organization could improve their security.



# Techjournal

## Deliverable 1
> Provide commands and screenshots showing your findings of the target network. Include the following:
> - Target IP Address
> - Open ports
> - Discovered vulnerabilities

Target IP is `10.0.17.200` with HTTP(S) and SSH ports open.

<img width="780" height="373" alt="image" src="https://github.com/user-attachments/assets/db2ac2c1-9979-44de-8dcc-c53d9cdd4b7c" />

OpenSSH has a vuln (CVE-2018-15473) and metasploit has a tool for it.

<img width="1365" height="448" alt="image" src="https://github.com/user-attachments/assets/cda0ba16-ee21-4765-990a-844890801882" />

<img width="1668" height="1155" alt="image" src="https://github.com/user-attachments/assets/7271ebfb-73b9-40f3-99d8-b906b12984b7" />

## Deliverable 2
> Find a foothold into the target and enumerate the internal network. Include the following:
> - IP addresses
> - Open ports
> - Services
> - Vulnerabilities

First, I run the metasploit script.
```
msfconsole
use auxiliary/scanner/ssh/ssh_enumusers
set RHOSTS 10.0.17.200
set USER_FILE /usr/share/metasploit-framework/data/wordlists/ # unix_users.txt or other user list I found
run
```
Example using `unix_users.txt`  
<img width="741" height="436" alt="msfconsole" src="https://github.com/user-attachments/assets/0ef2172b-6bcc-450e-8e5a-bd48884addb7" />

Since this only provides users, I move to the website. There are many submission fields on both the homepage and the contact page - this might be exploitable. First, we'll trying logging in:  
<img width="252" height="219" alt="image" src="https://github.com/user-attachments/assets/835501a8-9a8f-4f82-9afc-7930f9d1f8f8" />

This fails, but we know it's a php file. This means we can try some sql injection, assuming there is a database there.

We'll try on user `jdoe` with the following input:
```
jdoe' OR '1'='1
```
<img width="400" height="278" alt="image" src="https://github.com/user-attachments/assets/702210f7-85fb-4f6a-8c2b-7e4c41917ae6" />

Hey look, we're in.

<img width="1603" height="780" alt="image" src="https://github.com/user-attachments/assets/0768e587-5dc1-4380-8093-88bbff047d61" />

Let's see if any other pages are vulnerable and if we can dump the database. We'll run the following on the contact page.
```
test', (SELECT GROUP_CONCAT(username,':',password) FROM customers), 'test', 'test', 'test')--
```

<img width="761" height="569" alt="image" src="https://github.com/user-attachments/assets/1aa1297f-68db-42c2-b5c8-cfb089e6c4b9" />

Since this is only user information, we will have to brute force the SSH password. Let's just go for a user called `user`.

[assume there is an image here about getting in - brute forcing will take a while]

Now that we know the password, let's enumerate the rest of the network. We start by opening an SSH tunnel for our nmap traffic and then scan with nmap: 

<img width="1515" height="646" alt="image" src="https://github.com/user-attachments/assets/e36fa29e-9832-456d-84c0-426138780775" />

(cheating to show output since I know where nginx is)

<img width="776" height="409" alt="image" src="https://github.com/user-attachments/assets/c5893ec2-882b-433d-b2f5-6ed79bbd9b41" />

<img width="772" height="373" alt="image" src="https://github.com/user-attachments/assets/208cbcf4-0831-48b9-a5fb-75df6a235696" />

Now we try the same password to get into nginx:

<img width="788" height="241" alt="image" src="https://github.com/user-attachments/assets/3ff62092-34f2-439e-9450-e9ce00679fd7" />

It's just some files for nginx, nothing interesting.

Let's try the mysql server via same login method - it works.  

## Deliverable 3
> Look for sensitive data that the organization wants to protect. Document how you found it and provide a screenshot of some of the data.

Ok, now there is a mysqld service running:  
<img width="786" height="232" alt="image" src="https://github.com/user-attachments/assets/3ea8c568-b580-4718-9bea-733898b446b2" />

Let's try to log in: 

<img width="791" height="111" alt="image" src="https://github.com/user-attachments/assets/11c3ab0b-1864-4731-b827-604f520ded11" />

Ok, time for hashcat 

[fast forward a bunch of time bc I know the password :) ]

Cool, we're in!  
<img width="746" height="243" alt="image" src="https://github.com/user-attachments/assets/5b10c246-fcbc-4bb6-84ca-6de863c12cb9" />

Time to dump the databases and tables:  

<img width="318" height="270" alt="image" src="https://github.com/user-attachments/assets/935cc4ed-87a9-478f-a93e-7cac95962e40" />

<img width="705" height="418" alt="image" src="https://github.com/user-attachments/assets/a92ae3a9-fb4f-486d-97fc-84373d9174e4" />

Some sample data:  
<img width="1528" height="424" alt="image" src="https://github.com/user-attachments/assets/6fe19b3e-aa43-4460-8e13-fab6ada4b797" />

Yippie!

## Deliverable 4
> Provide details on how the organization could improve their security.

Insert words here