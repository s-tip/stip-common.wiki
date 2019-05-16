# Installation

Works with

* Python 2.7
* MySQL 5.7+
* MongoDB 3.x
* web server

The following installation process is for Ubuntu 16.04 LTS or higher.

## Create user "stip"

Seamless Threat Intelligence Platform runs as **stip** user by default.

* create user & add to "stip" group
 ```
 $ sudo adduser stip
 $ sudo adduser stip stip
 ```
* add sudo/adm group
 ```
 $ sudo gpasswd -a stip sudo
 $ sudo gpasswd -a stip adm
 ```

Log out current user and log in as **stip** user.

## Install S-TIP common modules

Install to "**/opt/s-tip**" directory by default.

* Clone git repository
```
$ sudo apt update
$ cd /home/stip
$ git clone https://github.com/s-tip/stip-common.git
 ```

* Execute setup_common.sh (with sudo)
```
$ cd stip-common
$ sudo ./setup_common.sh
```


## Install RS (Repository System)

* Execute setup_rs.sh (with sudo)
```
$ sudo ./setup_rs.sh
```

#### for Ubuntu 16: 

During installation, you are asked to set password for MySQL root. Set "root" as password at installation process.

(We recommend to change the password after all installation process)

#### for Ubuntu 18: 

During installation, you are **not** asked to set password for MySQL root. MySQL set random password. After installation, change the password to "root" with following command:


 ```
 $ sudo mysql_secure_installation
 [sudo] password for stip:

 Securing the MySQL server deployment.

 Connecting to MySQL using a blank password.

 VALIDATE PASSWORD PLUGIN can be used to test passwords
 and improve security. It checks the strength of password
 and allows the users to set only those passwords which are
 secure enough. Would you like to setup VALIDATE PASSWORD plugin?
 ```

**Don't** setup VALIDATE PASSWORD plugin.

```
 Press y|Y for Yes, any other key for No: n
 Please set the password for root here.

 New password:
 ```
 Then input "root".

(We recommend to change the password after all installation process)

Either is fine in other MySQL settings.

## Initialize databases

During the message after "---- init MySQL ----", you will be asked to "Enter password" twice. 
Input "root" as the password.

The script will create initial db info.

## Restart apache2

Seamless Threat Intelligence Platform uses 443, 10000, 10001 ports by default.

Restart apache2 service:

 ```
 $ sudo service apache2 restart
 ```

Then you will be able to access RS login page.

https://[yourIPaddress]:10001

Login with username **admin** and password **admin**.

We recommend to change the admin password. Change the password and login again.

Then you will see RS dashboard.

![RS_dashboard.png](https://github.com/s-tip/stip-common/raw/images/STIP_RS_dashboard.PNG)

## Install GV

* Execute setup_gv.sh (with sudo)

 ```
 $ sudo ./setup_gv.sh
 ```

Then restart apache2 service:

 ```
 $ sudo service apache2 restart
 ```

Then you will be able to access GV login page.

https://[yourIPaddress]:10000

You will log in as admin user automatically with SSO (Single Sign On).

![GV_dashboard.png](https://github.com/s-tip/stip-common/raw/images/STIP_GV_dashboard.PNG)

## Install SNS

* Execute setup_sns.sh (with sudo)

 ```
 $ sudo ./setup_sns.sh
 ```

Then restart apache2 service:

 ```
 $ sudo service apache2 restart
 ```

Then you will be able to access SNS login page.

https://[yourIPaddress]

You will login as admin automatically with SSO (Single Sign On).

![SNS_dashboard.png](https://github.com/s-tip/stip-common/raw/images/S-TIP_SNS_dashboard.PNG)

## Install TAXII Server (Option)

If you want to add TAXII Server function, install [opentaxii](https://github.com/eclecticiq/OpenTAXII) and link from RS.
See the [TAXII Server](https://github.com/s-tip/stip-common/wikis/TAXII-server).

Congratulations! Let's move to [Tutorial](https://github.com/s-tip/stip-common/wikis/Tutorial) page.