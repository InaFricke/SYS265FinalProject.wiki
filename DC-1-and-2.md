## DC1

To start log into DC1 and use sconfig to configure it's hostname and IP information according to the network resource. Then I ran the following commands to create the domain, and after that everything was managed from MGMT1
 - Install-WindowsFeature AD-Domain-Services - Install AD services
 - Install-ADDSForest -DomainName iea.local - Install and create the forest for your domain