# Writeup for Whiterabbit - HackTheBox

## Initial Scanning


First, I scan the IP address with nmap. The IP address exposes two SSH services (ports 22 and 2222) and a web server, which I access via the browser. However, I get redirected to whiterabbit.htb, so I add this name to my hosts file.

![Nmap scan result](./screenshots/nmap-scan-whiterabbit.png)

I add the following entry to my hosts file to resolve whiterabbit.htb:

![Hosts file entry](./screenshots/hosts-file-whiterabbit.png)


I reload the page and see the following website:

![White Rabbit Website](./screenshots/whiterabbit-website.png)

## Web Enumeration

Next, I examine the source code of the website. There are no obvious paths to follow, so I enumerate the site with ffuf and some wordlists from SecLists.

![ffuf scan on whiterabbit.htb](./screenshots/ffuf-scan-whiterabbit.png)


Unfortunately, this yields no results. As a last resort, I try ffuf with different virtual host names. The first attempt gives too many false positives. In the second attempt, I filter all responses with a word count of 1.

![alt text](./screenshots/ffuf-vhost-scan-whiterabbit.png)

## Discovering New Hosts


This time, I succeed. I add the new hostname status.whiterabbit.htb to my hosts file:

![Hosts file entry for status.whiterabbit.htb](./screenshots/hosts-file-status-whiterabbit.png)

It turns out to be a website monitoring tool called Kuma. I can't find any default credentials, and a login with a simple SQL injection (`or 1=1 -- -`) doesn't work. Also, I can't really confirm that a login in the form of a POST request leaves the browser. Maybe I'll come back to this later.

With the new hostname, I try to enumerate more folders. Again, I have to adjust the filter in the second attempt.

![ffuf scan on status.whiterabbit.htb](./screenshots/ffuf-scan-status-whiterabbit.png)

## Further Enumeration

More results are returned, but all folders show a "Page not Found" page, except for one folder that can only be accessed via Basic Authentication.

![alt text](./screenshots/basic-auth-whiterabbit.png)

I'm starting to doubt if I'm on the right track. I can research some vulnerabilities for the Uptime Kuma service, but they require an authenticated session. I try many tools: dirb, dirbuster, gobuster, ffuf, and wfuzz, using almost all available wordlists in the current Kali distribution. Nothing reveals new paths. So, I look at the source code of the Kuma service and notice it references several JavaScript files.

![alt text](./screenshots/javascript-whiterabbit.png)

## Analyzing JavaScript Files

I check these files as well. It takes a lot of time because some are large, but I finally discover new paths.

![alt text](./screenshots/pathes-whiterabbit.png)

I use these as a basis for ffuf to search for more subpaths. After trying various wordlists, I finally get a result.

![alt text](./screenshots/scan-pathes-whiterabbit.png)

## Discovering Services

Accessing the path /status/temp gives the following:

![alt text](./screenshots/status-temp-path-whiterabbit.png)

Okay, so there are more services on the machine, as the http://whiterabbit.htb website already suggested. n8n and Gophish both require logins. I can't find any relevant CVEs to help here. Since these are well-known services, I assume their web interfaces are well protected against the OWASP TOP 10. So, I focus on the WikiJs service. The following TODO entry suggests it's still worth investigating the website further.

![alt text](./screenshots/todo-whiterabbit.png)

## Analyzing GoPhish Webhooks

Reading the section on GoPhish webhooks makes it clear that the GoPhish service sends a web request to the n8n service, which is processed and used to perform certain database manipulations. I can see this from the posted request example and the n8n task definition.

![alt text](./screenshots/n8n-task-whiterabbit.png)
![alt text](./screenshots/image.png)

I'm able to transfer the posted task definition to an n8n test account. 

![alt text](./screenshots/n8n-overview-whiterabbit.png)

From this, I can see how the database is manipulated.

![alt text](./screenshots/db-manipulation-whiterabbit.png)

## SQL Injection Discovery

It quickly becomes clear that the email field from the JSON body is used as a parameter for an SQL query. I also see the possibility of an SQL injection if I can control the email field. However, the n8n service checks the authenticity and integrity of the web request using an HMAC signature.

![alt text](./screenshots/hmac-sig-whiterabbit.png)
![alt text](./screenshots/hmac-sig-whiterabbit-1.png)
![alt text](./screenshots/hmac-sig-whiterabbit-2.png)

## HMAC Verification

An HMAC is calculated over the HTTP request body and compared with an HMAC sent via an HTTP header. With a Python script, I can verify that the secret for the HMAC signature is indeed the one being used.

