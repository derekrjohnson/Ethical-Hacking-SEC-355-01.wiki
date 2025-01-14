### theHarvester
```
root@kali:~# theHarvester -h
Read proxies.yaml from /root/.theHarvester/proxies.yaml
*******************************************************************
*  _   _                                            _             *
* | |_| |__   ___    /\  /\__ _ _ ____   _____  ___| |_ ___ _ __  *
* | __|  _ \ / _ \  / /_/ / _` | '__\ \ / / _ \/ __| __/ _ \ '__| *
* | |_| | | |  __/ / __  / (_| | |   \ V /  __/\__ \ ||  __/ |    *
*  \__|_| |_|\___| \/ /_/ \__,_|_|    \_/ \___||___/\__\___|_|    *
*                                                                 *
* theHarvester 4.6.0                                              *
* Coded by Christian Martorella                                   *
* Edge-Security Research                                          *
* cmartorella@edge-security.com                                   *
*                                                                 *
*******************************************************************
usage: theHarvester [-h] -d DOMAIN [-l LIMIT] [-S START] [-p] [-s]
                    [--screenshot SCREENSHOT] [-v] [-e DNS_SERVER] [-t]
                    [-r [DNS_RESOLVE]] [-n] [-c] [-f FILENAME] [-b SOURCE]

theHarvester is used to gather open source intelligence (OSINT) on a company
or domain.

options:
  -h, --help            show this help message and exit
  -d DOMAIN, --domain DOMAIN
                        Company name or domain to search.
  -l LIMIT, --limit LIMIT
                        Limit the number of search results, default=500.
  -S START, --start START
                        Start with result number X, default=0.
  -p, --proxies         Use proxies for requests, enter proxies in
                        proxies.yaml.
  -s, --shodan          Use Shodan to query discovered hosts.
  --screenshot SCREENSHOT
                        Take screenshots of resolved domains specify output
                        directory: --screenshot output_directory
  -v, --virtual-host    Verify host name via DNS resolution and search for
                        virtual hosts.
  -e DNS_SERVER, --dns-server DNS_SERVER
                        DNS server to use for lookup.
  -t, --take-over       Check for takeovers.
  -r [DNS_RESOLVE], --dns-resolve [DNS_RESOLVE]
                        Perform DNS resolution on subdomains with a resolver
                        list or passed in resolvers, default False.
  -n, --dns-lookup      Enable DNS server lookup, default False.
  -c, --dns-brute       Perform a DNS brute force on the domain.
  -f FILENAME, --filename FILENAME
                        Save the results to an XML and JSON file.
  -b SOURCE, --source SOURCE
                        anubis, baidu, bevigil, binaryedge, bing, bingapi,
                        bufferoverun, brave, censys, certspotter, criminalip,
                        crtsh, dnsdumpster, duckduckgo, fullhunt, github-code,
                        hackertarget, hunter, hunterhow, intelx, netlas,
                        onyphe, otx, pentesttools, projectdiscovery, rapiddns,
                        rocketreach, securityTrails, sitedossier,
                        subdomaincenter, subdomainfinderc99, threatminer,
                        tomba, urlscan, virustotal, yahoo, zoomeye
```
```
root@kali:~# theHarvester -d <domain> -l <limit of results> -b <source>
```
### Netcraft
Netcraft is a tool used to find subdomains of a given domain.
![image](https://github.com/user-attachments/assets/92a49acf-f0de-4b5b-a2b6-e6c5b60471e8)

### Metagoofil
```
Metagoofil Usage
Metagoofil will search a domain (-d) for public files of specified type (-t)
To keep it simple for our lab, we will limit to just the first 10 files found (-l)
1. If in /home/student/Desktop, make a directory to store files
a. ~$ mkdir metagoo_out
2. Then run a command like the following (but change to a domain you are testing):
a. ~$ sudo metagoofil -d champlain.edu -t pdf -l 10 -f
metagoo_out/mydomainfiles.txt
3. Time to do some scripting.
a. Create a file called download.bash
b. It will have the following content:
#! /bin/bash
input = “/home...<Your full location to this file>.../metagoo_out/mydomainfiles.txt”
counter=0
while read -r line
do
curl “${line}” -o “/home...<Your full location to this folder>.../${counter}.pdf”
let counter++
done < “${input}”
This should download the list of files to your metagoo_out folder. If it does not, try =>
--user-agent “Mozilla/5.0” with curl
```
### Google dorking 
[Google Dorcking Guide](https://www.stationx.net/google-dorks-cheat-sheet/)