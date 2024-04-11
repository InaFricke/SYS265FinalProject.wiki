# Set Up

1. Connect to LAN

2. `sudo vi/etc/netplan/00-installer-config.yaml`

<img width="275" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/713282d5-07d5-4a32-b139-ba54259e2a69">

3. `wq`

4. `sudo netplan apply`

5. Test ping by IP and by name to test DNS


***

### Change name

1. `sudo nano /etc/hostname`

<img width="311" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/31d6e8c2-8102-413b-83ff-c170f58141eb">

2. ctrl O ctrl x

3. Restart

<img width="167" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/082c3cbc-aa8c-42ab-a44b-feabe91ae58e">


### Privleged Users

1. Create a local user then a power user

```sudo adduser ifricke-adm```

```sudo usermod aG sudo ifricke-adm```

<img width="168" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/1c7d8dd2-a333-4bcd-8c99-37106516edbb">

### DNS Records

1. In DNS manager add A record and check the box to update PTR record along with box to allow others to update there records

<img width="285" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/aad3fcf5-1452-4533-b54b-f25dee522dc1">

2. Automatically updated dc2-iea's records

3. Test ping by name on w1-iea (successful)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/923d3f8c-951e-4e2e-b561-48c14315b9a7)

### Check that it is domain joined

1. ssh from w1-iea into mgmt2-iea using ifricke-adm

<img width="526" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/ff2182f3-1496-4533-a1d8-8bc3bf219a33">

2. Successful

### Dissable root login

1. `sudo nano  /etc/ssh/sshd_config`

change from

<img width="149" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/1fce723b-9dfc-484f-a1a7-9f94c58db01b">

to

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/3b3c9e53-4ba3-4911-9c0d-a52641730ab3)



***

### Not necessary

`sudo apt install dnf`

`realm -v discover iea.local`

`realm -v join iea.local`

### Error

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/dc5d2735-39a1-4b5e-bd79-592c339e42b7)

## Clean and retry

`sudo apt-get list-upgrade`

`sudo apt clean`

`sudo apt update`

`sudo apt list --upgradeable'


***

`sudo apt install -y sssd-tools realmd adcli`

Looks good everything was already installed.

`sudo realm -v discover iea.local`

It showed up as a domain, and was not connected.

`sudo realm -v join iea.local`

Sucsessfull!

`realm list to test`

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/e216dd9e-c2d6-485d-a935-1075d8fc14d3)

In mgmt1, mgmt2 shows up as a computer

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/45a2acb3-e127-4dbd-9b7b-9fc9387aad76)

On mgmt2 I was able to login using my domain admin account.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/0622b9ec-1bcf-498a-a4e7-88aefcbde9bc)

Helpful video:

https://www.youtube.com/watch?v=-4tFpUiEONo














