# Basic Setup: 

## Users: 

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

## Networking: 

### Nmtui:
![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/8f9296c5-3a95-41b4-8600-a2e3667c4c92)


## Joining the domain: 

### Install the required packages: 
`sudo yum install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python`

### Execute:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/3cd0c061-33e5-4d62-a9ea-1ce19efad79a)

## Testing Connection: 

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/cabed429-5e22-4cd1-bbca-c1a6f6306a41)
