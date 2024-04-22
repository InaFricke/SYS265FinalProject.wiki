# Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems 

### Create AD Security Group 

1. In the Active directory users and computers create a new group under the iea.local called linux-admin

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/c256de1b-2826-4b18-8cec-a3ef9836ce0e)

2. Configure Linux System for AD Integration: util-iea has been joined to the domain 

[UTIL-IEA Domain Join Instructions](https://github.com/InaFricke/SYS265FinalProject/wiki/UTIL#joining-the-domain)

3. On UTIL navigate to /etc/sudoers then run `sudo visudo`

enter the line below

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/58d5b124-7127-49a3-87e7-e81039e3b493)
