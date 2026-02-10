# Activity 5.1 - Password Guessing
## Technical Portion
* This activity used nmap and nslookup to gather dns information a hosts, reconn to gather user information, cewl and rsmangler to generate possible passwords, and Hydra to bruteforce entry.
### Nslookup and Nmap
* Nslookup was how I gathered hostname information for my target. I provided the address I wanted and the dns server to lookup with, and it returned the hostname of the device.
<img width="384" height="64" alt="image" src="https://github.com/user-attachments/assets/332e6ebb-1d6d-4f23-823f-a984af039efd" />

* The device had port 80 open with an apache server open, which means that there should be a website on that IP aswell. I found this information with Nmap. It also shows that port 22 is open, which is great for attempting SSH later.
<img width="624" height="388" alt="image" src="https://github.com/user-attachments/assets/679753bb-e864-45d9-8d98-ea5c198d04cb" />

### Reconn
* The address did end up having a website, which had a "staff" directory. This gave us a few potential users to try to access, including bilbo, samwise, frodo, and pippin (perrigrin). 

### Cewl and Rsmangler

## Reflection Portion
* 