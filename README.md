# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system

## OUTPUT:
<img width="1354" height="699" alt="image_01_page_1" src="https://github.com/user-attachments/assets/b27d0d68-f385-445e-8190-2e5585f44ab4" />

Invoke msfconsole:
## OUTPUT:
<img width="1354" height="550" alt="image_02_page_1" src="https://github.com/user-attachments/assets/2ab22244-c0aa-4034-8249-13ae33fc5406" />

Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.
<img width="1354" height="652" alt="image_03_page_1" src="https://github.com/user-attachments/assets/ee125208-46c5-454e-9a0c-10eafbc7a518" />

Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:

<img width="1354" height="400" alt="image_04_page_2" src="https://github.com/user-attachments/assets/294e6ec3-29b2-4ae8-a110-488850871c30" />

### step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.


scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:
![img](img/image5.png)
## OUTPUT:
![img](img/image7.png)



The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
## OUTPUT:
![img](img/image8.png)
![img](img/image9.png)




## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:
![img](img/image10.png)

Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:
![img](img/image11.png)


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:
![img](img/image12.png)




Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:
![img](img/image13.png)


After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:
![img](img/image14.png)




set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:
![img](img/image15.png)

## RESULT:
The Metasploit framework for reconnaissance is  examined successfully


<!-- 
parrot:
ifconfig
msfconsole
?
nmap -sT <metasploitable2 ip> -p1-1000
exit
sudo systemctl start postgresql
sudo systemctl status postgresql
sudo msfdb init
msfconsole
db_status
db_nmap -sV <metasploitable2 ip>

new terminal:
cd /usr/share/metasploit-framework/modules/auxiliary
ls -l

In old terminal:
search name:Microsoft type:exploit
search iis_auth_bypass
info auxiliary/admin/http/iis_auth_bypass
db_nmap -sV -sC -p 3306 <METASPLOITABLE_IP>
search type:auxiliary mysql
use auxiliary/scanner/mysql/mysql_version
show options
set RHOSTS <METASPLOITABLE_IP>
run
back
search auxiliary mysql_login
use auxiliary/scanner/mysql/mysql_login
show options
set PASS_FILE /usr/share/wordlists/rockyou.txt
set RHOSTS 192.168.20.132
set BLANK_PASSWORDS true
set VERBOSE no

new terminal:
sudo apt update
sudo apt install wordlists
cd /usr/share/wordlists
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz

old terminal:
run
-->











