## MGMT1

Started by setting up the hostname and network information for MGMT1 as indicated in the Network Resources Page, then I fired up Server Manager and installed the Remote Server Administration Tools for AD DS, DHCP, DNS, and File Services

Notes: Had to turn on the firewall rules to allow pinging, which we used to test connectivity

Next I joined mgmt1 to the domain, then I was able to find and start managing DC1 from there

### Open SSH 

Had to install OpenSSH on Mgmt1 in order to manage it with Ansible. I did so by doing the following:

1. In services, find the "Windows Update" Service, and turn it to "Automatic"
2. Restart mgmt
3. Run `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

From there, do the following:
 - `Start-Service sshd`
 - `Set-Service -Name sshd -StartupType 'Automatic'`

### Set Powershell to be the Default Shell for SSH

 - `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
 - `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`