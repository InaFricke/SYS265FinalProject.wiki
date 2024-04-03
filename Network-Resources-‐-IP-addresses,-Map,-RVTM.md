IP Address Table

| Hostname | IP address |
| --- | --- |
| fw1-iea | WAN - 10.0.17.X LAN - 172.16.1.2 |
| docker-iea | 172.16.1.5 |
| dhcp1-iea | 172.16.1.10 |
| dhcp2-iea | 172.16.1.11 |
| mgmt2-iea | ? |
| dc1-iea | 172.16.1.12 |
| dc2-iea | 172.16.1.13 |
| mgmt1-iea | 172.16.1.14 |
| mgmt2-iea | ? |
| wks1-iea | 172.16.1.101 |
| wks2-iea | 172.16.1.102 |
| dfs1-iea | ? |
| dfs2-iea | ? |
| util-iea | 172.16.1.15 |

### Network Map

Link to network map (updated as we go):
[[Network Map (Public view)|https://www.canva.com/design/DAGBXixV7Kg/4MEt3gRTaeSN5-Zhe88yMw/view?utm_content=DAGBXixV7Kg&utm_campaign=designshare&utm_medium=link&utm_source=editor]]

## RVTM Table for SYS-265 Final

| Requirement  | Description | Test |
| --- | --- | --- |
| 1  | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1  | TBD |
| 1.1  | Derived - Connectivity testing for milestone 1. W1, W2, and MGMT1 should be able to get to internet resources via the firewall by name and IP  | TBD |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1 | TBD |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems | TBD |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook | TBD |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems | TBD |
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements) | TBD |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | TBD |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another | TBD
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1 | TBD |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share | TBD |
| 11 | Use Ansible to install an apt-package | TBD |
| 12 | Use Ansible to install a yum package | TBD |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password | TBD |
| 14 | Use Ansible to add a new Windows domain user | TBD |
