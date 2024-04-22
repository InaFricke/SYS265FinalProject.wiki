# Initial Set Up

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


* ifricke-adm (local adm)
* localadm (local adm)

### DNS Records

1. In DNS manager add A record and check the box to update PTR record along with box to allow others to update there records

<img width="285" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/aad3fcf5-1452-4533-b54b-f25dee522dc1">

2. Automatically updated dc2-iea's records

3. Test ping by name on w1-iea (successful)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/923d3f8c-951e-4e2e-b561-48c14315b9a7)


### Dissable root login

1. `sudo nano  /etc/ssh/sshd_config`

change from

<img width="149" alt="image" src="https://github.com/InaFricke/SYS265FinalProject/assets/112408740/1fce723b-9dfc-484f-a1a7-9f94c58db01b">

to

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/3b3c9e53-4ba3-4911-9c0d-a52641730ab3)


***

# Domain Join 

## Clean 

`sudo apt-get list-upgrade`

`sudo apt clean`

`sudo apt update`

`sudo apt list --upgradeable`


## Attempt 2

1. `sudo apt install -y sssd-tools realmd adcli`

Looks good everything was already installed.


2. `sudo realm -v discover iea.local`

It showed up as a domain, and was not connected.


3. `sudo realm -v join iea.local`

Sucsessfull!


***

### Test domain join


1. `realm list` to test

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/e216dd9e-c2d6-485d-a935-1075d8fc14d3)

2. In mgmt1, mgmt2 shows up as a computer

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/45a2acb3-e127-4dbd-9b7b-9fc9387aad76)

3. On mgmt2 I was able to log in using my domain admin account.

ifricke-adm@iea.local (@iea.local must be entered every time on Linux machines)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/0622b9ec-1bcf-498a-a4e7-88aefcbde9bc)


**Helpful video**:

https://www.youtube.com/watch?v=-4tFpUiEONo


### Did not work/ weren't nessicairy

`sudo apt install dnf`

`realm -v discover iea.local`

`realm -v join iea.local`

### Received this error (solved by performing the "clean" steps above)


![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/dc5d2735-39a1-4b5e-bd79-592c339e42b7)

***

# Ansible Installation

To install Ansible, the following command needed to be performed as a local administrator:

```sudo apt install ansible sshpass python3-paramiko```

The successful installation of Ansible can be verified by running the ```ansible --version``` command.

![mgmt2 ansible version](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/1e05e91f-a176-4f3b-8afa-07e199b0c07c)

***

# Creation of **deployer** User

Similar to DHCP1, DHCP2, Util, and Docker, a user named **deployer** was created was created to test SSH login and elevation to root without a password using RSA keys from MGMT2. The following command inputs will create a user named **deployer** as well as configure its password and home directory.

```
sudo adduser deployer
New password: "user input"
Retype new password: "user input"
ENTER (5 times)
Is the information correct? [Y/n]: y
```

![deployer mgmt2](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/2c2eb289-17d5-4574-922f-44f24c9b9bac)

***

# Creation of RSA Keys

After installing Ansible, while logged into the **deployer** user, RSA keys were created that would allow users on the other Linux and Ubuntu workstations to be SSH into and elevate without a password.

1. The key pair was generated with a passphrase.

```ssh-keygen -t ed25519 -C mgmt2-iea```

2. The private key was added to the SSH agent.

```
eval $(ssh-agent)
ssh-add ~/.ssh/id_ed25519
```

3. The lifetime of the key was set to 14400 seconds.

```ssh-add -t 14400```

4. The public key was copied to the Linux and Ubuntu workstations.

![ssh copy mgmt2](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/282760c5-81c5-4b98-b58b-b900c17f8faf)

By logging into MGMT2 through SSH on MGMT1, it was verified that the **deployer** users on the other workstations could be logged into and elevated to root without their passwords.

![mgmt2 ssh 1](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/53b8028a-42a8-44bc-8a19-4e565521ae68)
![mgmt2 ssh 2](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/a2d8a4e3-37aa-4208-9cf2-1af11850d9c5)

