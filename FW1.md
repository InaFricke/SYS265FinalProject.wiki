# Assigning Interfaces

The first process for configuring the firewall is to assign the interfaces. When the firewall has been booted, the network interfaces and a menu directory will be displayed with numbers that correspond to specific settings to be configured for the firewall.

* In the "Enter an option" field below the menu directory, type in the number ```1``` to access the settings to assign interfaces.
* The user will be asked whether or not they would like to set up VLANs. For the purposes of this project, type ```n``` for **No**.
* When prompted to assign the WAN interface, type ```em0```.
* When prompted to assign the LAN interface, type ```em1```.
* Type ```y``` for **Yes** when asked to proceed.

After the interfaces are assigned, the menu directory will be visible again and the assigned interfaces will be shown above.

![fw assign](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/3916c867-b56f-4d3c-bb17-3621e736a039)


1. Type _1_ in the "Enter an option" field.
2. Type _n_ to not set up VLANs.
3. Type _em0_ to assign it as the WAN interface.
4. Type _em1_ to assign it as the LAN interface.
5. Type _y_ when prompted to proceed.

# Configuring IP Addresses

For WAN:
* Type _2_ in the "Enter an option" field.
* Type _1_ to configure the WAN interface.
* Type _n_ to not configure the WAN interface via DHCP.
* Enter _10.0.17.100_ for the IPv4 address.
* Enter _16_ for the subnet mask.
* Enter _10.0.17.2_ for the upstream gateway address.
* Type _n_ to not configure DHCP6.
* Press ENTER to skip configuration of the WAN IPv6 address.
* Type _n_ to not revert to HTTP.

For LAN:
* Type _2_ in the "Enter an option" field.
* Type _2_ to configure the LAN interface.
* Enter _172.16.1.2_ for the IPv4 address.
* Enter _24_ for the subnet mask.
* Press ENTER to not configure an upstream gateway address.
* Press ENTER to not configure an IPv6 address.
* Type _n_ to not configure the DHCP server.
* Type _n_ to not revert to HTTP.

The finished interface configurations should look like the following:

![fw configurations](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/565f59b9-2921-413a-9796-c4d5d8d8098e)