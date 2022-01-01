# Description


# Objective


# Tools


# Walkthrough

Enumeration

[winPEAS](https://github.com/carlospolop/PEASS-ng/tree/master/winPEAS)

Vulnerabilities

System

Network
* `net view /domain`

User info
* `net user /domain`
* `net user username`

Credentials
* `cmdkey /list`

Network

Files


Connections
* evil-winrm -u username -p password -i 10.10.10.179                                                           //username&password
* impacket-psexec domain.com/username@10.10.10.179 -hashes aad3b435b51404eeaad3b435b51404ee:823452073d75b9d1cf70ebdf86c7f98e  //username&hash
* impacket-wmiexec domain.com/username:password@10.10.10.179


Reconnnaissance
* bloodhound -u username -p password -d domain.com -ns 10.10.10.179 -c All
* impacket-secretsdump 'domain/username:password@10.10.10.179'
* ldapsearch -x -h 10.10.10.179 -p 389 -D 'username' -w 'password' -b "dc=domain,dc=com" -s sub 
