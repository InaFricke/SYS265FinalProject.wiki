# Network Configuration

1. Edit the configuration file to include the appropriate IP address, firewall, domain, and DNS information.
* * ```vi /etc/netplan/00-installer-config.yaml```

![docker 1](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/d82bf9b8-2569-4f13-8a51-d45b0747d6e6)

2. Run the command ```sudo netplan try``` to test the IP address before changes are applied.
3. Run the command ```sudo netplan apply``` to apply the network configuration changes.
***
# 