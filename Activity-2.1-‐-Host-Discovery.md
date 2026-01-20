# Activity 2.1 - Host Discovery
## Technical Portion
* All of my work is documented in week2. I uploaded scripts via Git from my Kali VM to the Code section of this repo.
* ipUp.bash - This script uses ping to find active addresses within a provided prefix. It has some error checking, but it also outputs the active IP's into sweep.txt
* fping -aq -g 10.0.5.1 10.0.5.50 >> sweep2.txt - This command is simalar to ipUp, but it uses fping instead. I had to run this as root in order to write to the directory I was in. 
* ipUpNmap.bash - Similar to the last two scripts, this shows active addresses within a provided range (from x.x.x.1 - x.x.x.50). 

## Reflection Portion
* I had a few issues with this activity. I haven't written scripts in a while, so it took me some time to remember some of the basics. This meant I made multiple syntax errors like not closing parenthesis, not capitalizing consistently, and missing symbols. 