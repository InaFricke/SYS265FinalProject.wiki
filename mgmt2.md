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

```groups ifricke-adm to check if it worked```

<img width="168" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/1c7d8dd2-a333-4bcd-8c99-37106516edbb">







