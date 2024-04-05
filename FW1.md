**Assigning Interfaces**

1. Type _1_ in the "Enter an option" field.
2. Type _n_ to not set up VLANs.
3. Type _em0_ to assign it as the WAN interface.
4. Type _em1_ to assign it as the LAN interface.
5. Type _y_ when prompted to proceed.

**Configuring IP Addresses**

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

```test code```

The finished interface configurations should look like the following:

![fw configurations](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/565f59b9-2921-413a-9796-c4d5d8d8098e)