![alt text](./screenshots/check-sig-whiterabbit.png)

Okay, so I can control the email field. Knowing that an SQLi is possible and that errors in the query are returned as HTTP responses, I try an error-based SQL injection with sqlmap. I just need to write a small script that updates the HMAC signature before each request.

![alt text](./screenshots/sqlmap-hook-whiterabbit.png)

## Exploiting SQL Injection

And here we go!

![alt text](./screenshots/sqlmap-whiterabbit.png)

TADA!! The SQL injection is successful and reveals the databases used on the system. While browsing further, I discover something interesting.

![alt text](./screenshots/db-enum-whiterabbit.png)

## Discovering Backups

Apparently, executed console commands are written to a database. The entries reveal that restic is used as a backup service. It seems the associated password was written to a file. I try to connect to the service.

![alt text](./screenshots/backup-service-whiterabbit.png)

It works! A backup of the SSH configuration for user bob was created. I try to download it.

![alt text](./screenshots/backup-whiterabbit.png)

The content is an encrypted ZIP file, and I don't know the password. 

![alt text](./screenshots/encrypted-zip-whiterabbit.png)

So, I try to extract the hash of the password and crack it with a wordlist attack using the rockyou wordlist, which is preinstalled in Kali.

![alt text](./screenshots/crack-password-whiterabbit.png)

## Cracking the ZIP Password

Luckily, it works! I have the private SSH key for user bob, and the configuration tells me to use port 2222. Unfortunately, I can't find user.txt in the home directory. 

![alt text](./screenshots/ssh-access-whiterabbit.png)

So, I have to keep searching. I try several unsuccessful enumerations to see if I can escalate my privileges—until I come across sudo -l.

![alt text](./screenshots/sudo-whiterabbit.png)

User bob can run restic as root without a password. I immediately think of creating a backup of the /root/ directory and uploading it to a repository I control.

## Privilege Escalation with restic

First, I follow the tutorial https://linuxconfig.org/how-install-and-configure-a-restic-restserver-on-linux to set up a repository on my host. 

![alt text](./screenshots/restic-whiterabbit.png)

Then, I create a backup as user bob and upload it to my repository. 

![alt text](./screenshots/create-backup-whiterabbit.png)

Downloaded locally, I get the private SSH key for user morpheus. I intuitively connect via SSH on the default port.
![alt text](./screenshots/create-backup-whiterabbit-1.png)
![alt text](./screenshots/ssh-whiterabbit.png)

## User Flag and Further Privilege Escalation

And I get the user flag.

![alt text](./screenshots/userflag-whiterabbit.png)

Now it's time to escalate privileges. Again, standard enumerations yield nothing. sudo -l doesn't work either, since I don't know the password for user morpheus. Then I remember seeing a log entry in the database showing that a password generator was used to change the password for user neo.

![alt text](./screenshots/db-entry-whiterabbit.png)

I extract the program to my host and first examine it with strings.

![alt text](./screenshots/strings-whiterabbit.png)

## Analyzing the Password Generator

I immediately notice the keywords gettimeofday and srand. This suggests a PRNG is used to generate a random string, probably seeded with a timestamp. I decompile the program with Ghidra, and my suspicion is confirmed.

![alt text](./screenshots/decompile-whiterabbit.png)
![alt text](./screenshots/decompile-1-whiterabbit.png)

Fortunately, the database log entry also contains a timestamp, telling me roughly when the application was run. This means I can write my own program that generates a random string using the same logic, but instead of the current timestamp, I use the one from the database. I'll probably have to adjust the seconds a few times, since the log entry time may not match the exact execution time. But I'll start with the timestamp from the database, which I first convert to seconds since 01.01.1990 using an online tool.

![alt text](./screenshots/timestamp-whiterabbit.png)

I also realize I need to choose between UTC and local time. I start with UTC. The password generator also uses milliseconds in the calculation, which I don't know, so I have to try all possibilities from 0 to 1000, generating 1000 different passwords and making the brute-force attack a bit longer. The code looks like this.

![alt text](./screenshots/code-whiterabbit.png)

After generating the password list, I transfer it to the compromised machine and write a small script to try logging in as user neo with each password.

![alt text](./screenshots/script-whiterabbit.png)

## Root Access

I run the script successfully. 

![alt text](./screenshots/script-executed-whiterabbit.png)

I switch to user neo and, not really knowing why, I try sudo su first...

![alt text](./screenshots/root-flag-whiterabbit.png)
