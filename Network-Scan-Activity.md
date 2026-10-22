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


_What ports were open?_


_What services were running on open ports?_


_What is the OS?_

_How many filtered ports were there?_


_How many closed ports were there?_

<img width="528" height="358" alt="Screenshot 2026-10-19 184157" src="https://github.com/user-attachments/assets/8857c28c-23bd-44e7-9ac4-df4d7a87e71f" />
_What is the IP?_


_What ports were open?_


_What services were running on open ports?_


_What is the OS?_

_How many filtered ports were there?_


_How many closed ports were there?_

<img width="540" height="302" alt="Screenshot 2026-10-19 184216" src="https://github.com/user-attachments/assets/d115eea6-3860-4339-88dd-fcc973ebd2e7" />
_What is the IP?_


_What ports were open?_


_What services were running on open ports?_


_What is the OS?_

_How many filtered ports were there?_


_How many closed ports were there?_



_Stop your wireshark capture and save it._
_Find a partner. Both of you should start a new service on the VM using Netcat._
_Open up an instance of Terminal with Root permissions._
_Then, run the command netcat -l -p 5555. This will start an instance of netcat in listening mode. If you wish, you can choose a port between 1025 and 65535._

_Leave this window open. If it’s closed, the program will stop running. Then, run an Intense Scan with UDP in Zenmap of your IP._
_Start a new Wireshark capture._
_Scan each other with an Intense Scan with UDP profile. Note: Only let the service scan run for about 15 mins. Then cancel. A full UDP scan in our environment took an hour while no one else was running a scan… so don’t do that._

### _Deliverable 3:_
_What additional information could you find out about the services the hosts were running?_


_What port number do you see, and can anyone else in the class see it? Be sure to include screenshots._




Stop your Wireshark capture and save the file. 
Deliverable 4:
_Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?_


_Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?_


_If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators._


_Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?_

### _Deliverable 5: Research & Reflection_
_From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?_


_How does network scanning help both attackers and defenders? What does this tell you about regular security audits?_


_What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?_


_Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?_


_Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?_


_Turn in a link to this lab in your tech journal on Canvas as the deliverable._


