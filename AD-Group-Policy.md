
- [ ] Update RTVM Table

# Wallpaper GPO

Download a file and place it in a folder

1. Rightclick file and select advanced sharing

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/39d8fdf0-b9f3-4851-90a8-9f1ba3060a3a)

2. For object types Check `computers`

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/c4687114-2eae-4066-8423-07e88b44f45c)

3. Add computers (w1-iea, w2-iea, MGMT1-iea)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/ce2f5423-c82d-4afe-abe6-685132c41ae9)

4. Under permission check apply and ok

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/0ddef8bb-7fc6-4599-8bb6-c69e1c35d44f)

5. Advanced sharing apply and ok

6. On W1, W2, MGMT1 follow instructions and turn on network discovery

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/dab4cd3a-2b52-4492-b34c-e82091bc360c)

7. Check that the share is there

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/4639ab69-e153-4f58-870f-d2ee3e4df405)


## Group Policy Management

1. Tools > Group Policy Management

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/e62515b0-1679-4874-bd6f-926e4a01611f)

2. Right click IEA.local > create new GPO check link here (to domain)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/ca69e3dc-55e5-46da-b0fc-bee697cd0e4d)

3. Group Policy Management Editor (Under WallPaper name write out full UNC path `\\MGMT1-IEA\Wallpaper\Wallpaper2.jpg`)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/3d20306c-ac62-4902-b7e1-fc261c2e7c41)

4.  Add computers

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/bf3966c0-bc60-4b8b-bca7-4ec7313f117a)

5. I am not sure if this step is necessary but I enabled Active Desktop

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/f5e03ed2-08da-4de0-8494-3e028bf90974)

## On W1, W2, MGMT1

5. `gpupdate /force`

6. `gpresult /r` 

6. Logout and in again

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/fa2f273f-1d4d-4aeb-9ba3-e5eb61eba649)

Helpful Source: https://www.serveracademy.com/courses/group-policy-security-with-windows-server/deploying-a-desktop-background-to-your-domain-with-gpo-group-policy-object/


***

# Wallpaper Test for RVTM

`gpupdate /force`

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/859506a3-9cc9-4c32-85d4-4b2cc5b3f48f)

`gpresult /r` 

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/e1b4db03-9c01-468c-b95f-ff832f82191e)

Check Logging

***

# Remote Desktop Group Policy

### Starting place

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/725346ff-767e-40bc-bfb5-6142b2366072)

***

1. tools > Open Active directory Users and Computers > create new OU named RD (for remote desktop) > Place W1 and W2 in the OU

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/151253d4-0437-457c-99b2-78cbb0d28755)

2. tools > open group policy management > expand forest > expand domains > expand iea.local > right click on Group Policy Object > new

3. Named Enable remote

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/ef6c3bc2-001a-4e63-a740-e700890d28eb)

4. Right-click Enable Remote > Edit > Policies > Administrative templates > Windows Components > Remote Desktop Services > Remote Desktop Session Hosts > Connections 

5. Connections settings > Allow users to connect remotely using Remote Desktop Services

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/e91a8df4-92b6-449e-afba-77f6924b66bd)

6. Right click > Edit > check enabled > apply > Ok

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/e8039293-77d4-48a2-95e9-52afcfdcfdf7)

7. In the same editor find Windows Settings > Security settings > Windows Defender Firewall with Advanced Security > Inbound rules > Create a new rule > predefined

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/7efa2bf3-8c28-44d1-acff-f69774afe191)

8. Select all rules > Allow the connection > Finish

9. In GPM right-click RD and link an existing GPO > Select Enable Remote

***

On W1 and W2

1. gpupdate /force

2. check that firewall rules were successfully applied

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/d6292fe1-6441-4d5a-a53e-f387d4070db9)

3. Open the remote desktop enter either W1 or W2 depending and provide your password

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/dc1891fc-d567-4e09-babf-614efc1a9157)

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/99bd698e-8510-4d73-97e6-28c101ebce05)


### Even more proof

Can remote desktop from workstation 1 to workstation 2

<img width="880" alt="Screenshot 2024-04-22 at 9 16 23 AM" src="https://github.com/InaFricke/SYS265FinalProject/assets/122904467/56a4f206-53a5-4eff-b466-5b499908cc7a">

#### GPO Settings for Enable remote

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/ee59332c-ebf6-4119-8beb-745faaaebb63)





