# Network Configuration

1. Edit the configuration file to include the appropriate IP address, firewall, domain, and DNS information.
* * ```sudo vi /etc/netplan/00-installer-config.yaml```

![docker 1](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/d82bf9b8-2569-4f13-8a51-d45b0747d6e6)

2. Run the command ```sudo netplan try``` to test the IP address before changes are applied.
3. Run the command ```sudo netplan apply``` to apply the network configuration changes.
***
# Editing the Hostname

1. Open the hostname file.
* * ```sudo vi /etc/hostname```
2. Type the appropriate hostname in place of the current hostname and save changes.

![docker 2](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/f8ff1216-523c-4ec0-aa62-82a2c1f0dcb4)

3. Open the hosts file.
* * ```sudo vi /etc/hosts```
4. Replace any instances of the old hostname with the new hostname.

![docker 3](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/f47ac6cc-c2aa-457f-9108-4edb5ca0663a)

5. Reboot the system to apply all changes to the hostname.

![docker 4](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/84efff17-822e-41f2-b3e2-a39270dd1174)
***
# DNS Records

In Server Manager on MGMT1, A and PTR records needed to be defined in the DNS Manager. This was necessary for copying the public RSA key over from MGMT2 and being able to SSH into Docker from another workstation.

![docker 7](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/7748c23e-a8b9-49b7-be6a-65ada02be4cb)
![docker 8](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/dc2191b5-ff72-44e1-b2c9-9bde26873d01)
***
# Creation of **deployer** User

Similar to DHCP1, DHCP2, and Util, a user named **deployer** was created to test SSH login and elevation to root without a password using RSA keys from MGMT2.

```
useradd deployer
passwd deployer
```

A file named **passwordless_elevate** was also created in the **/etc/sudoers.d** directory to enable elevation to root without a password.

![docker 5](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/17dd76a6-e058-4325-aa69-fc3dcf1b7eab)

After the RSA keys were copied over, password-less elevation to root was verified through SSH on MGMT2.

![docker 6](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/2cb4ca8a-75ff-4498-86b9-3286143f6243)