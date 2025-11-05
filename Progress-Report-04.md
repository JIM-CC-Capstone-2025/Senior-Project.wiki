# Navigation
- [Progress Completed](#progress-completed)
  - [SOC Setup](#soc-setup)
- [Database Server (db-jim) Configuration](#database-server-db-jim-configuration)
  - [System Setup](#system-setup)
  - [MySQL Installation and Initial Configuration](#mysql-installation-and-initial-configuration)
  - [Network Configuration for Remote Access](#network-configuration-for-remote-access)
  - [Database Schema Deployment](#database-schema-deployment)
  - [Verification and Testing](#verification-and-testing)
- [Web Server (web-jim) Configuration](#web-server-web-jim-configuration)
  - [System Setup](#system-setup-1)
  - [NGINX and PHP Installation](#nginx-and-php-installation)
  - [NGINX Configuration for PHP Processing](#nginx-configuration-for-php-processing)
  - [Website Deployment](#website-deployment)
  - [MySQL Client Installation](#mysql-client-installation)
  - [Database Connectivity Testing](#database-connectivity-testing)
  - [PHP Database Configuration](#php-database-configuration)
  - [Jump Box Setup](#jump-box-setup)
- [Attack Methods](#attack-methods)



## Progress Completed

This report completed our infrastructure pivot from AWS to Proxmox. This was a significant setback, but now we are able to begin gathering data for our later reports. Realistically, the amount of data we will be able to generate is significantly reduced but this might not be completely terrible.

### SOC Setup

Our ELK stack has rules and alerts configured so that we can more easily determine what events are happening. We are not expecting to use this setup for any sort of IR activity, but it is important to be able to gauge that there is activity. We also have created a new database box, so the new box has taken over using the agent. We have also configured SQL Logs, so now we can see the logs of all the queries run going forward.

We have created sample alerts to ensure that it works:  
<img width="1009" height="487" alt="image" src="https://github.com/user-attachments/assets/37f06bce-66a8-46a4-92d7-37fd1d65980b" />

## Database Server (db-jim) Configuration

### System Setup

We deployed our database server on Rocky Linux 9 using the cyber.local Proxmox environment. The server is configured with 4GB RAM and 32GB storage, positioned on the LAN subnet at IP address 192.168.1.10.

### MySQL Installation and Initial Configuration

The first step involved installing MySQL 8.0 on the Rocky Linux system. We used the official MySQL repository to ensure we had the latest stable version:

```bash
sudo dnf install -y https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm
sudo dnf install -y mysql-server
sudo systemctl start mysqld
sudo systemctl enable mysqld
```

During the initial secure installation process, we encountered MySQL's default strict password policy requirements. Since this is a honeypot environment where weak credentials are intentional, we modified the password validation settings:

```sql
SET GLOBAL validate_password.policy=LOW;
SET GLOBAL validate_password.length=4;
SET GLOBAL validate_password.mixed_case_count=0;
SET GLOBAL validate_password.number_count=0;
SET GLOBAL validate_password.special_char_count=0;
```

This configuration allows for the weak passwords that are essential to our honeypot's realism and attack surface.

### Network Configuration for Remote Access

To allow our web server (web-jim) in the DMZ to connect to the database, we configured MySQL to listen on all network interfaces rather than just localhost. This involved editing `/etc/my.cnf.d/mysql-server.cnf` and adding:

```ini
[mysqld]
bind-address = 0.0.0.0
```

We also configured the Rocky Linux firewall to allow MySQL traffic:

```bash
sudo firewall-cmd --permanent --add-service=mysql
sudo firewall-cmd --reload
```

Verification with `sudo ss -tlnp | grep 3306` confirmed MySQL was listening on 0.0.0.0:3306, making it accessible from other network segments.

### Database Schema Deployment

Rather than manually typing hundreds of SQL commands, we created an automated setup script (`jim_telecom_setup.sql`) that handles the complete database deployment. The script performs the following operations:

#### 1. Database Creation
Drops any existing `jim_telecom` database and creates a fresh instance

#### 2. Table Creation
Constructs 9 tables with appropriate foreign key relationships:

- **customers** - Customer account information including intentionally stored SSNs
- **service_plans** - Internet and cloud service subscriptions
- **payment_methods** - Credit card information stored in plaintext
- **invoices** - Billing history and payment records
- **support_tickets** - Customer service interactions
- **call_records** - Telecommunications usage logs
- **data_usage** - Monthly bandwidth consumption
- **employees** - Internal staff accounts for lateral movement scenarios
- **contact_submissions** - Form submissions from website

#### 3. Sample Data Population

Inserts realistic telecommunications data:

- 10 customer accounts with Vermont addresses and weak passwords
- 13 service plan subscriptions across customers
- 10 payment methods with realistic (fake) credit card numbers
- Multiple invoices showing payment history
- Support tickets in various states (open, closed, in_progress)
- Call records showing local, long-distance, and international usage
- Data usage records with some showing overage charges
- 4 employee accounts representing different departments

#### 4. User Creation

Creates two database users:

- `web_user@192.168.2.%` - Limited permissions (SELECT, INSERT, UPDATE) for web application use
- `admin@%` - Full privileges with intentionally weak password 'admin123'

The script execution was straightforward:

```bash
mysql -u root -p < jim_telecom_setup.sql
```

### Verification and Testing

After deployment, we verified the database setup through multiple tests:

```bash
# Confirmed database existence
mysql -u root -p -e "SHOW DATABASES LIKE 'jim_telecom';"

# Verified all 9 tables were created
mysql -u root -p jim_telecom -e "SHOW TABLES;"

# Checked sample data insertion
mysql -u root -p jim_telecom -e "SELECT username, email FROM customers LIMIT 5;"

# Verified record counts across all tables
mysql -u root -p jim_telecom -e "SELECT 'customers' as table_name, COUNT(*) FROM customers;"
```

All verification tests passed successfully, confirming the database is fully populated and operational.

---

## Web Server (web-jim) Configuration

### System Setup

The web server runs on Rocky Linux 9 in the DMZ subnet (192.168.2.0/24) at IP address 192.168.2.100. It has 8GB RAM and 32GB storage allocated.

### NGINX and PHP Installation

We installed NGINX as our web server along with PHP and necessary extensions for database connectivity:

```bash
sudo dnf install -y nginx php php-fpm php-mysqlnd php-json php-mbstring
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl start php-fpm
sudo systemctl enable php-fpm
```

The `php-mysqlnd` extension is crucial as it provides the MySQL Native Driver for PHP, enabling database connectivity.

### NGINX Configuration for PHP Processing

Initially, we encountered a "405 Not Allowed" error when submitting forms. This was because NGINX wasn't properly configured to handle PHP requests. We created `/etc/nginx/conf.d/jim-telecom.conf` with the following configuration:

```nginx
server {
    listen 80 default_server;
    server_name 192.168.2.100;
    root /var/www/html;
    index index.php index.html;

    client_max_body_size 10M;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_pass unix:/run/php-fpm/www.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

This configuration:
- Listens on port 80 as the default server
- Sets the document root to `/var/www/html`
- Configures PHP processing via FastCGI Process Manager (PHP-FPM)
- Allows file uploads up to 10MB for profile picture functionality
- Properly passes request methods (GET, POST, etc.) to PHP scripts

After creating this configuration, we tested and restarted NGINX:

```bash
sudo nginx -t
sudo systemctl restart nginx
```

### Website Deployment

We deployed the JIM Telecommunications website files to `/var/www/html/`, which includes:

#### Frontend Files (HTML/CSS)
- `index.php` - Homepage with login form
- `services.html` - Service offerings and pricing
- `about.html` - Company information
- `contact.html` - Contact form
- `images/` - Directory containing SVG graphics and website assets

#### Backend PHP Files
- `config.php` - Database connection configuration
- `login.php` - Authentication handler with SQL injection vulnerability
- `dashboard.php` - Customer account overview
- `billing.php` - Invoice and payment history
- `support.php` - Support ticket system with XSS vulnerability
- `account-settings.php` - Profile management with file upload vulnerability
- `contact-submit.php` - Contact form handler
- `logout.php` - Session destruction

We also created the uploads directory with intentionally permissive permissions for our file upload honeypot:

```bash
sudo mkdir -p /var/www/html/uploads
sudo chmod 777 /var/www/html/uploads
```

### MySQL Client Installation

To enable database connectivity, we installed the MySQL client tools:

```bash
sudo dnf install -y mysql
```

### Database Connectivity Testing

We verified that web-jim could connect to db-jim using the MySQL command-line client:

```bash
mysql -h 192.168.1.10 -u web_user -pwebpass321 jim_telecom -e "SELECT 1;"
```

This test succeeded, confirming network connectivity and database authentication were working correctly at the system level.

### PHP Database Configuration

We created `config.php` with the database connection parameters:

```php
<?php
define('DB_HOST', '192.168.1.10');
define('DB_USER', 'web_user');
define('DB_PASS', 'webpass321');
define('DB_NAME', 'jim_telecom');

function getDBConnection() {
    $conn = new mysqli(DB_HOST, DB_USER, DB_PASS, DB_NAME);
    if ($conn->connect_error) {
        die("Connection failed: " . $conn->connect_error);
    }
    return $conn;
}

session_start();
?>
```

<div align="center">
<img src="https://github.com/user-attachments/assets/0f71c11c-77a7-4daf-ac68-3636296b9ebb">
<br>
<b>PHP submissions through the webpage</b> 
</div><br>

### Jump Box Setup

Jump box has a vulnerable OpenSSH version installed and running, allowing for an attack vector for the box.

# Attack Methods

We have planned attack vectors for each box and CVEs can be found for each vulnerability we have built in.

<img width="967" height="753" alt="Untitled-2025-11-05-1734(1)" src="https://github.com/user-attachments/assets/72080257-1d6d-4581-bc6e-0e7956f0f6c9" />
