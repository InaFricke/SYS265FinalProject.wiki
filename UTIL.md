# Basic Setup: 

## Local Users: 

### Usernames: 
* lmckay-util-admin
* echadbourne-util-admin
* apasek-util-admin
* ifricke-util-admin

### Password:
* DefaultPassword1234

_1 password is shared for all users_

### Creating users and adding them to the wheel group (admin privileges):

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/1e71f067-ba39-4160-80ad-1b8cf6b17b01)

### Admin user elevating to root: 

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/581046c0-c2ab-4841-8a6e-380f4c3bbbda)

_A user was created and given admin privileges for each team member._
***
## Networking: 

### Nmtui:
![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/aa9b584f-4690-48a9-ab25-cda4bcfa7b47)

_note: Automatic is selected for IPv4, but static settings are in place as a failsafe._

### DHCP Generated IP:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/9eeef161-63a2-4968-a412-18dc5cee61dd)
***
## Joining the domain: 

### Install the required packages: 
`sudo yum install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python`

### Execute:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/3cd0c061-33e5-4d62-a9ea-1ce19efad79a)
***
## Testing Connection: 

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/cabed429-5e22-4cd1-bbca-c1a6f6306a41)
***
## Creation of **deployer** User:

Similar to DHCP1, DHCP2, and Docker, a user named **deployer** was created to test SSH login and elevation to root without a password using RSA keys from MGMT2.

```
useradd deployer
passwd deployer
```

A file named **passwordless_elevate** was also created in the **/etc/sudoers.d** directory to enable elevation to root without a password.

![util sudoers](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/090026c8-bcb0-4c6d-a3fa-a312e368e759)

# MongoDB 

A Mongo database was deployed to Util from mgmt2. The playbook installs MongoDB packages, starts the MongoDB service, creates a database, and creates a database user with elevated privileges. Here is the playbook used: 

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/eb41f44a-8601-4983-afab-f389e61927b0)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/6c9522fe-8629-4c3a-b9b0-a18c00b53912)


