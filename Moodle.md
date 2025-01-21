Moodle LMS Deployment & Migration Guide : 

[Moodle]( Ramadpaylms.febnotech.com)

Overview

This guide provides a step-by-step process for deploying Moodle LMS on an Azure VM and migrating it to DigitalOcean. The deployment includes an Azure VM with 4GB RAM, 2 CPUs, and 128GB storage and later migrating the database and files using FileZilla.

1. Deploying Moodle on Azure VM

Step 1: Create an Azure Virtual Machine

Log in to Azure Portal.

Go to Virtual Machines > Create VM.

Configure the VM with:

OS: Ubuntu 22.04 LTS (Recommended)

Size: 4GB RAM, 2 vCPUs, 128GB Disk

Authentication: SSH Key or Password

Networking: Allow HTTP (80) & HTTPS (443)

Click Review + Create, then Create.

Step 2: Connect to the VM via SSH

Open a terminal and connect to the VM:

ssh azure-user@your-vm-ip

Update the system:

sudo apt update && sudo apt upgrade -y

Step 3: Install Required Packages

Install Apache, PHP, MySQL, and dependencies:

sudo apt install apache2 mysql-server php php-mysql php-xml php-mbstring php-curl php-zip unzip -y

Enable Apache and MySQL to start on boot:

sudo systemctl enable apache2
sudo systemctl enable mysql

Step 4: Download and Set Up Moodle

Navigate to the web directory:

cd /var/www/html

Download Moodle:

sudo wget https://download.moodle.org/download.php/direct/stable402/moodle-latest-402.tgz

Extract and set permissions:

sudo tar -xvzf moodle-latest-402.tgz
sudo chown -R www-data:www-data moodle
sudo chmod -R 755 moodle

Create a Moodle data directory:

sudo mkdir /var/www/moodledata
sudo chown -R www-data:www-data /var/www/moodledata
sudo chmod -R 777 /var/www/moodledata

Step 5: Configure MySQL Database

Secure MySQL installation:

sudo mysql_secure_installation

Log in to MySQL and create a database:

sudo mysql -u root -p

CREATE DATABASE moodledb;
CREATE USER 'moodleuser'@'localhost' IDENTIFIED BY 'yourpassword';
GRANT ALL PRIVILEGES ON moodledb.* TO 'moodleuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

Step 6: Configure Moodle

Copy the sample config file:

cd /var/www/html/moodle
sudo cp config-dist.php config.php

Edit config.php and update the database details:

$CFG->dbtype    = 'mysqli';
$CFG->dblibrary = 'native';
$CFG->dbhost    = 'localhost';
$CFG->dbname    = 'moodledb';
$CFG->dbuser    = 'moodleuser';
$CFG->dbpass    = 'yourpassword';

Restart Apache:

sudo systemctl restart apache2

Step 7: Complete Moodle Web Installation

Open a browser and visit: http://your-vm-ip/moodle

Follow the on-screen instructions to complete the setup.

2. Migrating Moodle from Azure VM to DigitalOcean

Step 1: Set Up a New DigitalOcean VM

Create a Droplet with:

OS: Ubuntu 22.04 LTS

Size: Similar to Azure (4GB RAM, 2 CPUs, 128GB Disk)

SSH into the new DigitalOcean VM:

ssh root@your-do-vm-ip

Install Apache, MySQL, PHP, and dependencies (same as Step 3 above).

Step 2: Transfer Moodle Files Using FileZilla

Install FileZilla on your local machine.

Connect to Azure VM via SFTP in FileZilla:

Host: sftp://your-azure-vm-ip

Username: azure-user

Password/SSH Key

Download /var/www/html/moodle and /var/www/moodledata.

Connect to DigitalOcean VM and upload these folders.

Set correct permissions:

sudo chown -R www-data:www-data /var/www/html/moodle
sudo chmod -R 755 /var/www/html/moodle
sudo chown -R www-data:www-data /var/www/moodledata
sudo chmod -R 777 /var/www/moodledata

Step 3: Migrate the Database

Export the Moodle database from Azure:

sudo mysqldump -u root -p moodledb > moodlebackup.sql

Transfer moodlebackup.sql to DigitalOcean VM using FileZilla.

Restore the database on DigitalOcean:

sudo mysql -u root -p

CREATE DATABASE moodledb;
CREATE USER 'moodleuser'@'localhost' IDENTIFIED BY 'yourpassword';
GRANT ALL PRIVILEGES ON moodledb.* TO 'moodleuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

sudo mysql -u root -p moodledb < moodlebackup.sql

Step 4: Update Moodle Configuration

Edit config.php in DigitalOcean VM:

sudo nano /var/www/html/moodle/config.php

Update the database host and new VM IP.

Restart Apache:

sudo systemctl restart apache2

Step 5: Test the Migration

Open http://your-do-vm-ip/moodle in a browser.

Verify that Moodle is working correctly.

Update the domain’s DNS to point to DigitalOcean VM.

Conclusion

You have successfully deployed Moodle LMS on Azure and migrated it to DigitalOcean, including transferring files via FileZilla and migrating the MySQL database. Ensure backups and updates for smooth operation!


