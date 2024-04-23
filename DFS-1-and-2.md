## Initial Setup

I used `sconfig` to set up the IP information and addresses with the information seen in the Network Table
 - DFS1-IEA - 172.16.1.17
 - DFS2-IEA - 172.16.1.18

I also set up the default gateway and the dns servers the same as everything else in the domain. Then I added both to the domain (also using sconfig) with my domain admin credentials, and after a few restarts everything was happy and I was able to ping via hostname.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/b9e80732-0a97-4489-b132-6ea1f42055df)

I was also able to add both DFS servers to be managed by MGMT1

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/90384e4b-401e-458f-b577-b8a03eebd54a)


## OpenSSH

I had to set up OpenSSH on both DFSs so they can be managed by MGMT2. To do this I did the following on both domain controllers

 - Change the command line to powershell with `powershell`
 - Run `Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
 - `Start-Service sshd`
 - `Set-Service -Name sshd -StartupType 'Automatic'`

Set Powershell to be the Default Shell for SSH

 - `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
 - `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

## File and Storage Management

Install the file and storage services on the required boxes. On dfs 1, install the iSCSI target server role:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/0450c2c9-5bfe-4b38-9136-9cc21aef7a20)

Install this on mgmt1 and dfs2:

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/996d0318-d019-4ab0-9be6-e1abc71bf549)

Then I went to the File and Storage Services in Server Manager and went to create a new iSCI Virtual Disk. I called it Idea

![image](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/1af7f8c2-afe3-4d0d-92f6-a2b4157c521e)

While in the setup wizard, I made the target server dfs1, and I made mgmt1 and dfs 2 access servers, so they can access and manage the virtual disk