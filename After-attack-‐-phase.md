# Description 
At this phase, the attacker perform post-attack actions depending on the assigned task.

# Objective
The objective of this phase is to either maintain a quiet foothold, leave the network and destroy the evidence, completely shut the defender out of the target or hand over the environment to another operator.

# Activity
Follow-up actions depend on the given task. In the guidelines, they are divided into four areas:
### V1: Withdrawal
Covering one's tracks and possibly misleading defender
### V2: "Hiding"
Maintain persistence with a silent remote connection. The functionality of the remote connection is verified at least monthly.
### V3: Object takeover
Shut the defender out of the services completely. Hardening the taken over target and use it for our own purposes.
### V4: Change of frontline responsibility
For example, a captured drone is handed over to the pilot for control.
# Processes
* Situational awareness
* Command process

# Tools
* remote management software

# Risks for defender
* loose of evidence (log files)

# Controls for defender
* separated and protected log management
* configuration management
* least privileges policy
* device hardening
* antivirus software
* CSOC