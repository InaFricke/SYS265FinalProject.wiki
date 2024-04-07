To begin, I had to log in to each of the workstations and configure their IP information (because I was doing this before DHCP was set up) then join them to the domain and change their hostnames by using the following menus and my domain admin credentials

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/6743ec0c-5d20-4c54-889e-fa228172b12f)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/abc851d7-9040-47d0-b7a3-6bac03c3d9b6)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/85cee628-d033-4e9c-add9-1506fc96332e)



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

### Testing redundancy

1. On w1-iea `ipconfig/relase`

2. disconnect dhcp1-iea from LAN

<img width="628" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/984cba9d-c18b-4fa8-9520-e4231db45030">


3.  On w1-iea 

 ```
ipconfig/renew

ipconfig /all

```

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/c82ec1a5-9df8-44e9-87c8-65abc8e42225)

4.  w1-iea now is using a IP address provided by dhcp2-iea