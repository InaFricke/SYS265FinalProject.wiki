# Assigning Interfaces

The first process for configuring the firewall is to assign the interfaces. When the firewall has been booted, the network interfaces and a menu directory will be displayed with numbers that correspond to specific settings to be configured for the firewall.

* In the **Enter an option** field below the menu directory, type in the number ```1``` to access the settings to assign interfaces.
* The user will be asked whether or not they would like to set up VLANs. For the purposes of this project, type ```n``` for **No**.
* When prompted to assign the WAN interface, type ```em0```.
* When prompted to assign the LAN interface, type ```em1```.
* Type ```y``` for **Yes** when asked to proceed.

After the interfaces are assigned, the menu directory will be visible again and the assigned interfaces will be shown above.

![fw assign](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/3916c867-b56f-4d3c-bb17-3621e736a039)


# Configuring IP Addresses

The next process is to set up the network configurations for the WAN and LAN interfaces which will be used to establish connectivity.

* Back at the **Enter an option** field, type in the number ```2``` to access the settings for setting the IP addresses of interfaces.
* Type ```1``` to configure the WAN interface.
* When asked to configure the WAN interface via DHCP, type ```n``` for **No**.
* Enter the IPv4 address desired for the WAN interface. In the case of this project, the IPv4 address was set as **10.0.17.100**.
* Enter the subnet mask desired for the WAN interface. In the case of this project, the subnet mask was set as **16**.
* Enter the upstream gateway address desired for the WAN interface. In the case of this project, the upstream gateway address was set as **10.0.17.2**.
* When asked to edit the interface configurations via DHCP6, type ```n``` for **No**.
* Press the **ENTER** key to skip configuration of the WAN IPv6 address.
* When asked to revert to HTTP, type ```n``` for **No**.
* Finish editing the configurations.

Next, the LAN interface will be configured.

* Type in the number ```2``` in the **Enter an option** field.
* Type ```2``` to configure the LAN interface.
* Enter the IPv4 address desired for the LAN interface. In the case of this project, the IPv4 address was set as **172.16.1.2**.
* Enter the subnet mask desired for the LAN interface. In the case of this project, the subnet mask was set as **24**.
* Press the **ENTER** key to not configure an upstream gateway address.
* Press the **ENTER** key to not configure an IPv6 address.
* When asked to configure the DHCP server, type ```n``` for **No**.
* When asked to revert to HTTP, type ```n``` for **No**.
* Finish editing the configurations.

Once the user has returned to the menu directory, the finished interface configurations should be established in a manner similar to the following:

![fw configurations](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/565f59b9-2921-413a-9796-c4d5d8d8098e)

Further, the user can verify that network connectivity has been established successfully by opening the shell and running the ```ping``` command; say to ```ping``` the local server.

![fw pinging](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/e91d4511-a4c9-4894-9bc9-b995c97a3b06)