***

# Creation of Ansible Playbook

## Linux/Ubuntu Nodes

An Ansible playbook was created while logged into the **deployer** user on MGMT2 to verify connectivity to the Linux and Ubuntu nodes.

1. Create a directory called **ansible/roles**.
2. Navigate to the new directory.
3. Create a file called **inventory.txt** that includes the hostnames of the Linux/Ubuntu nodes and potentially groups them.

![mgmt2 playbook 1](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/08e56af7-2836-45d3-a2f7-02bb9ee25f3d)

4. Run a command on the playbook to test connectivity, such as:
* `ansible all -m ping -i inventory.txt`
* `ansible all -a id -i inventory.txt`
* `ansible all -a "systemctl status firewalld" -i inventory.txt`

![mgmt2 playbook 2](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/5bea5627-ac09-420b-8b0f-ab74a948bf4a)

## Windows Nodes

1. Create a file called **win_inventory.txt** that includes the hostnames of the Windows nodes and these configurations.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/b74f71df-d40c-44b3-8cf8-daf3315b1294)

2. Run this command on the playbook to test connectivity:

`ansible windows -i win_inventory.txt -m win_ping -u apasek-adm3@iea.local --ask-pass`

![windows ping](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/46dbea2f-38f0-4c33-84b8-e869970f7940)

***

## Ansible Installing Features

Using Ansible, some features were installed using the `yum` and `apt-get` commands for the Centos and Ubuntu boxes respectively.

### Installing Tree using Yum

A .yml file named **centos_software.yml** was created in the **/roles** directory to install the **tree** package using the **yum** command on the Centos VMs including dhcp1, dhcp2, and util1.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/96f6a472-3310-4366-8f12-b7991bc2203c)

Then the playbook was ran on the **inventory.txt** file with the Centos hosts to perform the installation.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/a749198c-fd40-4353-ba69-6398111e64d4)

### Installing Tree using Apt-Get

For the docker VM, a .yml file named **ubuntu_software.yml** was created in the **/roles** directory to install the **tree** package using the **apt-get** command.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/622b4c57-092b-4d00-9839-d84a4b6da8a3)

Then the playbook was ran on the **inventory_2.txt** file with the Ubuntu hosts to perform the installation.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/6f1b3b75-9d0c-4290-9c0a-581eb3604100)

### Adding a Linux User

Next, a new text file called **linux_inventory.txt** was created in the **/ansible** directory to include all of the Linux hosts (Centos and Ubuntu).

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/8197fd1b-bccb-4d72-b1e6-813b441be8a1)

In addition, a new .yml file called **linux_software.yml** was created in the **/roles** directory to add a new user to the Linux VMs and set a preconfigured password.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/fa1e485f-a904-4c47-8edb-a3cd54d51712)

Then the playbook was ran on the **linux_inventory.txt** file with the Linux hosts to complete the process.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/ddde1d61-a6f4-45ed-80ac-d21c474a950c)

### Adding a Windows Domain User

The last process was to create a playbook that would add a new Windows Domain user to dc1 and dc2.

In order to do this, we first had to install the module **microsoft.ad** from the Ansible Galaxy Collection.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/f605fe14-2bb8-456b-8397-9e4a4c017f01)

Next we created a text file called **win_inventory.txt** in the **/ansible** directory that included the domain controller hosts as well as home directory configurations.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/0d43f5aa-c89c-498d-90a4-88d75e7162cb)

Then we created a .yml file called **win_software.yml** in the **/roles** directory to perform the task for adding the user.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/45ee70e0-e39d-49bd-ba9a-03199ba314cd)

Finally, we ran the playbook on the **win_inventory.txt** file to complete the process.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/39ecdb23-c3ed-4974-ad88-6b950117f6ea)

By looking up the Active Directory records on mgmt1, it can be seen that the user has been added successfully.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/73e2fdd3-4cf9-42be-9d22-c2b3454eeb53)