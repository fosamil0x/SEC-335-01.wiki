# Activity 3.1 - DNS Enumeration
## Technical Portion
* This activity used nmap and nslookup to gather dns information about various hosts. It combined basic recon with reverse lookups and scripting to quickly gather information about devices in a given network.
* My dns-resolver script is available in week3. I uploaded scripts via Git from my Kali VM to the Code section of this repo.
* (dns-resolver.sh)[https://github.com/fosamil0x/SEC-335-01/blob/main/week3/dns-resolver.sh] - This bash script takes a network ID and a dns server and looks up addresses within the network using the provided server address. This can be helpful for providing ethical hackers with addresses that often have access to a great deal of resources within a network. 
* <img width="680" height="376" alt="image" src="https://github.com/user-attachments/assets/0e94b268-612e-4776-bf46-86f007e355e3" />
This screenshot shows the NMAP command that I used for skipping host discovery, grepable output, only using port 53, and only showing open ports.
* <img width="684" height="302" alt="image" src="https://github.com/user-attachments/assets/3edb0e61-a481-4af0-b0a5-f7cf35558e31" />
The screenshot shows my nmap scan using -sL, -R for reverse lookup, and a combination of grep and awk to filter for IP’s with hostnames associated with them from the 10.0.5.0/24 network that I scanned.


## Reflection Portion
* This activity was a nice refresher on running commands in bash to gather information about various hosts in a network. It was also some basic scripting practice that helped me get back into the swing of things with bash. Additionally, it was a chance to learn more about reverse lookups and how they can be used to better understand a network of targets. 