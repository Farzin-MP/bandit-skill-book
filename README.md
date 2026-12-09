# bandit-skill-book
Skill Book
Cybersecurity
-> Essential things learned from overthewire.org

To log into secure shell (SSH)
1) using password
ssh user@host -p port
2) using key saved in your device
ssh user@host -p port -i keyfile

To copy something from a secure ssh use scp
scp -P port user@host:/remote/path /local/path

File navigation
ls -> lists the contents in the current directory
ls -a -> lists hidden files / folders
ls -l -> lists contents in long formats
ls -la -> lists hidden contents in long format

pwd - prints current working directory

To open filename starting with '-':
cat ./-filename / foldername
- To change directory for '-': cd ./-filename

- To open filename with spaces
cat "file space" or cat file\ space

- For both spaces and dashes eg: -hey dude-:
cat ./"-hey dude-"

- To check file type: file filename
- To check all file types in a directory: file ./*

-> find / -name filename: searches the entire system (/ -> entire system) for a file by name, / means start from root so it searches everywhere
-> find . -user username -> searches the current directory for files owned by a specific user.
-> find . -size +103c -> searches the current directory for files larger than 100 bytes
find . -size 103c -> searches for files exactly 103 bytes

more -> minimize for visibility
less -> opens file contents but lets you scroll up and down

File Permissions

3 types of users: owner, group, others
3 types of permissions: read, write and execute

when you ls -l
- rwx r-x r--
owner: read write and execute
group: read and execute
others: only read

chmod numbers
r -> 4
w -> 2
x -> 1

eg 7 -> 4+2+1 -> read write and execute
5 -> 4+1 -> read and execute
0 -> no permissions

chmod +x file -> adds execute permission to all three owner group and others
if you want to add only for owner or group or others take first letter and

chmod g+x (adds execute for group)
chmod 777 file -> all 3 permission for all 3 users
chmod 123 -> execute only for owner, write for group, write and execute for others

special permission (setuid)
Setuid -> Its a binary program that runs with the permission of the file's owner
consider: farzee as a setuid in some user
to open it using (for others) farzin needs to set up a setuid
to execute commands for others using farzin's setuid they can simply just

./farzee command
-> this runs the command as run by farzin as farzee is farzin's setuid stored in someones folder the setuid must exist

Text Processing

grep "word" file -> finds a word in file
grep -r "word" . -> searches recursively in all files
grep -i "word" file -> case insensitive
grep -v "word" file -> shows lines that dont match
grep -n "word" file # show line numbers
grep -c "word" file # count matching lines
cat file | grep "word" -> pipe into grep

sort file -> alphabetical sort
sort -r file -> reverse order
sort -n file -> numerical sort
sort -u file -> removes unique duplicates
sort file | uniq -u (always sort before uniq)

strings file -> find readable strings in binary files
strings file | grep "something u want to find" -> combine with grep

cut - extract columns
cut -d ' ' -f 1 file -> gets first column
cut -d ':' -f 1 /etc/passwd -> gets username from passwd
cut -d ' ' -f 1,3 file -> gets columns 1 and 3

tr 'a-z' 'A-Z' -> translates upper lowercase to uppercase
tr 'A-Z' 'a-z' -> upper to lower
tr 'A-Za-z' 'N-ZA-Mn-za-m' -> ROT13
tr -d '\n' -> deletes new lines
tr -d ' ' -> deletes spaces
echo "text" | tr 'a-z' 'A-Z' - pipe into tr

wc -l file count lines
wc -w file count words
wc -c file count characters

encoding / decoding (base 64)

To check base64 values from data.txt
eg: base64 data.txt

base64 file -> encodes a file into base 64 text (ie binary -> readable text)
base64 -d file -> decodes base 64 back to original
xxd file -> shows a file as hexadecimal dump (raw bytes -> hex)
xxd -r file -> reverses a hexdump back to binary

Compression of files

gzip -d file -> decompresses gzip file
bzip2 -d file -> decompresses bzip2 file
tar -xvf file -> extracts a tar archive

eg: if compress decompress a bzip2 file data.bin do
mv data.bin data.bz2
then bzip2 -d data.bz2
and do ls or file data.bz2

Networking

nc (netcat)

nc hostname port -> connect to a port as client
nc -l port - listen on a port waiting for connections
echo "data" | nc hostname port -> sends text to a host on port
nc hostname port < file.txt -> sends file's contents to a host on a port
nc hostname port > output.txt -> connect and save whatever you receive to a file

nmap -> is the industry standard for network discovery it tells you
-> which hosts are up
-> what ports are open
-> what services are running
-> OS detection

nmap hostname -> command used to scan a specific computer or server to identify which ports are open
nmap -p port hostname -> scans a specific port
nmap -p 1-65535 hostname -> scans all ports
nmap -sV hostname -> detect service versions
nmap -A hostname -> aggressive scan (OS, version, scripts)
nmap localhost -> scan your own machine
nmap -sV localhost -> detect service versions including SSL

Other networking tools

curl url -> fetch a webpage
wget url -> download a file
ping hostname -> ping hostname checks if host is reachable
nslookup domain.com -> gets the IP address of a website
ping domain.com -> checks the ping of a website
ssh-keygen -> generate SSH key pair

Open SSL/TLS connections
openssl s_client -connect host:port -> connection using ssl/tls

Processes and background

-> command & -> runs a command in the background so you get your terminal back immediately
-> jobs - shows all the background processes running currently
-> kill %1 -> kills/stop background job number 1

Brute force method (simply)

In bandit 24->25
we have to send the password of the level 24 and any 4 digit number b/w 0 and 9999 separated by a space as a key for a response so we made a script
i.e The shell script was
#!/bin/bash

for i in $(seq 0 9999);
do
echo "password $i" >> file.txt
done

then send it using nc in port 30002
i.e
nc localhost < file.txt nc localhost 30002 < file.txt

$0 # current shell name

Extras

1) Cron jobs -> runs scripts automatically its a good habit to check the cron jobs for scheduled tasks
usually located in
-> /etc/cron.d -> system cron jobs
-> /etc/crontab -> main system crontab
-> /var/spool/cron/crontabs
To see our cron jobs: crontab -l
To see others cron jobs: crontab -u user -l

* * * * *
minute (0-59)
hour (0-23)
day of month (1-31)
month (1-12)
day of the week (0-6) sunday 0 or 7

User-name    command to be executed
17 * * * * root         command (cron.hourly)
25 6 * * * root         command (cron.daily)
47 6 * * 7   root         command (cron.weekly)
52 6 1 * * root         command (cron.monthly)

-> cron.monthly is executed at 6:52 AM at first of every month
-> cron.weekly is executed at 6:47 every sunday
-> cron.daily is executed at 6:25 AM every day
-> cron.hourly is executed at 17th minute of every hour

Git
To clone a repository
git clone ssh://user@host:port/path

git log -> shows the full commit history (shows hashes)
git log --oneline -> same as above but online
git show <hash> -> shows exactly what changed in a specific commit you paste the commit from git log
git branch -a -> lists all branches both local and remote
git switch <branch> -> switches to a different branch
git tag -> lists all tags in a repo
git show <tag> -> shows contents of a specific tag
git add -f file : stages a file for commiting. -f means force used when .gitignore is blocking the file
git commit -m "messages" -> saves a checkpoint with all staged files
git push : Uploads your local commits to remote repository

git config --global user.email "email" and
git config --global user.name "name"
-> Sets your identity for commits for all repos on your machine