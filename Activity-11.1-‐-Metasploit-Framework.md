# Activity 11.1 - Metasploit Framework
## Technical Portion
### Metasploit
* This lab relied on the use of Metasploit, a tool used for exploiting vulnerable hosts. I used it to find exploits, set instructions, and execute exploits.

<img width="700" height="471" alt="image" src="https://github.com/user-attachments/assets/1ab9117a-d0a8-4547-8848-3b99b0d7037e" />

* The screenshot above shows that I used `find` to grab an exploit that targets phpmyadmin. I focused on phpmyadmin because I knew it exists and is exploitable. 

<img width="681" height="382" alt="image" src="https://github.com/user-attachments/assets/77de4ed8-715b-4b03-80a4-61c78c3fca05" />

* The screenshot above shows the default options from the exploit I'm using.

<img width="689" height="387" alt="image" src="https://github.com/user-attachments/assets/5dbb9e2e-78f9-4fa1-af71-9e62d2e3116d" />

* The screenshot above shows the settings I used. I invoked those commands using `set` and then the option I wanted and the setting I wanted. 

<img width="682" height="655" alt="image" src="https://github.com/user-attachments/assets/77af0488-bfb3-48a0-8e96-a7e5e2bf5778" />

* The screenshot above shows me invoking the exploit. I then used `shell`, `python -c 'import pty; pty.spawn("/bin/bash")', and `su` to invoke shells and gain access to root. 

## Reflection
* Metasploit seems to be a valuable and useful tool for exploiting devices. In under an hour, I was able to use it to crack into 2 different boxes. It seems to speed up a lot of the work that we've done previously in the class. I am excited to try to implement this in the final, but I recognize that I may need to pivot to other tools.