# Activity 8.2 - Reverse Shells
## Technical Portion
* This lab involved using a few different linux boxes to open a reverse shell from the target to my attacker box. This is an interesting approach that takes advantage of the fact that outgoing firewall rules are often more permissive than incoming firewall rules. 
### General Steps
* The general process was relatively simple, but you could get lost in the weeds if you wanted to figure out many ways to run things. On my attacker box, I opened a netcat (nc) session and then I invoked a command on a webshell to connect to my nc session. The screenshot below shows what this looked like in real time.
<img width="703" height="466" alt="image" src="https://github.com/user-attachments/assets/be31dcb3-aa24-470e-899a-3fd761970115" />

* The webshell was one method, but this could also be done with Python, PHP, or many other ways. A list of options and commands can be found [here](https://github.com/nicholasaleks/reverse-shells?tab=readme-ov-file). 

* I also was able to do this using a Windows 10 box, but this did involve disabling Windows Defender. This can be done by opening Windows Security and shutting off everything in both the Virus & Threat Protection and Firewall & Network Protection sections. 
<img width="932" height="765" alt="image" src="https://github.com/user-attachments/assets/76139230-280e-4069-af12-828c26535f4c" />


## Reflection Portion
* This lab was a little confusing at first because I wasn't sure what boxes should be connected and in what order. I ended up working with Rune to figure out exactly what we were looking for and what order we should be doing things in. Additionally, I was able to find some helpful resources online for reverse shell commands, specifically for python, which can be found [here](https://github.com/nicholasaleks/reverse-shells?tab=readme-ov-file#python).