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
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/65be65dd-b011-46b9-90a2-48e73459c468)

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



Configure the Primary DHCP Server:
Edit the DHCP server configuration file, typically located at /etc/dhcp/dhcpd.conf, to configure the DHCP server settings, including subnet, IP range, DNS servers, etc. For example:




![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/2fdc499a-82e3-4226-8533-3d85d33360ce)

Also, add failover configuration to this file:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/6bc371f8-0277-4e68-9cc6-bf8f475e1fb6)

Configure the Secondary DHCP Server:
Follow the same steps as for the primary server to configure DHCP but ensure the failover peer block is configured to designate this server as secondary.