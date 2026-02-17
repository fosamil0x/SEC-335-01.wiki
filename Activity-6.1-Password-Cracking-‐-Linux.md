# Activity 6.1 Password Cracking - Linux
## Technical Portion
* This activity used johntheripper and hashcat to crack hashed and salted passwords from the Bios server in our environment. It also involved leveraging /etc/passwd and /etc/shadow to discover users and their hashed passwords.

### Hashed Passwords
* Hashed passwords are an encrypted and more secure way for devices to store passwords. In many modern linux devices, hashed passwords are stored in /etc/shadow rather than /etc/passwd. /etc/shadow is only available to root, which means you need access to root in order to read /etc/shadow. For example, we worked on the Bios device again this week using one of the accounts we cracked last week (peregrin.took) because it had sudo privileges. After becoming root, I was able to copy the last few lines of /etc/passwd and /etc/shadow to my attacker VM for further testing. 
<img width="625" height="126" alt="image" src="https://github.com/user-attachments/assets/56268aa4-5ffb-460c-9d90-38101d2b3c6f" />

### /etc/shadow Format
* /etc/shadow can look a bit confusing, but thankfully it does follow an order for how things are hashed/stored. For example, in the screenshot above with the output of /etc/shadow, it has a line for galadriel, which is one of the users. It then has a : as a delimiter, then $6. This 6 means that it is using SHA512, which is helpful information for cracking the password later. It then says $rounds=1000, which is more information about the algorithm used. The next set of characters is the salt, which is added and then hashed with the password for improved encryption. Following the salt is the salted hashed version of the password. 

### Using unshadow
* Unshadow is a tool that combines information from an /etc/passwd and /etc/shadow file to feed into another tool called John the Ripper (JTR). JTR can be used for cracking the passwords from the unshadowed file. 
<img width="668" height="187" alt="image" src="https://github.com/user-attachments/assets/e4a9b9f1-4b5c-4adc-97df-0858c2ef3b96" />

### John the Ripper
* Cracking with john (simply called john in the command line) is slow but effective. You can provide a word list or just let it run indefinitely, but a wordlist is likely to help your process. I initially was running without wordlists, but after roughly 6 hours and 0 cracked passwords, I decided to stop running that and try again with rockyou.txt. Although I currently only have 2 of the 3 passwords, it is definitely more progress than previously. 
<img width="818" height="363" alt="image" src="https://github.com/user-attachments/assets/b13c7491-c63d-4dd0-a81b-bcc0adfdd1e6" />

### Using hashcat
* Cracking with hashcat can be a more focused approach than JTR, but I am currently using it the same way as JTR. The only difference is that the command to execute it is more complicated and it includes an output file. 
<img width="1009" height="703" alt="image" src="https://github.com/user-attachments/assets/6e9d33ed-bbfb-422b-925c-0030328d7981" />

### Reference for /etc/shadow
* There are tons of resources for how /etc/shadow works, but this is one that I found useful [here](https://www.cyberciti.biz/faq/understanding-etcshadow-file/)

## Reflection Portion
* This lab made me think a bit about what secure passwords look like and why it's important to use them. Thankfully I already do that, but it becomes clear why it's so important when it only takes a couple hours to have pretty much full access to a user's account on a vulnerable machine. That being said, it can be a slow and grueling process when trying to crack passwords. It's important to be patient and let things run properly before closing them and trying something different too early. 