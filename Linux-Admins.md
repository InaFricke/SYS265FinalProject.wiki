# Linux Admins

### Create AD Security Group 

1. In the Active directory users and computers create a new group under the iea.local called linux-admin

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/c256de1b-2826-4b18-8cec-a3ef9836ce0e)

2. Configure Linux System for AD Integration: util-iea has been joined to the domain 

[UTIL-IEA Domain Join Instructions](https://github.com/InaFricke/SYS265FinalProject/wiki/UTIL#joining-the-domain)

3. On UTIL navigate to /etc/sudoers then run `sudo visudo`

enter the line below, then save and close. The syntax is important. It does not matter where the line goes in the document, I put it at the bottom so it was easy to find. (Must add the @iea.local after the group)

`%linux-admins@iea.local   (tab)  ALL=(ALL)  (tab)  NOPASSWD: ALL`

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/4484c6ac-d387-404c-a453-b4263b08ea55)


4. Back on mgmt1 In the Active directory users and computers >  Users > select a user you want to add > properties > member of > then add the linux-admins group

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/f69c2a8d-b866-4640-9f49-f55f86cab4af)

# Test 

1. Proof my Domain account can enter root.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/a599d939-7321-4937-832e-20c9fd4080fb)

2. Proof my Domain account is not a member of the wheel group.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/33c41d32-40db-4daa-8e57-c3ec9ed5f87c)


***
non-priv-user73

Test on User Bob

1. Added Bob to the group, 

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/4e868ff7-52a1-4f32-89c2-f2867957fe56)

2. Proof Bob is not a member of the wheel group.

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/33c41d32-40db-4daa-8e57-c3ec9ed5f87c)

3. Bob can elevate to root

![image](https://github.com/InaFricke/SYS265FinalProject/assets/112408740/630ba27c-cfe3-437b-a764-5d309090419f)

