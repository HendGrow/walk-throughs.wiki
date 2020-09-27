

***
You will need a base install of Ubuntu 20.04 (Guide here). Once complete ssh to your Ubuntu 20.04 server.

![ubuntu 20.04 uname output](https://hendgrow.com/gitp/RT5/ubuntu_20.04_uname.png)

ssh to the Ubuntu server you have provisioned. Ubuntu 20.04 was used for this walk-through. 

> _ssh username@your_servers_ip_



***

### Installing the some system base packages.

1. Ensure the system is up to date. 

> _sudo apt-get update_

1.1 Install the some system base packages 

> _sudo apt install build-essential apache2 libapache2-mod-fcgid libssl-dev libexpat1-dev libmysqlclient-dev libcrypt-ssleay-perl liblwp-protocol-https-perl mariadb-server mariadb-client_

1.3 Installing some Perl modules

> _sudo /usr/bin/perl -MCPAN -e shell_

1.3.1 When prompted with the below, input **yes** then **q** to quit. 

**Would you like to configure as much as possible automatically? [yes]**

1.3.2 Installing the required Perl modules 

> sudo cpan install Parallel::Perforce

> csudo pan install HTML::FormatText

> sudo cpan install HTML::TreeBuilder

> sudo cpan install HTML::FormatText::WithLinks

> sudo cpan install HTML::FormatText::WithLinks::AndTables

> sudo cpan install DBD::mysql

> sudo cpan install LWP::Protocol::https


***

### General RT5 Installation

2. Download and unpack the RT5 tar file to a temporary location.

> _wget https://download.bestpractical.com/pub/rt/release/rt-5.0.0.tar.gz_

2.1 Extract / unpack the file to /tmp and run the ./configure script provided. 

> _tar xzvf rt-5.0.0.tar.gz -C /tmp_

> _cd /tmp/rt-5.0.0/_

> _sudo ./configure_

2.2 Ensure the required Perl and system libraries are installed with the command below. 

> _sudo make testdeps_

2.2.1 If the script reports any missing dependencies run the fixdeps command.

> _sudo make fixdeps_

2.2.2 During our demo install we were promoted with the following three questions while running the fixdeps script. We opted to answer yes.

![Perl Option 1](https://hendgrow.com/gitp/RT5/Perl_RT5_Opt_1.png)

![Perl Option 2](https://hendgrow.com/gitp/RT5/Perl_RT5_Opt_2.png)

Once the fixdeps script is complete validate all dependencies are present by running the testdeps script to confirm. You should see the below. 

![All Perl Dependencies found (RT5)](https://hendgrow.com/gitp/RT5/Perl_Dep_all_found.png)

2.3 Run the make install with appropriate permissions to install RT5 

> _sudo make install_

3.  Initialize the Database for RT5

> _sudo make initialize-database_

3.1 If the initialization fails run **_make dropdb_** and then rerun  **_make initialize-database_**. Once completed successfully you should see the following. 

![RT5 DB init](https://hendgrow.com/gitp/RT5/Make_init_db.png)

3.1.1 Change the default password for the RT database user. (We recommend for production systems to also change the user.)

> _sudo mysql -u root -p_

> _ALTER USER 'rt_user'@'localhost' IDENTIFIED BY 'your_new_rt_pass';_

> _commit;_

> _quit;_

![RT5 DB User Password Change](https://hendgrow.com/gitp/RT5/rt5_db_user_pass_change.png)

***

**Although not covered in this guide, we recommend securing your MariaDB by running the below script. Our [wiki](https://github.com/HendGrow/walk-throughs/wiki/How-To-Install-&-Secure-MariaDB-On-Ubuntu-Desktop-20.04) page on the topic**

> _sudo mysql_secure_installation_

***

3.1.2 Update the **RT_Config.pm** config to reflect our password change we did for the RT database user **rt_user**. 

> _sudo vi /opt/rt5/etc/RT_Config.pm_

Edit the section as shown below: 

Original Config - RT5 database user 

![RT5 DB user org pass img](https://hendgrow.com/gitp/RT5/RT5_db_user_org_password.png)

Updated Config - RT5 database user 

![RT5 DB user pass updated](https://hendgrow.com/gitp/RT5/RT5_DB_Password_new.png)

3.2 Confirm we have a working RT instance running with the standalone rt-server. 

> _sudo /opt/rt5/sbin/rt-server --port 8080_

3.2.1 Open your web browser and navigate to your servers ip or FQDN and port 8080. For our demo server it is **http://135.181.98.216:8080/**. You should see the login page.

![RT 5 Initial login page tst img](https://hendgrow.com/gitp/RT5/RT5_init_login_page.png)

**NOTE: If this a demo system you can stop here. For production use we recommended configuring RT to use a production ready web server like Apache2.** 
***

## Configure RT5 to work with the Apache2 web server

4. Create a RT5 sites-available configuration file.

> _sudo vi  /etc/apache2/sites-available/rt5.conf_

4.1 Populate the file you just created with the information below. (link to conf file or image)

https://hendgrow.com/gitp/RT5/rt5.conf

![RT5_Apache2_conf_img](https://hendgrow.com/gitp/RT5/RT5_Apache2_conf.png)

4.2 Edit the apache2.conf file and add the information below. (link to conf file or image)

> _sudo vi /etc/apache2/apache2.conf_

https://hendgrow.com/gitp/RT5/RT5_apache2.conf_add.txt

4.2.1 Add the following 

![RT5_Apache2_1.png](https://hendgrow.com/gitp/RT5/RT5_Apache2_1.png)

4.3 Enable the RT5 site

> _sudo a2ensite rt5_

4.3.1 Disable the default site 

> _sudo a2dissite 000-default_

4.3.2 Check the config

> _sudo apachectl configtest_

4.3.3 Restart Apache 

> _sudo systemctl restart apache2_

4.4 Open your web browser and navigate to your servers ip or FQDN. For our demo server it is **http://135.181.98.216**. You should see the login page.

4.4.1 You should see the login page. 

![RT_login_page.png](https://hendgrow.com/gitp/RT5/RT_login_page.png)

**NOTE:** The default credentials for RT5 are:

User: root   |  Password: password

Your first step once logged in is to change the root password! **It is a SECURITY risk!**


***

This guide does not cover server / application hardening and security as it is a broad topic and not the aim of this guide.  You should always harden your servers. 

Some useful links:

Secure your MariaDB installation - https://mariadb.com/kb/en/mysql_secure_installation/

Apache2 Security Tips - https://httpd.apache.org/docs/2.4/misc/security_tips.html

Ubuntu Security and Server hardening - https://ubuntu.com/security

***

This guide stops here. 

There still is allot to do like configuring an RT email gateway, task scheduler, full text search and general system security etc. That's potentially for a future guide should there be demand. 

**youtube.com/HendGrow** Subscribe if you found this valuable!