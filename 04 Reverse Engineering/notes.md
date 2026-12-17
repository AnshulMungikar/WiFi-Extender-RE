## Finding password files
While doing browsing the filesystem. Inside the folder we see 4 files containg the password hashes of some users.
<img width="675" height="477" alt="image" src="https://github.com/user-attachments/assets/20d9de71-0a56-4c08-a6ae-516305ed7f42" />
```bash
total 64
-rwxr-xr-x. 1 anshul anshul  267 May 11  2025 fstab
-rwxr-xr-x. 1 anshul anshul   32 May 11  2025 group
-rwxr-xr-x. 1 anshul anshul   10 May 11  2025 group_private
-rw-r--r--. 1 anshul anshul   36 Nov 19 20:52 hash.txt
-rwxr-xr-x. 1 anshul anshul  108 May 11  2025 hotplug2.rules
drwxrwxr-x. 1 anshul anshul    6 May 11  2025 init.d
-rwxr-xr-x. 1 anshul anshul   89 May 11  2025 inittab
drwxrwxr-x. 1 anshul anshul   18 May 11  2025 iproute2
-rwxr-xr-x. 1 anshul anshul 1548 May 11  2025 ld.so.cache
-rwxr-xr-x. 1 anshul anshul   14 May 11  2025 ld.so.conf
-rwxr-xr-x. 1 anshul anshul    0 May 11  2025 mdev.conf
-rwxr-xr-x. 1 anshul anshul  260 May 11  2025 passwd
-rwxr-xr-x. 1 anshul anshul  122 May 11  2025 passwd_private
-rwxr-xr-x. 1 anshul anshul  158 May 11  2025 proto_class.txt
-rwxr-xr-x. 1 anshul anshul  113 May 11  2025 shadow
-rwxr-xr-x. 1 anshul anshul  113 May 11  2025 shadow_private
-rwxr-xr-x. 1 anshul anshul 4609 May 11  2025 snmpd.conf
drwxrwxr-x. 1 anshul anshul   18 May 11  2025 udev
-rwxr-xr-x. 1 anshul anshul   89 May 11  2025 wds.sh
```
The text inside the files 
anshul@fedora:  /extracted-firmmware/extractions/dump1.bin.extracted/20000/extractions/partition_1.bin.extracted/0/squashfs-root/etc_ro$ cat passwd passwd_private shadow shadow_private 
admin:6HgsSsJIEOc2U:0:0:Administrator:/:/bin/sh
support:Ead09Ca6IhzZY:0:0:Technical Support:/:/bin/sh
user:tGqcT.qjxbEik:0:0:Normal User:/:/bin/sh
nobody:VBcCXSNG7zBAY:0:0:nobody for ftp:/:/bin/sh
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:0:0:xunman:/:/bin/sh
root:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:0:0:root:/:/bin/sh
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:0:0:xunman:/:/bin/sh
root:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:14319::::::
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:19929:0:99999:7:::
root:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:14319::::::
xunman:$1$EreHJPLP$oUIfqeS5D7/vDUhpKZo3D0:19929:0:99999:7:::


Every user in the system has root privileges. 



# Identifying the firmware
after running 
```bash
namp -sV -p- 192.168.11.1
```
output 
```bash
Starting Nmap 7.92 ( https://nmap.org ) at 2026-12-17 13:21 IST
Nmap scan report for 192.168.11.1
Host is up (0.035s latency).
Not shown: 65532 closed tcp ports (conn-refused)
PORT     STATE SERVICE    VERSION
80/tcp   open  http       Tenda WAP http admin
1990/tcp open  tcpwrapped
5916/tcp open  unknown
Service Info: Device: WAP

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 409.80 seconds

```
This shows the firmware is most probably a modified tenda firmware.
After opening /bin/httpd binary in ghidra and searching for tenda in teh symbol tree colunm we see 
<img width="558" height="608" alt="image" src="https://github.com/user-attachments/assets/f4c763f5-ab95-42a9-ad16-c1a89d614da6" />

This confirms the firmware is a modified firmware of a tenda device. 

# Mapping the attack surface. 
after running 
```bash
namp -sV -p- 192.168.11.1
```
output 
```bash
Starting Nmap 7.92 ( https://nmap.org ) at 2026-12-17 13:21 IST
Nmap scan report for 192.168.11.1
Host is up (0.035s latency).
Not shown: 65532 closed tcp ports (conn-refused)
PORT     STATE SERVICE    VERSION
80/tcp   open  http       Tenda WAP http admin
1990/tcp open  tcpwrapped
5916/tcp open  unknown
Service Info: Device: WAP

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 409.80 seconds

```
The ports 1990 and 5916 are open and unidenfiable by nmap so these are worth check out. 


# Analysis
Starting with the /bin/httpd binary. 
<img width="3840" height="2125" alt="image" src="https://github.com/user-attachments/assets/e61bde3c-9971-458a-8516-b7527801029b" />
In the tenda firmware the request handlers are,
formDefineTendDa, formexeCommand, doSystemCmd, etc
In the formdefinetenda function it lists all the available emdpoints. 
<img width="3840" height="2113" alt="image" src="https://github.com/user-attachments/assets/b2086bf2-c5c9-4cb2-88d0-d53373483311" />

