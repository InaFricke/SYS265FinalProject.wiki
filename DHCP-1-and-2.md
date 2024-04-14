# Configuring DHCP

### dhcp1-iea prep

1. Check cable is to LAN

2. Change hostname

```
hostnamectl set-hostname 

hostnamectl
```
3. Restart

4. nmtui

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/77d04502-9518-4d03-ad96-75337dd840b5)

```
Manual

Addresses: 172.16.1.10/24

Gateway: 172.16.1.2

DNS: 172.16.1.12
     172.16.1.13

Search Domain: iea.local

```
5. 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/ec7237ea-c1ce-448f-8055-aa083c1bdaa2)


```
useradd __

passwd __

usermod -aG wheel ___

groups ___

```

```
ebourne-adm

lmckay-adm

apasek-adm

ifricke-adm

```
### dhcp2-iea prep

1. Nmtui

2. 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/9c6d0eb3-f06e-4839-9c6a-214b706f058b)

```
Manual

Addresses: 172.16.1.11/24

Gateway: 172.16.1.2

DNS: 172.16.1.12
     172.16.1.13

Search Domain: iea.local

```
3. 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/f4acd8ea-15c3-4a7d-abc1-fc4a8f50e303)

4. Restart

5. 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/4a2283d3-c154-44ab-af85-c3a67d07ce6b)

```
useradd __

passwd __

usermod -aG wheel ___

groups ___

```

```
ebourne-adm

lmckay-adm

apasek-adm

ifricke-adm

```

### DHCP

1.  `sudo yum install dhcp`

### How to do Redundant DHCP: 

Ensure that the DHCP package is installed on both CentOS servers:


1. `sudo yum install dhcp`

2. ` vi /etc/dhcp/dhcpd.conf `

<img width="225" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/6bdb41a7-f2d7-4118-85eb-9d1ec78ea97e">

3. ` wq`

4. enable to boot `systemctl enable dhcpd`

5. 

```

firewall-cmd --add-service=dhcp --permanent

firewall-cmd --reload

firewall-cmd --list-all

```

### dhcp2

1. `sudo yum install dhcp`

2. ` vi /etc/dhcp/dhcpd.conf `

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/53cb4d4f-0cf0-4393-87de-db849b4eeea7)

3. ` wq`

4. enable to boot `systemctl enable dhcpd`

5. 

```

firewall-cmd --add-service=dhcp --permanent

firewall-cmd --reload

firewall-cmd --list-all

```

***

### Creation of **deployer** User

A user named **deployer** was created on both workstations to test SSH login and elevation to root without a password using RSA keys from MGMT2.

```
useradd deployer
passwd deployer
```

Files named **passwordless_elevate** were then created in the **/etc/sudoers.d** directory on both workstations that would enable elevation to root without a password.

![dhcp sudoers](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/7ee11871-d2f1-4e5d-9157-ddaf60b8dd28)

After the RSA keys were copied over to both workstations, password-less elevation to root was verified through SSH on MGMT2.

![rsa keygen 7](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/c05df6a7-7207-4027-9396-316b24478aff)