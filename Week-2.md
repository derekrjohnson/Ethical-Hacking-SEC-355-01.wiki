# Activity 2.1 - Host Discovery

### Deliverable 1
![image](https://github.com/user-attachments/assets/7a4f2865-a106-4f8e-bafe-3b08fbbc1702)

### Deliverable 2
![image](https://github.com/user-attachments/assets/fe678a77-7443-43a8-812f-71caf4e924f5)

### Deliverable 3
![image](https://github.com/user-attachments/assets/d7b7c718-74d5-403d-89c4-21fe3d0f0d91)

### Deliverable 4
![image](https://github.com/user-attachments/assets/57deb4fa-18f8-4fdd-86f7-6c396a1dfad2)

### Deliverable 5
I noticed that nmap is using icmp and tcp. For the tcp handshake it is sending a syn and ack at the same time completing the handshake. 
The target then sends a connection reset back to kali. 

### Deliverable 6
![image](https://github.com/user-attachments/assets/58fd4d87-2293-4d3f-8f51-991fe56e2ae5)

### Code
```
# This is a ping sweep using normal ping
for ip in 10.0.5.{2..50}; do ping -c 1 -W 1 $ip &> /dev/null && echo "$ip is up" >> sweep.txt; done 
# This is a ping sweep using fping
fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null
# This is a ping sweep using nmap
nmap -n -vv -sn 10.0.5.2-50 2>/dev/null | grep -v 'host down' | grep -E -o '10.*'
```
# Assignment 2.1 - Port Scanning 1
### Deliverable 1
![image](https://github.com/user-attachments/assets/d135d4e5-e592-48c5-a911-ed01e532f284)

### Deliverable 2
![{414D25BC-28B4-40AC-840A-97A9F2601A57}](https://github.com/user-attachments/assets/1c98a147-4f39-4119-aa35-948cd3b8640e)
![{02BD459D-4C84-41F0-8DA9-0CCD1DD3EB34}](https://github.com/user-attachments/assets/d98a2191-6b54-49d3-b9b2-c88faea8f1f6)
[https://github.com/derekrjohnson/Ethical-Hacking-SEC-355-01/tree/main/week-2](https://github.com/derekrjohnson/Ethical-Hacking-SEC-355-01/tree/main/week-2)

### Deliverable 3
/dev/tcp/<ip address>/<port> is a way which you can connect to a web server via TCP and send data to a specific port. This is why we use it
in our homemade port scan.

### Deliverable 4
![{C2E396C4-4698-4472-BA06-5692C10A0428}](https://github.com/user-attachments/assets/f9d0933b-37ae-43cd-9813-8c5a34849cb1)

### Deliverable 5
![{E7924309-DEF3-4254-8EAB-FDAB0B1E1770}](https://github.com/user-attachments/assets/313e3bbb-bd8e-4c95-a169-aa2e4c9bdbd7)

### Deliverable 6
![{0FACA0FD-823C-48F6-A42B-D70D2D386804}](https://github.com/user-attachments/assets/01c995ff-b80a-4485-b991-06beb6c9424d)
First, nmap sends a TCP syn to 3389. The remote host returns a SYN, ACK. Then nmap sends a RST to reset the connection.
The first scan does the same thing however, the ports are different.

### Deliverable 7
![{76EF9222-9F58-4C11-8565-BE3BB9F1EAE3}](https://github.com/user-attachments/assets/a2ac2897-9e2d-4f9b-a48e-6378d54b297e)

### Deliverable 8
[https://github.com/derekrjohnson/Ethical-Hacking-SEC-355-01](https://github.com/derekrjohnson/Ethical-Hacking-SEC-355-01)

# Assignment 2.2
### Deliverable 1
![{0FC2F8B3-C861-4D17-9DA8-A938A84B12DA}](https://github.com/user-attachments/assets/154a7fc8-df14-496d-90bd-8b05df32bf4d)
![{984B131F-DA9A-41B1-9F6F-C9AC0A734D0C}](https://github.com/user-attachments/assets/31157387-23ea-4289-96ba-b997170dac15)

### Deliverable 2
![{B2B658E1-F6F0-4F53-A368-1EF49909C374}](https://github.com/user-attachments/assets/371b51f6-94d4-472e-9b9a-3252d39b09e9)

### Deliverable 3
![{4EEA34AC-EE8B-47A1-AF63-F881D7D9E38B}](https://github.com/user-attachments/assets/ea5fc82f-0fc4-4d62-ad34-bf104a707647)

### Deliverable 4
![{9AC0E0F0-55F4-4D6E-995E-CB15E9553249}](https://github.com/user-attachments/assets/4e22e895-c037-43ba-9ec4-de9b7406b489)

### Deliverable 5
![{480001E9-FCEF-4184-92D7-461F13B03F10}](https://github.com/user-attachments/assets/5bc38f13-c550-400c-b405-becb7532866b)

### Deliverable 6
![{908CE297-4076-4383-9ED6-E3A8C5977D42}](https://github.com/user-attachments/assets/0f0f9f18-45b3-4fb2-b165-2bb1cc1fc0b7)

### Deliverable 7



