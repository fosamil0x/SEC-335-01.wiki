# Activity 10.1 Linux - Permission Vulnerabilities
## Technical Portion
### Finding files based on SUID permissions

<img width="453" height="652" alt="image" src="https://github.com/user-attachments/assets/06b79e3a-6656-4f50-9ca8-dc9aa3352add" />

The screenshot above shows the command and output that I used for finding files with certain SUID permissions. The command is `find /path -perm -u=s -type f 2>/dev/null`. 

### Finding world writable files
<img width="381" height="102" alt="image" src="https://github.com/user-attachments/assets/bf26df42-034a-4d12-a9fe-afb9d27c69fb" />

The screenshot above shows the command and output that I used for finding files that anyone has write access to. The command is `find /path -type f -writable`.