# Class Activity 10.1 - Linux - Permission Vulnerabilities

### Deliverable 1
![{9ED751BA-0A6C-4E90-BBBF-30E2D254A634}](https://github.com/user-attachments/assets/ca2ac2f8-9443-41d5-8659-f5fe48a42103)

### Deliverable 2

![image](https://github.com/user-attachments/assets/8981cfa0-3502-4cfa-824f-5e66d0538b14)
<p>Numeric Translation</p>
<p>rwx = 421 = 7</p>
<p>r-x = 401 = 5</p>
<p>r-x = 401 = 5</p>
<p>4755 </p>

### Deliverable 3
![image](https://github.com/user-attachments/assets/099a9df6-e914-4d08-bf5a-d86a527cd73a)

### Deliverable 4
![image](https://github.com/user-attachments/assets/ae28a28f-c0a2-4a87-a0f0-30d2eba7ebe7)

### Deliverable 5
![{8B902B02-5F29-4D4C-BDF7-E437C1B0E740}](https://github.com/user-attachments/assets/389d502b-1447-4ecd-9f77-e27cf0d95213)

### Deliverable 6
![image](https://github.com/user-attachments/assets/80ef3639-2f2f-4f98-bf91-c79aa469fa02)

### Deliverable 7
![{39528ED6-4070-4068-9C41-EE6377C53F18}](https://github.com/user-attachments/assets/f5f12f94-e540-4eab-844d-b9670e9ce391)

### Deliverable 8
```find / -perm -4755 -type f 2> /dev/null```
<p>This find command searches all directories given the / with -type meaning file type and -perm -4755 telling it to look for files with that permission. 2> /dev/null ignores all errors.</p>

# Lab 10.2 - Exploiting Nancurinir

### Part 1 - Investigation

Target IP Address: nancurunir.shire.org 10.0.5.28

![{198B7C01-46DC-4372-BED7-AD59A86BC25E}](https://github.com/user-attachments/assets/51cd261b-e5c3-48ae-a927-379322300e6f)

### Open Ports

![{4F0A6005-795A-4BFD-BF66-57B18C98EE30}](https://github.com/user-attachments/assets/48f2ef62-9381-441c-a979-5e81d3e92f5d)

### Discovered Vulnerabilities

<p>
In the alt text of the GIF is the password 'shallnotpass' for user gandalf. When running dirb on 10.0.5.28 I found the phpmyadmin page where you log in.
</p>

Exploit 50457 allows you to execute remote code on the target. It is a python script that makes a connection to php my admin given the username and password. Usage: {} [ipaddr] [port] [path] [username] [password] [command]
Example: {} 192.168.56.65 8080 /phpmyadmin username password whoami. [https://www.exploit-db.com/exploits/50457](https://www.exploit-db.com/exploits/50457)

### How you achieved a foothold

My foothold was achieved via bash reverse shell. [https://github.com/derekrjohnson/Ethical-Hacking-SEC-355-01/wiki/Week-8#deliverable-5](https://github.com/derekrjohnson/Ethical-Hacking-SEC-355-01/wiki/Week-8#deliverable-5)

### How you achieved root/Administrative level compromise

I went back to the phpmyadmin page, [http://10.0.5.28/phpmyadmin/sql.php?db=mysql&table=user](http://10.0.5.28/phpmyadmin/sql.php?db=mysql&table=user), to try to find password hashes associated with user accounts on the system. I found the hash for the root user and leveraged [https://crackstation.net](https://crackstation.net). The cracked hash is gandalfthewhite.

With that password I am able to su to gandalf. In doing so I loose my interactive shell so, I use the following python to get an interactive shell back again.

```python3 -c 'import pty; pty.spawn("/bin/bash")'```

Now I can run sudo su enter the password again and achieve the root user!

### User Flag

![{44E34C9C-78E1-4ED9-A57A-4D9D05D3396F}](https://github.com/user-attachments/assets/9d7c7646-afe1-4d53-ba09-e6424308b444)

### Root Flag

![{8EC49C68-3B1E-403C-BA66-4063025628F5}](https://github.com/user-attachments/assets/67cee90b-47a2-4cc6-8e1b-1d3453a74d81)

### How might the vulnerabilities be mitigated by the system administrator?

The first issue was that the password for gandalf user on phpmyadmin page was very insecure, there was no mfa either. Once I had those credentials I can run the python exploit that allows you to run remote code on the system. This allowed me to make a reverse shell. The admin could of also block any traffic inbound and outbound except port 80 and 22 for ssh and http this would make it a lot more difficult to achieve a reverse shell. In terms of elevating permissions, having a more secure password, ubi keys, mfa, or any form of stronger authentication would prevent the user from simply su to gandalf and then run a sudo su. Additionally, you could monitor and alert on activity such as reverse shell commands and accessing the root user. Python is also not being used by this system so it should not be installed on to it.
