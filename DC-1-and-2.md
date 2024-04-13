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

## Testing Domain Controller Redundancy

To test this I simply disconnected the first Domain Controller (DC1) from the network in VSphere, like so:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/87cbcb97-677e-4225-b54a-5827fd9f0a75)

Then I went to W2 and logged in as a domain user. Below you will see workstation 2, logged in as my domain admin, with a failed ping to dc1 (to show that it is unreachable) and a successful ping to dc2 (to show that this is now controlling the domain)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/b41d02fe-9d5f-4fe2-98a2-6553f3998445)

## Setting Up OpenSSH

I had to set up OpenSSH on both DCs so they can be managed by MGMT2. To do this I did the following on both domain controllers
 - Change the command line to powershell with `powershell`
 - Run `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
 - `Start-Service sshd`
 - `Set-Service -Name sshd -StartupType 'Automatic'`

Set Powershell to be the Default Shell for SSH
 - `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
 - `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

This is what that will look like 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/85f8a56a-60cb-40a6-9146-dde1c0b1d2ac)

