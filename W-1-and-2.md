To begin, I had to log in to each of the workstations and configure their IP information (because I was doing this before DHCP was set up) then join them to the domain and change their hostnames by using the following menus and my domain admin credentials

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/6743ec0c-5d20-4c54-889e-fa228172b12f)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/abc851d7-9040-47d0-b7a3-6bac03c3d9b6)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/85cee628-d033-4e9c-add9-1506fc96332e)

After making these configurations, I had to edit the firewall rules to enable the inbound rules for File and Printer Sharing (ICMPv4 and ICMPv6).

![icmp rule](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/b40300a5-876c-4852-abd9-26fb2ed0577c)

***

# DHCP W1

1. Network and Internet > Network Connections > Ethernet0 > Properties > IPV4 Properties >

2. 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/dbab93ca-2bb4-4501-a070-6817988faf9f)

Check `ipconfig /all`

<img width="334" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/8b737de8-3d74-42f2-9473-9a0d27ec65cf">

# DHCP W2

1. Network and Internet > Network Connections > Ethernet0 > Properties > IPV4 Properties >

2. 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/dbab93ca-2bb4-4501-a070-6817988faf9f)

Check `ipconfig /all`

3. 
```
ipconfig/release

ipconfig/renew

ipconfig /all

```

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/da864f34-6f2e-42eb-826f-55d087bb9d93)


***

### Testing DHCP redundancy

1. On w1-iea `ipconfig/relase`

2. Disconnect dhcp1-iea from LAN

<img width="424" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/c0c84e6c-a7f8-4d98-91e7-f98857e7a36f">


3.  On w1-iea 

 ```
ipconfig/renew

ipconfig /all

```

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/c82ec1a5-9df8-44e9-87c8-65abc8e42225)

4.  w1-iea now connects to dhcp2 to receive its IP


***


### Connectivity testing

Ran a trace route to champlain.edu to prove that connectivity through the firewall to outside sources works

Workstation 1

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/b6c49e6a-19d9-4e80-bc0b-5d3d68638de2)

Workstation 2

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/c491b4f4-3bfb-4e77-a58c-97c69e598b76)

MGMT1

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/fe5a31ff-1040-40fa-9d9c-a0b33525b318)


## Remote Desktop

Can remote desktop from workstation 1 to workstation 2

<img width="880" alt="Screenshot 2024-04-22 at 9 16 23 AM" src="https://github.com/InaFricke/SYS265FinalProject/assets/122904467/56a4f206-53a5-4eff-b466-5b499908cc7a">
