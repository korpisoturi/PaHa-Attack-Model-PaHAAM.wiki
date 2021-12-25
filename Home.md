Editing PaHa's attack manual
# Introduction
This attack manual has been made mainly for HTB boxes. Bases on numerous online writeups and other stuff available on the Internet. 

First part's structure follows my cyber tactics research attack model. The second part is about common hacking skills and techniques. The last part contains other interesting information and single technological related tricks.

Syntax and terminology
IP can be presented 10.10.10.179, $IP, [IP]
Common username: testaaja, user

PaHa

# Cyber attack phases & tactics

## Preparation
The objective of the preparation is to set the administrative framework for the operation.

Team

Infrastructure

Tools


## Deployment
The objective of the deployment is to set the technical framework for the operation.

Connection to the target

Software development environment

Testing environment

## Reconnaissance
The objective of the reconnaissance is to provide the information needed to carry out the operation.

Open source intelligence (OSINT) 

Technical reconnaissance

## Penetration
The objective of the penetration is to gain a foothold for running commands on the target system. 

## Persistence
The objective of the persistence is to ensure the survival of the foothold in the target system and to improve its functionality

## Movement
The objective of the movement is to make it possible to influence the target component. 

Network
Users

## Firing
The objective of the firing is to affect the target component as desired. 

Files
Process
Network

## After attack
The objective after the attack an be either:
* retreat
* maintain silent persistence
* take over the target
* change of frontal responsibility

## Reporting
The objective of the reporting is to document the operation and provide the needed information for stakeholders.

# Hacker techniques

## Web enumeration and exploit

[88 Kerberos](Kerberos-(88,-749))

[389 LDAP](LDAP-(389,-636,-3268,-3269))

[445 SMB](SMB-(139,-445))

## Host enumeration

[Windows enumeration](Windows-enumeration)

Linux enumeration

## Brute force and password spraying

Brute force

Password spraying

## Web services fuzzing and exploit

Directories

Subdomains

Other

## Tokens and cookies

## Injections

## File transfer

[File transfer](File-transfer)

## Reverse shell

## Pivoting

## Port forwarding

## Buffer overflow

## Decrypting

### Password and hash cracking

### Decoding

## Evasion and obfuscation

## Forensics

## Reverse engineering

