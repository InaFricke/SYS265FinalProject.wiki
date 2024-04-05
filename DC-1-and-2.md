## DC1

To start log into DC1 and use sconfig to configure it's hostname and IP information according to the network resource. Then I ran the following commands to create the domain, and after that everything was managed from MGMT1
 - `Install-WindowsFeature AD-Domain-Services` - Install AD services
 - Install-ADDSForest -DomainName iea.local - Install and create the forest for your domain

## DC2

Do the same initial setup with DC2 that you did with DC1, but as part of the initial setup only add the AD Domain Services with this commend, do not install the ADDSForest:
 - `Install-WindowsFeature AD-Domain-Services`

I then had to add dc2 to the domain as a domain controller. To do this, I ran the following powershell command:
 - `Install-ADDSDomainController -InstallDns -Credential (Get-Credential A\Administrator) -DomainName iea.local`