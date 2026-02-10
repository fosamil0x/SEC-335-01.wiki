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
* Cewl was pretty simple to use. Basically it scrapes content from a website and allows you to store it in a text file. I ran the following commands to scrape each of the pages.
<img width="532" height="126" alt="image" src="https://github.com/user-attachments/assets/43a99ace-8060-44e2-bba1-dbe50f5901af" />

* Then I kept only the capitalized words (proper nouns and beginnings of sentences, which I removed manually) using the following command here:
<img width="556" height="74" alt="image" src="https://github.com/user-attachments/assets/b9e66818-930d-4393-87dc-f0e37252bc5d" />

* I then manually got each of the lists down to about 5 words. With those trimmed lists, I was able to use rsmangler to generate random possible passwords based on the content from the websites. The screenshot below shows those commands:
<img width="806" height="27" alt="image" src="https://github.com/user-attachments/assets/6daed9c3-7b1b-47f0-9e05-8d1a6309f24b" />

* That command has lots of flags, but basically it creates passwords between 9-12 characters, adding numbers, including special characters, and adding years. The only problem is that for some reason the -y flag wasn't working. I ended up doing it without -y and that worked, so you may have to try it both ways.

### Hydra
* There were 2 different login types that we were able to get using Hyrda: SSH and the website login. The commands below show how I was able to get both of the login types
<img width="699" height="75" alt="image" src="https://github.com/user-attachments/assets/0625a38b-8e4a-4096-8701-bb347e3c4269" />

<img width="610" height="101" alt="image" src="https://github.com/user-attachments/assets/1b2c104f-aac6-44fb-af2e-57523f3b2cdd" />

* I found the 10.0.5.21/admin page using a command called dirb. I ran `dirb http://10.0.5.21 -r` to find hidden pages, which returned the admin page. I then tested the SSH connections and web logins with the passwords found by Hydra to gain initial access. 

### Technical Issues
* Flags may not work as expected. Be sure to try different things (adding flags, removing flags, etc) if errors occur or you aren't getting the expected results.
* Login names for SSH may not be the same as HTTP. Be aware that you may need to keep track of multiple user accounts based on what service you're using. 
* SSH may stop working after a few attempts. Be patient and give it time for the connection to establish again without errors, then keep working.

## Reflection Portion
* Are your own passwords guessable? **I would say no; I use phrases with upper and lowercase, numbers, symbols, and other content that makes them difficult to guess.**
* Are they repeated over multiple systems and services? **No, I use unique passwords for each of my devices and accounts.**
* Are they included in lists such as rockyou? **No, they are more complicated than that.**
* How can you improve your password tradecraft? **Changing your password every 6 months and using a combination of upper and lowercase, numbers, symbols, and other content can make them difficult to guess or brute force.**
* What are you doing right? **I would say that using complex passwords is something I'm good about and highly recommend to others.**


## Password Screenshots
### HTTP
<img width="398" height="192" alt="image" src="https://github.com/user-attachments/assets/fe7aa97e-e3be-4c31-ab8f-80e8b18842e2" />

<img width="396" height="112" alt="image" src="https://github.com/user-attachments/assets/dbef9699-17a9-4c8a-8129-f19f4f55230f" />

<img width="399" height="178" alt="image" src="https://github.com/user-attachments/assets/87f987ec-cda4-4511-be10-71b3d129cc10" />

### SSH
<img width="578" height="239" alt="image" src="https://github.com/user-attachments/assets/9411b09f-990b-458a-8257-02e95af0bcb1" />

<img width="623" height="470" alt="image" src="https://github.com/user-attachments/assets/52a01b6d-0c07-48ec-a5fb-2857d01db961" />

<img width="629" height="362" alt="image" src="https://github.com/user-attachments/assets/dc2b83e0-4511-4a0f-809f-9a19ca6031b8" />
