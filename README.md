# Linux-basic-Assignment
1. pwd
Purpose: Displays the current working directory.
2. ls
Purpose: Lists files and directories in the current directory.
3. cd
Purpose: Changes the current directory.
4. mkdir
Purpose: Creates a new directory.
5. rm -rf
Purpose: Removes files or directories recursively and forcefully.
6. ps -ef
Purpose: Displays all running processes in the system.
7. top
Purpose: Shows real-time system processes and resource usage (CPU, memory).
8. df -h
Purpose: Shows disk space usage in human-readable format.
9. history
Purpose: Displays previously executed commands.
10. uptime
Purpose: Shows how long the system has been running.

SECTION 2 – Linux Commands
1. Create a directory called project-files
-> mkdir project-files
2. Navigate into the project-files directory
-> cd project-files
3. Create a file called notes.txt using vi
-> vi notes.txt
4. Display the contents of notes.txt
-> cat notes.txt
5. Copy notes.txt to backup.txt
-> cp notes.txt backup.txt
6. Show the first 100 lines of a file called logs.txt
-> head -n 100 logs.txt
7. Show the last 100 lines of logs.txt
-> tail -n 100 logs.txt
8. Check the disk storage usage of the server
-> df -h
9. Check the running processes in the system
-> ps -ef
10. Delete a file called temp.txt
-> rm temp.txt

SECTION 3 – Concept Questions
1. Difference between > and >>
> : Overwrites the file content.
>> : Appends content to the end of the file.
Example:
echo "Hello" > file.txt
echo "World" >> file.txt

2. Purpose of kill -9
kill -9 forcefully terminates a running process using its process ID (PID).
Example:
kill -9 1234

3. Difference between rm and rmdir
rm : Removes files or directories (even non-empty with -r).
rmdir : Removes only empty directories.
Example:
rm file.txt
rmdir folder

4. Information provided by netstat -tulpn
This command shows:
Active network connections
Listening ports
Process ID and program name using the ports.
Example:
netstat -tulpn

5. Purpose of ping
ping checks network connectivity between your system and another server.
Example:
ping google.com

SECTION 4 – Scenario Based Questions
1. Check the current working directory
pwd
2. Create a directory called devops inside the home directory
mkdir ~/devops
3. Check which process is using high CPU
top
4. Check whether the server can connect to google.com
ping google.com
5. View the last 50 lines of application.log
tail -n 50 application.log
