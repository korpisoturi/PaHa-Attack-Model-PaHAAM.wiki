# Description
[DNS](https://www.cloudflare.com/learning/dns/what-is-dns/) is used to convert a hostname (such as www.example.com) into a computer-friendly IP address (such as 192.168.1.1).

tips. Your computers [host file](https://linuxize.com/post/how-to-edit-your-hosts-file/) (/etc/hosts in Linux) can be used to overrun DNS queries. 

# Objective
The main objective is to identify possible subdomain names from the target system. This can be done for example with zone transfer, where attacker takes a copy from the target system DNS database. 

DNS Enumeration is the process of locating all the DNS servers and their corresponding records for an organization.

# Tools
[DNS Enumeration: Top DNS Recon Tools and Techniques](https://securitytrails.com/blog/dns-enumeration)

[dig and commands](https://phoenixnap.com/kb/linux-dig-command-examples)

[nmap dns enumeration](https://nmap.org/nsedoc/scripts/dns-nsec-enum.html)

# Walkthrough
dig @10.10.10.179 domain.com
dig -x 10.10.10.179 @domain.com

dig axfr @10.10.10.10 domain.com   //zone transfer

dig domain.com -t NS +short 	   //Get nameservers
dig domain.com -t MX +short 	   //Get MX for mail servers
dig domain.com -t TXT +short 	   //Get TXT for DKIM, SPD and other useful