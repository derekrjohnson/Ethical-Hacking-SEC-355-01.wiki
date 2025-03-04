# Lab 7.1 - Exploiting Pippin
### Deliverable 1
![{DA45D336-D5DF-4C38-A72C-B0F617ED47CF}](https://github.com/user-attachments/assets/e8b3a669-590c-427b-81ed-9193a2c3cd1a)
 - MediaWiki 1.32.0
<p>
This nmap -sV scan returns services and the version number of said service. We can see ftp, ssh, and http are all configured on the host.
The FTP server allowed anonymous logon with an uploads directory that has full read, write, and execute permissions.
</p>

### Deliverable 2
![{D5ABB95C-8133-4A0E-90E5-3716C37B9E2E}](https://github.com/user-attachments/assets/a6460007-c796-418f-bedf-d91e7df93d13)
![{16E8919B-1B2D-4793-9828-F074EEB1FC90}](https://github.com/user-attachments/assets/fe068f7c-b329-409f-9b6e-30f95b275014)
![{D4C56E13-7F40-4AA8-948A-D2D0CFA46180}](https://github.com/user-attachments/assets/996f27ed-4a89-4d72-ab69-6b1fe86e2490)
<p>
Interacting with the services.
</p>

### Deliverable 3
 - The two services that stand out to me is ftp and http. FTP is file transfer protocol however, if you are able to listen to the connection the files transferred are not encrypted. Additionally it has a low version number as well as httpd that also has php running.

### Deliverable 4
![deliverable](https://github.com/user-attachments/assets/eb8e0d5d-8dd8-46ea-bc61-d4f19c03746b)
<p>
I made a php reverse shell and named it financial_statements4.php. This was a simple reverse shell found in kali.
By accessing the php file on the FTP server it executes the reverse shell.
</p>

### Deliverable 5
![{55B94278-2164-471B-837E-FF39A759F47D}](https://github.com/user-attachments/assets/67827583-1a6f-4364-b8fe-892e97fc706d)
 - root and peregrin.took are both accounts of interest
 - **Left off looking through LocalSettings.php**
<p>
With the php reverse shell you are able to execute commands like the one above.
</p>

### Deliverable 6
I was able to find the $wgDBuser and $wgDBpassword in LocalSettings.php. I tried the password 1Tookie for the user peregrin.took and it worked!

### Deliverable 7
![image](https://github.com/user-attachments/assets/f81e4385-7de0-43c6-a95d-d3e7eebc4fff)
<p>
The password used in LocalSettings.php happens to be the password of the peregrin.took account on the host.
</p>

### Deliverable 8
![image](https://github.com/user-attachments/assets/e9674e53-5db8-4ad5-ac85-b9722cdd7698)
<p>
I enumerated the database and the user credentials with the following commands.
</p>

```
mysql -u root -p
use mediawiki
select user_name,user_password from user;
```
<p>
The above output was copied to my local kali vm on my laptop (more resources) to make cracking go faster.
</p>

### Deliverable 9
![image](https://github.com/user-attachments/assets/93a0069b-0630-48ed-8d51-7bd426277de0)
![image](https://github.com/user-attachments/assets/5d38983b-65b6-4c07-a04d-a8b8fdd9d83a)
![image](https://github.com/user-attachments/assets/d2fbd5dc-7f68-4fc5-b653-898216910501)
<p>
-m is where you can specify the hash mode, -a 0 means you are passing a wordlist for the passwords to be used to try to crack the hash, you then pass the txt file with the hashes and your password list.
</p>

### Deliverable 10 - Reflection
<p>The administrator should disable anonymous logon for the FTP server preventing easy access to the system.</p>
<p>The administrator should handle and check for PHP code execution to prevent accessing the system that way.</p>
<p>The administrator should move the localsetting.php file to somewhere it can not be seen and change the peregrin.took password to be different from the db. Additionally, the webserver should have its own account to access the db.</p>
<p>The administrator should not use the same passwords for root and peregrin.took in the db or media wiki.</p>
<p>The administrator should also disable root logon to prevent direct logon as root.</p>

# Assignment 7.1 Webshells
### Deliverable 1
![image](https://github.com/user-attachments/assets/3df9e839-f7cf-4370-b0fa-98df05021846)

### Deliverable 2
![image](https://github.com/user-attachments/assets/32519fc1-c017-4153-8511-11196a630c7e)
![image](https://github.com/user-attachments/assets/508359f2-597f-4672-864b-ac1a84e7d5b9)
![image](https://github.com/user-attachments/assets/75262163-6c2e-4d9d-a9a8-293b64e459ac)
![image](https://github.com/user-attachments/assets/808bcc7e-fbda-4d75-8136-ccb1b5450b91)