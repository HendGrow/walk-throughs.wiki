# The Base Install to run Wordpress

ssh to the linux server you have provisioned. We used Ubuntu 20.04 for this walk-through. 

We will install Apache, MariaDB, PhP7.4 and Wordpress.

_$ ssh root@95.217.222.229_

## Install Apache Web Server

_$ sudo apt-get update_

_$ sudo apt-get install apache2 apache2-utils_

_$ sudo systemctl enable apache2_

_$ sudo systemctl start apache2_

Test apache works by navigating to your servers Ip with a web browser. You should see the below 

![Image of Apache2 installed and working. ](https://hendgrow.com/gitp/wppos/apacheins.png)

## Install MariaDB Database Server

_$ sudo apt-get install mariadb-server mariadb-client_

Set the root password for the Database Server

_$ sudo mysql_secure_installation_

Enter current password for root (enter for none): **(Press Enter)**

Enter your new password and confirm

Remove anonymous users? [Y/n] **Y**

Disallow root login remotely? [Y/n] **Y**

Remove test database and access to it? [Y/n] **Y**

Reload privilege tables now? [Y/n] **Y**

![mysql_secure_installation image of output](https://hendgrow.com/gitp/wppos/mysql_secure_installation.png)

## Install php

_$ sudo apt-get install php7.4 php7.4-mysql php7.4-cli php7.4-cgi php7.4-gd libapache2-mod-php7.4_

To test create a file called info.php 

_$ sudo vi /var/www/html/info.php_

Add the following to the file:

![phpinfo text for info.php test](https://hendgrow.com/gitp/wppos/phpinfo.png)

Test php works by navigating to your servers Ip with a web browser. in our case it was http://95.217.222.229/info.php

You should see the below:

![info.php page image](https://hendgrow.com/gitp/wppos/phpinfoweb.png)

## Install WordPress

First we need to get the latest Wordpress files.

_$ sudo wget -c http://wordpress.org/latest.tar.gz_

Extract the files 

_$ sudo tar -xzvf latest.tar.gz_

Move the Wordpress files to /var/www/html

_$ sudo rsync -av wordpress/* /var/www/html/_

Set file / directory permissions 

_$ sudo chown -R www-data:www-data /var/www/html/_

_$ sudo chmod -R 755 /var/www/html/_


## Create the WordPress user and Database

login to the MariaBD server with the user root and the password you entered earlier. 

_$ mysql -u root -p_

>  _CREATE DATABASE wp_pos;_

>  _GRANT ALL PRIVILEGES ON wp_pos.* TO 'wpposuser'@'localhost' IDENTIFIED BY 'your_DB_password_here';_

>  _FLUSH PRIVILEGES;_

>  _EXIT;_

## Update the Wordpress config file with Database and user information needed.

Navigate to /var/www/html/ 

_$ cd /var/www/html/_

_$ sudo cp wp-config-sample.php wp-config.php_

_$ vi /var/www/html/wp-config.php_

Enter the relevant details as seen below: 

![wp-config settings for walk-through](https://hendgrow.com/gitp/wppos/wp-con.png)

We now need to rename the default Apache index file so the wordpress one is the active one. 

_$ mv index.html index.html.old_

Restart apache and Database to ensure the new configs are being use. 

_$ sudo systemctl restart apache2.service_

_$ sudo systemctl restart mysql.service_

## Initial Wordpress Install

Test Wordpress is ready for initial install navigating to your servers Ip with a web browser. you should see the following:

![Wordpress Initial Install web page](https://hendgrow.com/gitp/wppos/WP-install-web.png) 

If you see the page click on **"Continue"**. 
You should be presented with the page below. Complete the details and click **"Install WordPress"**

![Creds input for WP install](https://hendgrow.com/gitp/wppos/WP-creds.png)

Once the installation is complete login with the credentials you have just provided. 

![Wordpress Initial login picture](https://hendgrow.com/gitp/wppos/WP-login.png)

If your login is successful. You will be presented with the screen shown below. Your Wordpress site is now up and running! 

![WordPress initial login ](https://hendgrow.com/gitp/wppos/WP-cpan.png)

***
### PDF Version

https://www.hendgrow.com/ugs/INSTALLING-WORDPRESS-ON-UBUNTU-20.04.pdf

***
### HendGrow walk-through Video    

Youtube - https://youtu.be/vvOES877BAM

***
Disclaimer     https://hendgrow.com/disclaimer/
***


