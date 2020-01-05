--START--

____________________________________________________________________________________

# NextCloud Setup - Raspberry Pi !

____________________________________________________________________________________
Url’s used:

Rasbian

https://www.raspberrypi.org/downloads/raspbian/


_____________________________________________________________________________________
Components:
- Raspberry Pi 3
- 32 GB SD Card
- USB Keyboard
- Monitor with HDMI
- 2TB External HDD (usb) 
_____________________________________________________________________________________
Steps:

# Setup your raspberry Pi

1) Download the arm image from https://www.raspberrypi.org/downloads/raspbian/
2) Extract the image from the file you have downloaded.
3) Flash your SD Card with the image you extracted using Etcher.
(Or your preferred tool)
4) Remove the SD Card from your computer and insert it into the Raspberry Pi.
5) Connect all the components to the Raspberry Pi and power it on
6) Complete the usual installation / configuration steps. (https://www.raspberrypi.org/documentation/installation/installing-images/README.md)
7) Set a static IP. We will use 192.168.1.253 for our lab demosud.
8) ssh to your raspberry pi and follow the below sections. 

***

# Preparing the External HDD (usb)

1) Before you plug in the usb disk, Tail the messages file with the command below: 

### _~$ tail -f /var/log/messages | grep disk_

Our output:

![](https://hendgrow.com/gitp/ncpi/HGL_DSK_TAIL.png)

We now know that the disk is on ## /dev/sda

2) Let us now create a partition.

### _~$ sudo fdisk /dev/sda_

Our inputs used in order (m | d | F | n | y | w)

Visual below: 

![](https://hendgrow.com/gitp/ncpi/HendGrow_Lab_fdisk.png)

2) Create the filesystem.

### _~$ sudo mkfs -t ext4 /dev/sda1_

3) Create a directory to test the mount. 

### _~$ sudo mkdir /mnt/NCSTORE_
 
4) Verify the disk is able to mount

### _~$ sudo mount /dev/sda1 /mnt/NCSTORE_

5) list the currently mounted disks. 

### _~$ df -lh_

You should see the volume mounted:

***

![Hendgrow Lab df](https://hendgrow.com/gitp/ncpi/NC_PI_DF.png)

***

6) If all working as expected, edit the /etc/fstab to make the mount permanent. As per our example we added the following line:

***

![HendGrow Lab fstab pic](https://hendgrow.com/gitp/ncpi/NC_PI_FSTAB.png)

***

# Update the installation.

### _~$ sudo apt-get update_
### _~$ sudo apt-get upgrade_

***

# MariaDB Install & DB / User creation.  

1) Install MariaDB and secure it. 
 
### _~$ sudo apt install mariadb-server_

### ~$ sudo mysql_secure_installation

Our inputs used in order (y | y | y | y | y) 

### Don't forget the password you set during this step!

![](https://hendgrow.com/gitp/ncpi/MariaDB__secure_installation.png)

# Create the NextCloud Database & DB user

1) Login to the SQL server and provide the password you set in the previous step.

### _~$ sudo mysql -u root -p_

2) Create the Database to be used by NexCloud

### _CREATE DATABASE ncdb;_

3) Create the user we will use to access the DB we just created 

### _CREATE USER 'ncdbuser'@'localhost' IDENTIFIED BY 'yourpasswordhere';_

4) Grant the user permissions to use the DB we created

### _GRANT ALL PRIVILEGES ON ncdb.* TO 'ncdbuser'@'localhost';_

5) Finalize the setting with 

### _FLUSH PRIVILEGES;_


***
### Install NextCloud 

1) Install Apache, PHP & PHP SQL Connector. 

### _~$ sudo apt-get install apache2 php-mysql php7.3 php7.3-gd php7.3-curl php7.3-zip php7.3-xml php7.3-mbstring_

2) Now restart Apache

### _~$ sudo service apache2 restart_

3) Fetch NextCloud and extract it. 

At the time of this walk through version nextcloud-17.0.2. is the most current. 

To view what is available see: https://download.nextcloud.com/server/releases/

### _~$ cd /var/www/html_

### _~$ curl https://download.nextcloud.com/server/releases/nextcloud-17.0.2.tar.bz2 | sudo tar -jxv_

4) We need to set the correct permissions 

### _~$ sudo chown -R www-data:www-data /var/www/html/nextcloud/_

### _~$ sudo chown -R www-data:www-data /mnt/NCSTORE_

### _~$ sudo chmod 750 /mnt/NCSTORE_

5) Open your browser and navigate to your Raspberry pi ip/nextcloud

http://192.168.1.253/nextcloud

6) Enter the details requested. 

![](https://hendgrow.com/gitp/ncpi/NC_Final_Inputs.png)

## HendGrow walk-through Video

https://hendgrow.com/2020/01/04/nextcloud-setup-raspberry-pi/

--END--