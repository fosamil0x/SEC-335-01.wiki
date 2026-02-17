# Activity 6.1 Password Cracking - Linux
## Technical Portion
* This activity used johntheripper and hashcat to crack hashed and salted passwords from the Bios server in our environment. It also involved leveraging /etc/passwd and /etc/shadow to discover users and their hashed passwords.
### Nslookup and Nmap
* How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash? Some lines don't even have a hash.
* The format of the shadow file, with emphasis on username, algorithm, salt and hash.  
* The use of unshadow
* Cracking with john
* Cracking with hashcat
* Make sure to understand how the algorithm within the shadow file relates with the flags you may need to pass to the program. Find a good reference that relates the code in the shadow file ($ or other) to the algorithm. Link to that.