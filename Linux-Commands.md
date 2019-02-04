# Important Linux Commands

## cat

cat concatenates and prints files

`cat requirements.txt`

## ls

ls lists files in a directory

`ls -l myapp`

## tail

tail displays the last part of a file

`tail -f /var/log/messages`

## curl

curl transfers a URL. Use this command to test an application's endpoint or connectivity to an upstream service endpoint. curl can be useful for determining if your application can reach another service, such as a database, or checking if your service is healthy.

`curl -I -s google.com/file.zip`

## jq

jq is a fantastic command-line JSON processor

`cat file.json | jq`

## grep

grep searches file patterns.

`cat requirements.txt | grep gcc`

## ps

ps shows process status

`ps -ef`

## env

env allows you to set or print the environment variable

`env`

## top

top displays and updates sorted process information

`top`

## netstat

netstat shows the network status

`netstat -pantu`

 ## lsof

lsof lists the open files associated with your application

`lsof`

## df

df (display free disk space) to troubleshoot disk space issues

`df -h`

retrieve more detailed information about which files use the disk space in a directory

`du -sh`

`du -sh /var/log`


## id

id command to return the user identity

`id`

## chmod

When you run your application binary for the first time on your host, you may receive the error message "permission denied." As seen in the example for ls, you can check the permissions of your application binary.

`chmod +x test.sh`

## nslookup

dig (DNS lookup utility) or nslookup (query Internet name servers) to figure out why the application can't seem to resolve the domainname

`nslookup google.com`

## dig

`dig google.com`

## sestatus

SELinux provides least-privilege access to processes running on the host, preventing potentially malicious processes from accessing important files on the system

`sestatus`

## history

It shows the history of commands you have issued since the start of the session

`history`

## apt-get

update the package repository

`sudo apt-get update`

install new packages

`sudo apt-get install htop`

upgrade all the existing packages

`sudo apt-get install upgrade`

