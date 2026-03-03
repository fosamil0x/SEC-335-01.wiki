# Activity 8.1 - Weevely
## Technical Portion
* This lab involved setting up and using Weevely, a tool for remote code execution. There was some documentation that I found very helpful, which I will provide below:
### Setting Up and Getting Started with Weevely
* [Setup Guide](https://medium.com/@hackmyth24/fixing-weevely-on-kali-linux-python-3-13-complete-guide-d3c76ddd476d) | This guide proved to be really helpful in setting up Weevely and getting things ready. The only thing worth noting is that Step 6 does not mention generating a password or php file. At step 6, check out the guide below.
* [Github Getting Started Page](https://github.com/epinna/weevely3/wiki/Getting-Started) | This page was helpful once you get to step 6 because it explained how to actually use the tool, not just setting it up. After generating the PHP file, use FTP, SCP, or another file copying tool to move your script over to the target. Then continue with the rest of the [Setup Guide](https://medium.com/@hackmyth24/fixing-weevely-on-kali-linux-python-3-13-complete-guide-d3c76ddd476d) to make it so that you can run weevely-fixed from any directory on your box. 
### Why use Weevely?
* Thankfully there is a really simple reason for using Weevely as opposed to a regular webshell; Weevely encrypts your content from the shell. For example, check out the webshell TCP stream below.
<img width="668" height="453" alt="image" src="https://github.com/user-attachments/assets/c577303f-e119-4e64-9d76-0ed3b1d1856a" />

* That shows everything that we are looking for, which is great for us but bad if we want to remain hidden. Meanwhile, here's a TCP stream from Weevely.
<img width="456" height="174" alt="image" src="https://github.com/user-attachments/assets/267f639a-b790-4cda-9484-471931085f73" />

* The returned content is encoded, making it much harder to detect what we are doing. This is a preferred approach for that reason.
