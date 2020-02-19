# Target Setup
* -Set to Host only
* -Target 2: startx to start GUI, start all additional services

# Some Commands
* Nmap --script=auth TARGET
* -Shows open ports, services
* Nmap -sC TARGET
* -Shows ssh-hostkey, SQL info, target info
* Nmap --script=vuln TARGET
* -Shows some basic vulnerabilities on target