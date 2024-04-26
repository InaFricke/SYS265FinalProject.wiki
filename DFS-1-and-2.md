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

First, install DFS management tools under Remote Server Admin tools

![Screenshot 2024-04-23 at 4 33 10 PM](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/b62661bf-2b81-4586-8688-79dc6efc0517)

Plus DFS Replication (there is probably more stuff than needs to be installed here, I didn't know which computer needed what)

![Screenshot 2024-04-23 at 4 34 06 PM](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/7aa01417-795c-4019-961a-3f17b0ec4d73)

On DFS1 and DFS2, install the File and Storage Services and the DFS Replication roles. Also on DFS1 add the DFS Namespace role

![Screenshot 2024-04-23 at 4 36 49 PM](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/03957e8b-a444-4b03-b8bf-d002005e72e6)

### Namespace

Once everything is installed, under the File and Storage Services tab in MGMT, open the DFS Manager on DFS1 and create a new namespace. Then, add target folders on each of the replicated devices. This is what it looked like for me:

![Screenshot 2024-04-23 at 4 39 30 PM](https://github.com/InaFricke/SYS265FinalProject/assets/122904467/aa38b2c0-1c31-44bb-ac16-a28b7ce9c508)

It will then ask you to create a replication space, I said yes and set DFS1 as the primary and DFS2 and MGMT1 as the replicators

### User Profile GPO

Create a new GPO
 - Edit > Computer Configuration > Policies > Administrative Templates > System > User Profiles > `Set Roaming Path for all users logging onto this computer > Edit Policy > Enable it and set the destination to

# OLD

##### Create group

1. create a new group in active directories users and computers named `DFS Share` > added Alice, Bob and ifricke-adm

##### GPO

1. create a new GPO titled `DFS test` under group policy objects

2. Administrative templates > Shared Folders > enable `Allow DFS roots to be published`

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/21befca3-f646-41c6-bbd9-aa8341d52e49)

3. User configuration > Policies > Windows Settings > Folder Redirection > Desktop

4. Desktop properties > add the new group and target folder location

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/5bf7f95a-b563-4860-87f0-5d2467211d53)

5. 
![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/246c14ce-c3a9-489a-a063-cbc284c75749)

6. Add the group to the polociy

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/13a8a716-7cdd-439e-a74e-71d2b5879b03)

6. gpupdate /force

7. gpresult /r



