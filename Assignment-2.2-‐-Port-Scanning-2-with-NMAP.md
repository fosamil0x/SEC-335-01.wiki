# Port Scanning 2 with NMAP
### NMAP Flags
This lab heavily relied on the use of nmap. I was able to experiment with several flags. This tech journal is to serve as a reference to quickly view relevant flags.
* -p - Port, for specifiying one port, multiple ports, or a range of ports. Ex. -p 123 or -p 123,125,168 or -p 100-150.
* -sV - serviceVersion tries to find what version of a service is running on a given port
* -A - enables OS Detection, version detection, script scanning, and traceroute for that scan
* -sC - script scanning against host(s)
* --traceroute - traces a path from host to host ! Requires two dashes --traceroute
* Below is an example of everything put together:
<img width="620" height="607" alt="image" src="https://github.com/user-attachments/assets/c54ac79b-2398-4233-b1b5-0f8c91d4b677" />

### Reflection
This lab served as a brief reminder of what NMAP can do. It was able to show me lots of information about different hosts and ports with minimal prior knowledge of the tool. It's clear that NMAP can act as a quick reconnaissance tool when an ethical hacker may want to learn more about what they have open to the public.