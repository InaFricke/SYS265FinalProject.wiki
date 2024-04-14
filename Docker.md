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
# 