
***
You will need a base install of Ubuntu 20.04 (Guide here). Once complete ssh to your Ubuntu 20.04 server.

![ubuntu 20.04 uname output](https://hendgrow.com/gitp/RT5/ubuntu_20.04_uname.png)

ssh to the Ubuntu server you have provisioned. Ubuntu 20.04 was used for this walk-through. 

> _ssh username@your_servers_ip_



***

### Install the required base packages repaired. 

1. Ensure the system is up to date. 

> _sudo apt-get update_

1.1 Install the required packages 

> _sudo apt install build-essential apache2 libapache2-mod-fcgid libssl-dev libexpat1-dev libmysqlclient-dev libcrypt-ssleay-perl liblwp-protocol-https-perl mariadb-server mariadb-client_

1.3 Need to install some required Perl modules

> _/usr/bin/perl -MCPAN -e shell_

1.3.1 When prompted with the below, input **yes** then **q** to quit. 

**Would you like to configure as much as possible automatically? [yes]**

1.3.2 Installing the required Perl modules 

> cpan install Parallel::Perforce

> cpan install HTML::FormatText

> cpan install HTML::TreeBuilder

> cpan install HTML::FormatText::WithLinks

> cpan install HTML::FormatText::WithLinks::AndTables

> cpan install DBD::mysql

> cpan install LWP::Protocol::https


### General RT5 Installation

2. Download and unpack the RT5 tar file to a temporary location.

> _wget https://download.bestpractical.com/pub/rt/release/rt-5.0.0.tar.gz_

2.1 Extract / unpack the file to /tmp and run the ./configure script provided. 

> _tar xzvf rt-5.0.0.tar.gz -C /tmp_

> _cd /tmp/rt-5.0.0/_

> _./configure_

2.2 Ensure the required Perl and system libraries are installed with the command below. 

> _make testdeps_

2.2.1 If the script reports any missing dependencies run the fixdeps command.

> _make fixdeps_

2.2.2 During our demo install we were promoted with the following three questions while running the fixdeps script. We opted to answer yes.

![Perl Option 1](https://hendgrow.com/gitp/RT5/Perl_RT5_Opt_1.png)

![Perl Option 2](https://hendgrow.com/gitp/RT5/Perl_RT5_Opt_2.png)

Once the fixdeps script is complete validate all dependencies are present by running the testdeps script to confirm. You should see the below. 

![All Perl Dependencies found (RT5)](https://hendgrow.com/gitp/RT5/Perl_Dep_all_found.png)

2.3 Run the make install with appropriate permissions to install RT5 

> _make install_

3. We now need to Initialize the Database for RT5

> _make initialize-database_

3.1 If the initialization fails run **_make dropdb_** and then rerun  **_make initialize-database_**. Once completed successfully you should see the following. 

![RT5 DB init](https://hendgrow.com/gitp/RT5/Make_init_db.png)


