--START--

____________________________________________________________________________________

# OSSEC Open Source HIDS

____________________________________________________________________________________
Url’s used:

http://www.ossec.net/

http://www.ossec.net/downloads/

https://github.com/ossec/ossec-hids

https://github.com/ossec/ossec-wui

____________________________________________________________________________________
Steps:## 

Assuming you have an existing Ubuntu 18.04 Server setup.

1) Update & Install some base applications

_$ sudo apt update_

_$ sudo apt upgrade_

_$ sudo apt install -y php php-cli php-common libapache2-mod-php apache2-_
_utils sendmail inotify-tools apache2 build-essential gcc make wget tar _

2) Enable rewrite, Apache & Start Apache $ sudo systemctl enable apache2

_$ sudo systemctl start apache2_

_$ sudo a2enmod rewrite_

3) Lets get the OSSEC Software and install it

_$ wget https://github.com/ossec/ossec-hids_

_$ tar -xvzf 3.1.0.tar.gz_

_$ cd ossec-hids-3.1.0/_

_$ sudo sh ./install.sh_

4) Service options & start

Usage: ./ossec-control {start|stop|reload|restart|status|enable|disable} $ sudo /
var/ossec/bin/ossec-control start

5) Installing the OSSEC web User Interface.

_$cd /tmp/_

_$ sudo git clone https://github.com/ossec/ossec-wui.git $ sudo mv /tmp/ossecwui /var/www/html_

_$ cd /var/www/html/ossec-wui_

_$ sudo ./setup.sh_

5.1 Permissions 

_$ sudo chown -R www-data:www-data /var/www/html/ossec-wui/ $ sudo_

_chmod -R 755 /var/www/html/ossec-wui/_

_$ cd /_

_$ sudo systemctl restart apache2_

5.2 Open browser and navigate to http://your-servers-ip/ossec-wui

6. Lets add our first agent (Windows)

From your-ossec-server

_$sudo /var/ossec/bin/manage_agents_

Download the agent for you Windows client Open your browser and navigate
to http://www.ossec.net/downloads.html 
____________________________________________________________________________________
## PDF Version 
https://hendgrow.com/ugs/HendGrow-OSSEC-Install-Steps.pdf
## HendGrow walk-through Video  
https://hendgrow.com/2019/08/03/ossec-open-source-hids/

--END--
