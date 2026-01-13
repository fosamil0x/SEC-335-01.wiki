# Passive Reconnaissance
* Reliant on Open-Source Intelligence (OSINT) and publicly available information
* No interaction with a target
* Goals of Reconnaissance as a whole include: Network Information (IPs, CIDR, Domains), Systems (Server Names/IPs), Web Applications, Security Tools (Firewalls, IDS/IPS, Endpoint Security), People (Leadership, Admins, Engineers, Developers, etc.), Partners (Vendors, Hosting Providers)
* Sources of Information for Passive Reconnaisance: Domain Registration, IP Address Registration, Google Dorking, Shodan

# Tools for Passive Reconnaissance 
* theHarvester - `sudo theHarvester -d <yourorganization> -b all`
* Netcraft - visit https://sitereport.netcraft.com/ and input a website to get details
* Metagoofil (doesn't work anymore) `sudo git clone https://github.com/opsdisk/metagoofil.git`, `sudo python3 metagoofil.py -h`, `sudo pip3 install google==2.0.1 --break-system-packages`, `sudo python3 metagoofil.py -d <yourorganization> -t pdf -l 10
-f metagoo_out/mydomainfiles.txt`
