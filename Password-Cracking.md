```
# Tool Usage Guide

This guide provides instructions on how to use some common cybersecurity tools. For each tool, we break down the command options and explain their functionalities.

---

## 1. CEWL (Custom Word List Generator)
CEWL is a ruby-based tool used to create custom wordlists by spidering a target website.

### Usage:
```bash
cewl <target_url> -w <wordlist_output_file>
```

**Options:**
- `<target_url>`: The website URL to crawl and generate words from.
- `-w <wordlist_output_file>`: Specify the output file where the wordlist will be saved.

---

## 2. RSMangler
RSMangler is a tool that modifies password lists with rules to generate new password variants for cracking.
rsmangler -f <wordlist> -x 12 -m 9 -l -s -e -i -p -u -a --output <output file>

### Usage:
```bash
rsmangler -f <input_file> -x <rule_file> -m <method> -l <length> -s <symbol_rule> -e <encoding_rule> -i <input_rule> -p <prefix> -u <suffix> -a <algorithm> --output <output_file>
```

**Options:**
- `-f <input_file>`: Input file containing the password list to be mangled.
- `-x <rule_file>`: A file containing the list of rules to apply to the input.
- `-m <method>`: Specify the mangling method to apply (e.g., 'basic', 'advanced').
- `-l <length>`: Set the minimum length of the generated passwords.
- `-s <symbol_rule>`: Add symbols to the generated passwords based on a rule.
- `-e <encoding_rule>`: Apply encoding transformations on the passwords.
- `-i <input_rule>`: Use an input transformation rule.
- `-p <prefix>`: Add a prefix to the generated passwords.
- `-u <suffix>`: Add a suffix to the generated passwords.
- `-a <algorithm>`: Specify the algorithm to use for the transformation (e.g., 'sha256').
- `--output <output_file>`: Specify the output file where mangled passwords will be saved.

---

## 3. DIRB (Directory Buster)
DIRB is a tool to brute-force directories and files on web servers.

### Usage:
```bash
dirb <target_url> <wordlist_file> -o <output_file>
```

**Options:**
- `<target_url>`: The website URL to scan.
- `<wordlist_file>`: A wordlist file to use for directory and file guessing.
- `-o <output_file>`: Specify the output file for the scan results.

---

## 4. Hydra (Password Cracker)
Hydra is a parallelized login cracker that supports numerous protocols to perform dictionary-based brute force attacks.

### Usage:
```bash
hydra -l <username> -p <password> -s <service_port> -f <target_url> <protocol>
```

**Options:**
- `-l <username>`: Specify the username for the login attempt.
- `-p <password>`: Specify the password for the login attempt.
- `-s <service_port>`: Specify the port of the service (useful for services not using default ports).
- `-f <target_url>`: The target URL or IP address to attack.
- `<protocol>`: The protocol to use for the attack (e.g., `http`, `ssh`, etc.).

---

## 5. John the Ripper (Password Cracker)
John the Ripper is a fast password cracker that can crack a variety of encrypted password hashes.

### Usage:
```bash
john --wordlist=<wordlist_file> <hash_file>
```

**Options:**
- `--wordlist=<wordlist_file>`: Specify the wordlist file containing possible password candidates.
- `<hash_file>`: The file containing the password hashes to crack.

---

## 6. Hashcat (Password Cracker)
Hashcat is a powerful password recovery tool that supports numerous hash algorithms.

### Usage:
```bash
hashcat -m <hash_mode> -a <attack_mode> <hash_file> <wordlist_file>
```

**Options:**
- `-m <hash_mode>`: Specify the hash mode (e.g., `0` for MD5, `1000` for NTLM).
- `-a <attack_mode>`: Specify the attack mode (e.g., `0` for a straight attack, `3` for a brute-force attack).
- `<hash_file>`: The file containing the hashes to crack.
- `<wordlist_file>`: The wordlist file used for the attack.
```
