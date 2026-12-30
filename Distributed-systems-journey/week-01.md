## 1. First steps
### install multipass
* install multipass : **brew install --cask multipass**
### create VM
* create my Virtual machine: **multipass launch 24.04 --name lab --cpus 2 --memory 4G --disk 20G**
* lab is the name, status is showed: **multipass list**
### start VM
* start lab: **multipass start lab**
### open Terminal
* open terminal in the VM: **multipass shell lab**
### stop VM
* stop virtual machine: **multipass stop lab**
### create a copy or snapshot, for the most stable VM version
* create a snapshot(save a safe state): **multipass snapshot lab --name clean-start**
### if the VM is broken
* if the Virtual Machine is broken(restores the VM): **multipass restore lab.clean-start**

## 2. Linux commands
### Create folder, file, add content, check, edit line
* create a folder: **mldir folder**
* create a file: **touch file**
* add content to file: **echo "" > file**
* add content to file second line: **echo >> file**
* check content to file: **cat file**
* edit line by new info: sed -i 's/old/new/' servers.txt

## 3. Linux more commands
### Copy file, rename file, add file to folder, delete folder, search word, find file
* copy a file: cp notes.txt copy.txt
* rename a file: mv copy.txt renamed.txt
* add a file to a new folder: mv file.txt archive/
* remove or delete a file: rm file.txt

* delete a folder if it is empty: rmdir folder/
* delete a folder with files: rm -r folder/

* search word: grep "linux" file.txte
* search word and show lines: grep -n "linux" file.txt
* search no upper/lowesc: grep -i "is" file.txt

* find files by extention: find ~ -name "*.txt"
* find files by keyword: find ~ -name "log*"

* show first x lines of a file: head -n 2 log.txt
* show last x lines of a file: tail -n 2 log.txt

## 4. Processes, disk and memory
### ps aux | head
* ps process status, a: all, u: user interface, x: all processes including without a controlling terminal
* check processes : ps aux
* pipeline send output  : | 
* and show first 10: head

* USER: who owns the process
* PID: process ID, unique #
* %CPU and %MEM: how much processor and memory it uses
* COMMAND: The program that's running   

* show how many processes you have: ps aux | wc -l
* find a specific files: ps aux | grep systemd 
* top (live view) load average, number of tasks, CPU and memory totals
    * M: sort by memory  P: sort by CPU, q to quit

### disk space
* df -h : df is disk free  -h human readable : full disk first thing SREs check
* free -h: availability memory, I gave 4GB so it should be 3.8

### Admin
* sudo apt update: admin rights

### Practice
1. Create a folder called week1 and go into it.
2. Create three files inside it: one.txt, two.txt, three.txt.
3. Put a different sentence in each one. Make sure only one of them contains the word linux.
4. Find out which file contains linux, without opening each one by hand.
5. Count how many processes are running on the machine.
6. Show how much free space is on the disk.
7. Show how much memory is available.
8. Copy one.txt to backup.txt, then rename it to one-backup.txt.
9. Find every .txt file in your home folder.
10. Delete one-backup.txt and confirm it's gone.

### solution
1. cd ~ && mkdir week1 && cd week1
2. touch one.txt two.txt three.txt
3. echo "linux is the base of servers" > one.txt
4. echo "networking is next" > two.txt
5. echo "processes have a PID" > three.txt
6. grep -l "linux" *.txt
7. ps aux | wc -l
8. df -h
9. free -h
10. cp one.txt backup.txt && mv backup.txt one-backup.txt
11. find ~ -name "*.txt"
12. rm one-backup.txt && ls

# Lecture Book
- commands: date, uptime, df, exit



* exit
* multipass stop lab
