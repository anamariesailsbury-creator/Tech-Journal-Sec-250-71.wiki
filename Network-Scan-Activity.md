_Setup:_
_Before beginning your Nmap scans, start a WireShark capture and filter for your IP address._

_Nmap - Instructions:_
_Start ZenMap, then target 10.0.17.1-254 with a ping scan (beneath the Profile tab)._

_Click “scan”. You should get a list of devices that are responding to the ping._
_Stop your wireshark capture and save it._
_Next, choose a target range that includes 3 of the hosts that were up and scan. Make sure to choose a range that includes the one with the most open ports._

_Select Quick scan plus under profile. Be sure to note the commands being used for NMap in the command window._
_Copy the command in the below, then break down what the options are. To find the options, select the Profile tab at the top of the screen, then Edit. Look through all the tabs to see all the options._

_Deliverable 1: Below, create a table with the options and descriptions of what they do._
<img width="474" height="38" alt="Screenshot 2026-10-19 183619" src="https://github.com/user-attachments/assets/d3f40918-9ebb-4c18-9564-63a5b68e2a6c" />



| Options | What they do |
| --- | --- |
| nmap | Network scanning/port scanner |
| -sV | Opensource network scanning |
| -T4 | Timing Template Agressive |
| -O | OS Detection |
| -F | Command flag |
| --version-light | Version |
| 10.0.17.46-48 | Ip address to scan |


_Start a new Wireshark capture_
_Launch the scan._

_## Deliverable 2: Fill out the following questions with screenshots for all of the hosts you scanned (should be three total)._
<img width="526" height="292" alt="Screenshot 2026-10-19 184135" src="https://github.com/user-attachments/assets/e3d93baf-6dc6-4297-bb5e-8c977abc9e8b" />

_What is the IP?_
    10.0.17.2

_What ports were open?_
    53/tcp

_What services were running on open ports?_
    PowerDNS Recursor 4.8.7

_What is the OS?_
    Linux 5.14 -6.8

_How many filtered ports were there?_
    100

_How many closed ports were there?_
    99

<img width="528" height="358" alt="Screenshot 2026-10-19 184157" src="https://github.com/user-attachments/assets/8857c28c-23bd-44e7-9ac4-df4d7a87e71f" />

_What is the IP?_
    10.0.17.7

_What ports were open?_
    21/tcp
    22/tcp
    80/tcp
    139/tcp
    443/tcp
    445/tcp
    3306/tcp
    8080/tcp

_What services were running on open ports?_
    vsftpd 3.0.5
    OpenSSH 10.4p1 Debian 4
    Apache httpd 2.4.68
    Samba smbd 4
    MariaDB 10.3.23

_What is the OS?_
    MAC

_How many filtered ports were there?_
    100

_How many closed ports were there?_
    92

<img width="540" height="302" alt="Screenshot 2026-10-19 184216" src="https://github.com/user-attachments/assets/d115eea6-3860-4339-88dd-fcc973ebd2e7" />

_What is the IP?_
     10.0.17.8

_What ports were open?_
     None

_What services were running on open ports?_
     N/A

_What is the OS?_
     MAC

_How many filtered ports were there?_
     100

_How many closed ports were there?_
     100


_Stop your wireshark capture and save it._
_Find a partner. Both of you should start a new service on the VM using Netcat._
_Open up an instance of Terminal with Root permissions._
_Then, run the command netcat -l -p 5555. This will start an instance of netcat in listening mode. If you wish, you can choose a port between 1025 and 65535._

_Leave this window open. If it’s closed, the program will stop running. Then, run an Intense Scan with UDP in Zenmap of your IP._
_Start a new Wireshark capture._
_Scan each other with an Intense Scan with UDP profile. Note: Only let the service scan run for about 15 mins. Then cancel. A full UDP scan in our environment took an hour while no one else was running a scan… so don’t do that._

### _Deliverable 3:_
_What additional information could you find out about the services the hosts were running?_
    I could see what was up and what was being run by the hosts. I was also able to see when services were opened.

_What port number do you see, and can anyone else in the class see it? Be sure to include screenshots._
     I was able to see that port 53 was open.
<img width="608" height="542" alt="Screenshot 2026-10-19 183512" src="https://github.com/user-attachments/assets/043beae1-1ba9-4d4d-912f-05d6d2730457" />

Stop your Wireshark capture and save the file. 
Deliverable 4:
_Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?_
    I did see aa couple handshakes. If there is a handshake present I would guess that all the involved ports are open and if there isn't a handshake a port isn't open. It shows that there is a response when sending something.

_Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?_
    Yes, they are on port 10.0.17.8 and using protocol TCP.

_If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators._
    Seeing a bunch of TCP's is a sign of a scan and a bunch of connection attempts.

_Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?_
    If there is a lot of traffic it's louder and if there isn't much traffic it's quiet.
<img width="1920" height="1080" alt="Screenshot 2026-10-22 194943" src="https://github.com/user-attachments/assets/a050b363-781a-4803-b65e-d587265ab120" />

### _Deliverable 5: Research & Reflection_
_From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?_
      Having a bunch of ports open isn't good and should be kept closed unless in active use. There weren't a lot of filtered ports so things weren't properly protected by a firewall. 

_How does network scanning help both attackers and defenders? What does this tell you about regular security audits?_
     It's good for penetration testing. Scanning networks allows people to check if they have vulnerabilities  that can be taken advantage of.

_What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?_
     The quick scan just does a basic low level scan while the intense scan looks for more and goes deeper. A quick scan is fast and an intense scan takes much longer to complete. Quick scan is useful for checking if ports are open or not. An intense scan is more for penetration testing as it gets more info.

_Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?_
     They did not bring up some ports because of a firewall or something that stopped the packets from being retrieved.

_Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?_
     You could see information you don't have access to which is illegal.
