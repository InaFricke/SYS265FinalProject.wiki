## Initial Setup

I used `sconfig` to set up the IP information and addresses with the information seen in the Network Table
 - DFS1-IEA - 172.16.1.17
 - DFS-IEA - 172.16.1.18

I also set up the default gateway and the dns servers the same as everything else in the domain. Then I added both to the domain (also using sconfig) with my domain admin credentials, and after a few restarts everything was happy and I was able to ping via hostname.

## OpenSSH

I had to set up OpenSSH on both DFSs so they can be managed by MGMT2. To do this I did the following on both domain controllers

 - Change the command line to powershell with `powershell`
 - Run `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
 - `Start-Service sshd`
 - `Set-Service -Name sshd -StartupType 'Automatic'`

Set Powershell to be the Default Shell for SSH

 - Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
 - New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force