Setup:
Before beginning your Nmap scans, start a WireShark capture and filter for your IP address.

Nmap - Instructions:
Start ZenMap, then target 10.0.17.1-254 with a ping scan (beneath the Profile tab).

Click “scan”. You should get a list of devices that are responding to the ping.
Stop your wireshark capture and save it.
Next, choose a target range that includes 3 of the hosts that were up and scan. Make sure to choose a range that includes the one with the most open ports.

Select Quick scan plus under profile. Be sure to note the commands being used for NMap in the command window.
Copy the command in the below, then break down what the options are. To find the options, select the Profile tab at the top of the screen, then Edit. Look through all the tabs to see all the options.

Deliverable 1: Below, create a table with the options and descriptions of what they do.
Start a new Wireshark capture
Launch the scan.
Deliverable 2: Fill out the following questions with screenshots for all of the hosts you scanned (should be three total).
What is the IP?
What ports were open?
What services were running on open ports?
What is the OS?
How many filtered ports were there?
How many closed ports were there?
Stop your wireshark capture and save it.
Find a partner. Both of you should start a new service on the VM using Netcat.
Open up an instance of Terminal with Root permissions.
Then, run the command netcat -l -p 5555. This will start an instance of netcat in listening mode. If you wish, you can choose a port between 1025 and 65535.

Leave this window open. If it’s closed, the program will stop running. Then, run an Intense Scan with UDP in Zenmap of your IP.
Start a new Wireshark capture.
Scan each other with an Intense Scan with UDP profile. Note: Only let the service scan run for about 15 mins. Then cancel. A full UDP scan in our environment took an hour while no one else was running a scan… so don’t do that.

Deliverable 3: 
What additional information could you find out about the services the hosts were running? 
What port number do you see, and can anyone else in the class see it? Be sure to include screenshots.
Stop your Wireshark capture and save the file. 
Deliverable 4:
Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?
Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?
If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.
Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?

Deliverable 5: Research & Reflection
From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?
How does network scanning help both attackers and defenders? What does this tell you about regular security audits?
What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?
Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?
Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?
Turn in a link to this lab in your tech journal on Canvas as the deliverable.
