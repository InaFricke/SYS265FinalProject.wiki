Install Windows Server 2019 Server Core on both machines:

You need to install Windows Server 2019 on both physical or virtual machines. During installation, choose the Server Core installation option.
Initial Configuration:

After installation, you need to perform basic initial configurations such as setting the hostname, IP address, and DNS server.


`sconfig`

Follow the instructions in the Server Configuration tool to set the hostname, configure IP address, and DNS settings.

Install Active Directory Domain Services Role:

You will install the Active Directory Domain Services role on both servers.


`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

Promote the First Server to a Domain Controller:

On the first server, promote it to a domain controller and create a new forest:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/209aabc1-0bc5-42d1-b064-6271c8f0a8d3)

Replace <YourDomainName> with your desired domain name.

Promote the Second Server to a Domain Controller:

On the second server, promote it to a domain controller. This time, you'll join it to the existing domain.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/113868461/a004bba1-d871-495f-9c49-539a47887a23)
