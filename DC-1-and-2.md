## DC1

To start log into DC1 and use sconfig to configure it's hostname and IP information according to the network resource. Then I ran the following commands to create the domain, and after that everything was managed from MGMT1
 - `Install-WindowsFeature AD-Domain-Services` - Install AD services
 - Install-ADDSForest -DomainName iea.local - Install and create the forest for your domain

## DC2

Do the same initial setup with DC2 that you did with DC1, but as part of the initial setup only add the AD Domain Services with this commend, do not install the ADDSForest:
 - `Install-WindowsFeature AD-Domain-Services`

I then had to add dc2 to the domain as a domain controller. To do this, I ran the following powershell command:
 - `Install-ADDSDomainController -InstallDns -Credential (Get-Credential) -DomainName iea.local`

*Side note, this did not actually work for me, it errored out so I did the below solution instead*

### Promote DC2 to a domain controller

After adding DC2 to the domain, I was able to add it in the server manager to be managed, and from management I could promote DC2 to a domain controller. I did this by clicking the flag in the upper right of the Server Manager Application, like so: 

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/f66a97d7-b31b-4097-a3ca-892faf2477ec)

And clicking the "promote this server to a domain controller" button from there. Then I set it to replicate DC1 in the setup of the domain controller.

## Testing

To test this I simply 