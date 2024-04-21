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
# DNS Records

In Server Manager on MGMT1, A and PTR records needed to be defined in the DNS Manager. This was necessary for copying the public RSA key over from MGMT2 and being able to SSH into Docker from another workstation.

![docker 7](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/7748c23e-a8b9-49b7-be6a-65ada02be4cb)
![docker 8](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/dc2191b5-ff72-44e1-b2c9-9bde26873d01)
***
# Creation of **deployer** User

Similar to DHCP1, DHCP2, and Util, a user named **deployer** was created to test SSH login and elevation to root without a password using RSA keys from MGMT2.

```
sudo adduser deployer
New password: "user input"
Retype new password: "user input"
ENTER (5 times)
Is the information correct? [Y/n]: y
```

A file named **passwordless_elevate** was also created in the **/etc/sudoers.d** directory to enable elevation to root without a password.

![docker 5](https://github.com/InaFricke/SYS265FinalProject/assets/112411033/17dd76a6-e058-4325-aa69-fc3dcf1b7eab)

*Also added later on were local users for the group*

# Adding Docker

In short, here is what I did:

`sudo apt update` - get the updated list of packages

`sudo apt install apt-transport-https ca-certificates curl software-properties-common` - Install a few pre-requisites

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -` - Install the GPG key for the official docker repository

`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"` - add the docker repository as a place the box can look for things

Double check that you are about to install from the Docker repo instead of the default Ubuntu one: `apt-cache policy docker-ce`

INSTALL DOCKER!!!

 - `sudo apt install docker-ce`
You can check the status of docker with: `sudo systemctl status docker`

### Docker Compose

Start by confirming the latest version of docker compose on this website: https://github.com/docker/compose/releases

For me this was 2.26.1, so that's what I used in the command below:

`sudo curl -L "https://github.com/docker/compose/releases/download/2.24.5/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

`sudo chmod +x /usr/local/bin/docker-compose` - Set the proper permissions to allow the docker-compose command to be executable

`docker compose version` - check the version of docker compose

### Docker Compose installed

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/d49a5c43-8bdd-4e85-9feb-f9dcd1a1ea9b)

# Deploying Plex

First I had to install git on docker so I could pull the yaml file I wanted to use from github

`sudo apt install git`

Then I decided to use awesome-compose's documentation for installing plex, because I have used it before in testing other things. To do this I needed to clone their repo:
 - `git clone https://github.com/docker/awesome-compose` - I cloned the whole repo because they have many useful docker applications that we might want to use in the future

Now you can see awesome-compose right here:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/61095a2a-8918-44e5-b790-4af5b22550d9)

I then navigated to /awesome-compose/plex and altered the value in the .env file. This determines where you put media for the plex server.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/276c8453-c1b1-4ef8-8436-ee5b158dbd06)

Now it was time to deploy plex. In the plex directory (/awesome-compose/plex) I ran the command `sudo docker compose up` to start the installation and running of the plex server.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/00017cfb-cf37-4b8b-95b5-a9b328784b24)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/63244cb1-8863-4f7b-8d43-452e5730d3e0)

In order to access the plex web interface used mgmt1 to navigate to http://docker-iea:32400/web

And finally, plex is set up!

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/f2caca6c-da68-4a10-9b3a-47394426d5ff)
