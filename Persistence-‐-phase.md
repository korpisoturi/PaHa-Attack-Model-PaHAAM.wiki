# Description 
At this phase, attacker achieves and ensures persistence in the target network.

# Objective
The objective of this phase is ensure the persistence of the footing despite the actions of the defender.

# Activity
The attacker secures a foothold and develops its functionality and reduces the probability of getting caught
* improving the functionality of the received command channel (technical)
* building credential-based access, building different user accounts and remote connections
* takeover of existing user accounts
* creating new user accounts
* installing remote management software or malware
* embedding command channels inside allowed protocols (dns, https)
* disabling protection

# Processes
* Situational awareness
* Command process

# Tools
* remote management software, SSH, RDP
* reverse shells, c2 channels
* Cobalt Strike

# Risks for defender
* malware, remote management software
* account takeover

# Controls for defender
* configuration management
* least privileges policy
* device hardening
* antivirus software
* CSOC