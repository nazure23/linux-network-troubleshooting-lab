# Linux  Network and Service Investigation Lab

## Objectives

The purpose of this lab is to 
investigate the network
configuration and active 
services on an Ubuntu Linux
system. I used Linux
networking commands to 
identify the system's IP
configuration, routing
information, DNS settings,
connectivity, listening
ports, and running services.

## Environment

- Operating System: Ubuntu
26.04 LTS
- Virtualization: Oracle
VirtualBox
- User: naz
- Network Interface: enp0s3
-IP Address: 10.0.2. 15/24
-Default Gateway: 10.0.2.2

## Commands Used

- 'pwd - Displays the current working directory.
- 'uname -a' -  Displays Linux kernel and system
information.
- 'cat /etc/os-release' -Displays
operating system information.
- 'whoami' - Displays the 
current logged in user.
-'id' - Displays the users's
UID, GID, and group
memberships.
- 'ip addr' - Displays network interfaces and IP addresses.
- 'ip route' - Displays the system routing table.

- 'ping -c 4 8.8.8.8' - Tests
network connectivity to an 
external IP address.
- 'ping -c 4 google.com' -
Tests network connectivity 
and DNS name resolution.
- 'resolvectl status' -
Displays DNS configuration
and DNS servers.
- 'ss -tuln' - Displays 
Listening TCP and UDP ports
- 'sudo ss tulpn' - Displays
listening ports and the 
processes using them.
- 'systemctl status ssh' -
Displays the status of the
SSH service.

## Findings

- The Ubuntu VM was assigned
the IPv4 address 10.0.2.15/24
on interface enp0s3.
- The default gateway was
10.0.2.2.
- External connectivity was
confirmed by successfully 
pinging 8.8.8.8.
- DNS resolution was
confirmed by successfully 
pinging google.com.
- DNS servers included
8.8.8.8 and 8.8.4.4.
- SSH was running and
listening on TCP port 22.

## Skills Demonstrated

- Linux command-line
navigation
- Network interface
identification 
-IP addressing and routing 
analysis 
-Network connectivity 
testing
-DNS troubleshooting and
verification
- TCP/UDP port investigation
-Linux service and process
investigation
- SSH service verification
