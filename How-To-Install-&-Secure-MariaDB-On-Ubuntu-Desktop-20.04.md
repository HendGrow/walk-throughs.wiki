
Follow this guide to install and start securing MariaDB on Ubuntu desktop 20.04.  

1. Update Ubuntu 20.04 and install MariaDB Server. 

> _sudo apt-get update_

> _sudo apt-get install mariadb-server_

2. Secure the MariaDB installation by running the included security script.

> _sudo mysql_secure_installation_

Press Enter

![Sec_mysql_enter](https://hendgrow.com//gitp/MariaDB/secmysql1.png)

You will be prompted to set a root password. Input Y and input the new password for root and validate it. 
 
![Set root password](https://hendgrow.com/gitp/MariaDB/MariaDB_Password.png)

The Next prompt will ask if you want to remove anonymous users. Input Y 

![anaon_remove_users](https://hendgrow.com/gitp/MariaDB/Anaon_maridadb.png)

Prompt will request input to disallow remote root login. Input Y

![](https://hendgrow.com/gitp/MariaDB/root_remote_login.png)

Prompt will request input to remove the test database and access. Input Y

![test db remove](https://hendgrow.com/gitp/MariaDB/DB_Test.png)

Last prompt will request input to reload the privilege tables. Input Y

![Last Prompt](https://hendgrow.com/gitp/MariaDB/Lastprompt.png)

Login to the MariaDB server and confirm its running.

> _sudo mariadb_

Enter the password you decided on for root during the first prompt. 

![Login MariaDB](https://hendgrow.com/gitp/MariaDB/TestMariadb.png)

Create user to access DB other than root. 

> _GRANT ALL PRIVILEGES ON `*.*` TO 'sqladmin'@'localhost' IDENTIFIED BY 'password_here';_

> _quit;_

![quit;](https://hendgrow.com/gitp/MariaDB/Quit.png)

***

End

***
You should always harden your servers.

Some useful links:

Secure your MariaDB installation -  https://mariadb.com/kb/en/securing-mariadb/

Ubuntu Security and Server hardening - https://ubuntu.com/security

