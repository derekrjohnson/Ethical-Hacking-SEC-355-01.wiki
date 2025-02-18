# Lab 5.1: Password-Guessing

### Deliverable 1
![{0FDD458E-EDA9-4E73-8C7B-651AC9C9D467}](https://github.com/user-attachments/assets/c2d68241-10d1-4d25-af8a-c696e753ef33)

### Deliverable 2
![image](https://github.com/user-attachments/assets/f3c2345a-e72a-44ab-b4e1-8f0c7b486a22)

### Deliverable 3
![image](https://github.com/user-attachments/assets/86d0376d-815c-4bdc-aceb-1e2539dc11b5)

### Deliverable 4
![image](https://github.com/user-attachments/assets/54da29f9-a31c-41fe-9cfb-cd1f5c10a49b)

### Deliverable 5 - http cracking
**Bilbo**
![image](https://github.com/user-attachments/assets/aa471f6c-44ed-4cc9-9bc1-cde6174932ef)

**Frodo**
![image](https://github.com/user-attachments/assets/8cccc242-11d2-49fb-a285-6b96ff704285)

**Samwise**
![image](https://github.com/user-attachments/assets/8621b65f-a4df-4108-8063-2f57f101dc30)

### Deliverable 6 - SSH cracking

### Deliverable 7 - Tech Journal
```
# NMAP scan for TCP ports 
nmap -sV 10.0.5.21

# CEWL
cewl http://10.0.5.21/bios/<target> | grep -E '^[A-Z][a-z]+$' > [output file]

# rsmangler
rsmangler -f <input file> -o <output file>

# hydra

# HTTP
hydra -l "<username>" -P "<password file>" http-post://<ip>/<page>

# SSH
hydra -l "<username>" -P "<password text file>" <IP> ssh
```

[rsmanflger_script.sh](https://github.com/derekrjohnson/Ethical-Hacking-SEC-355-01/blob/main/week-5/rsmangler_script.sh)

### Deliverable 8 - Reflection
It was very difficult getting a word list to use with hydra that was small enough to not crash my system. The process of making the wordlists and trying to crack the passwords were very repetitive. However, I did use a bash script to create my mangled wordlists in an automated fashion. SSH took to long and I did not have the time to get that deliverable.
