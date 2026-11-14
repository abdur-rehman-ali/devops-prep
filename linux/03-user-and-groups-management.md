# Users and Groups Management

- sudo
- useradd
- passwd
- userdel
- groupadd
- gpasswd -a, -M
- groupdel
- su

examples
- sudo useradd user1
- sudo userdel user1
- cat /etc/passwd # list all users
- sudo passwd user1
- sudo groupadd group1
- sudo gpasswd -a user1 group1
- sudo gpasswd -M user1, user1 group1
- cat /etc/group
