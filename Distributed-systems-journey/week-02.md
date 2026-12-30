find ~/week2 -type d

find: search for files or directories
~/week2 : starting location for the search
-type: what type or item to find
d: Directory (folder)

## 2. First steps
### commands advanced
- mkdir: create directories
- mkdir -p: create parent directories when needed
- {}: create multiple directories
- find: search for files
- type d: search directory
- type f: search regular files
- name: search by name

- cp server.log  ~/week2/practice/backups
- ls -la ~/week2
- echo > server.log "Server started successfully"
- tree ~/week2/practice


### Build a mini server file system
- ln -s original_file shortcut_name

### Linux concepts
- Inode: identifies a filesystem object and stores its metadata and references to its data blocks.
- Hard link: another directory entry pointing to the same inode.
    - ln file1.txt file2.txt
- Symbolic link: a separate file containing a pathname that refers to another file or directory.
    - ln -s file1.txt file3.txt

### example

- touch file1.txt: Linux creates a file filename and an inode, an internal identifier that stores metadata and points to the file's data
- create a hard link: ln file1.txt file2.txt: both filenames point to the same inode, the same file data, reference the underlying file 
- create a symbolic link: ln -s file1.txt file3.txt: file3.txt stores a pathname reference to file1.txt, reference a pathname


## 3. Users and groups

- The admin user (root) is always 0 or in multipass 1000
- Linux saves user and groups information in plane text in /etc/ and "cat" first
    - /etc/passwd: user list
    - /etc/shadow: passwords 
    - /etc/group: group list 

- whoami: shows your current username
- id: shows your UID, GID and groups
- who: shows logged-in users
- groups: shows your groups
- getent passwd: list user account information
- getent group: list group information

- echo $HOME: to see the home directory
- cat /etc/group: file stores group information
### commands for user and groups
- sudo adduser user-name : create a new user
- sudo addgroup group-name: create a new group
- sudo deluser --remove-home user-name: remove user
- sudo groupdel group-del: remove group
- sudo usermod -aG group-name user-name: add user to a secondary group
- tail -n 3 /etc/group: read the last 3 groups
- sudo usermod -aG soporte,sudo carlos: assign carlos to a group and give him admin provileges


### change user
- su - user-name: change current user to another, exit to go back to the original
- sudo (command): execute command with root privileges.

### challenge: 
1. Check your current identity using id.
2. Create a group named desarrolladores (sudo groupadd desarrolladores).
3. Create a user named ana (sudo adduser ana — set an easy password and press Enter to skip the extra details).
4. Add ana to the desarrolladores group (sudo usermod -aG desarrolladores ana).
5. Verify that ana is in that group by running id ana.
6. Log in as ana using su - ana, verify with whoami, and log out with exit.
7. (Optional) Clean up: If you want to leave your VM clean when you are finished, delete ana and the desarrolladores group.





