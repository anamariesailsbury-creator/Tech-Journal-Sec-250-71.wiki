_Part 1 - Preparation _
_Start your Windows VM and change hostname: _
_Right click the Windows Start Menu and select system_
_Under About, click “Rename this PC.” Change the PC to be named Win01-(FIRSTNAME)._

_Reboot your computer to apply changes. After reboot, open PowerShell and run the “whoami” command_
_Deliverable 1: Take a snip of the output of the “whoami” command showing the properly renamed system name._
<img width="1920" height="1080" alt="Screenshot 2026-10-26 182657" src="https://github.com/user-attachments/assets/2bda604d-d778-4e50-8338-ece89e567d20" />
_Make sure Microsoft IIS is running, and can be reached on your Kali VM by browsing to the Windows IP address in your Kali browser._

_Part 2 - Download nmap and Inspect Firewall Rules_
_https://nmap.org/download.html - Download latest stable release for Windows on the host machine, & copy it into your Windows VM’s download directory. Ncat MUST be installed!_

_Remember to choose the install location as the downloads folder in the destination folder:_
_EX: C:\Users\outreach\Downloads\_


_Go through the install setup wizard for Npcap with default options, and finish the installation._
_Enter PowerShell and start ncat on port 8082 by entering:_
_ncat -l 8082 -k -v_
_IF PROMPTED, ALLOW BOTH PRIVATE AND PUBLIC ACCESS!_

_Inside the Windows search bar, search for and open Windows Defender Firewall with Advanced Security. _
_Deliverable 2: Navigate to Windows Defender Firewall -> Advanced Security and locate the TWO newly created ncat inbound rules. Provide snips of both._
<img width="1301" height="235" alt="Screenshot 2026-10-26 191921" src="https://github.com/user-attachments/assets/5903d5f6-85c5-4846-be18-252e23224e65" />


_From your Kali VM, attempt to ping your Windows VM:_
_Ping -c1 (Insert-Windows-VM-IP)_

_A Successful ping should result in the result shown in the screenshot above. If you see 100% packet loss, figure out why you may not be able to ping._
_Deliverable 3: SNIP a successful ping from Kali to Windows.  Once successful, describe what, if anything, you had to change to allow a successful ping. Why do you have to make that change?_
<img width="704" height="519" alt="Screenshot 2026-10-26 192038" src="https://github.com/user-attachments/assets/acb3e15c-f800-41d5-8003-f71de24b91f4" />

_Part 3 - Enabling and Reading Windows Firewall Logs_
_By default, Windows Firewall does not log allowed connections or dropped packets. We are going to enable these logs, generate traffic from our Kali box, and read the log file. _
_In Windows Defender with Advanced Security, navigate to properties. _

_Turning on Logging Option 1 - GUI: You will see three tabs: Domain profile, Private profile, and Public Profile. Do the following steps for all tabs:_
_Click Customize under the logging section_
_Set Log dropped packets to Yes_
_Set Log successful connections to Yes_
_Make note of the log file path (default: C:\Windows\System32\LogFiles\Firewall\pfirewall.log)_
_Click OK_

_Turning on Logging Option 2 - PowerShell: _
_Open Powershell as Administrator_
_Set-NetFirewallProfile -Profile Domain,Private,Public  -LogBlocked True -LogAllowed True -LogFileName “C:\Windows\System32\LogFiles\Firewall\pfirewall.log”  (Make sure if you have a different default log file you change the Log File Name above._
_Verify the settings applied: Get-NetFirewallProfile | select-Object Name, LogBlocked, LogAllowed, LogFileName _
_Deliverable 4: Take a screenshot of the results of the command above, showing that in all three domains, the Firewall will log dropped and successful connections._
<img width="1720" height="424" alt="Screenshot 2026-10-26 193747" src="https://github.com/user-attachments/assets/ba5d850c-a08c-4694-bb4d-f4387d18d65a" />

_Now we are going to generate some logs from our Kali Box and inspect our Windows Firewall logs._
_On your Kali VM:_
_Ping your Windows VM 3 times_
_nmap -p 80,443 <WINDOWS IP>  _
_On your Windows VM:_
_Open Powershell as an Administrator_
_Read the last 30 lines of your firewall log: Get-Content C:\Windows\System32\LogFiles\Firewall\pfirewall.log | Select-String "today's date in this format yyyy-mm-dd” | Select-Object -Last 40   _
_Deliverable 5: SNIP the output of your log file, highlight in one color the logs from your pings, highlight the nmap logs in another color. _
<img width="1455" height="976" alt="Screenshot 2026-10-26 194506" src="https://github.com/user-attachments/assets/4a4a791c-cfff-4eb8-80a4-b65b2bacfa82" />

_Deliverable 6: Investigate: Are there any connection attempts in your log file that got dropped? Inspect your firewall rules and see if you can figure out why or why not those connections were dropped. Describe the connection, the relevant rule, and what that means._



_Part 4 - Blocking HTTP through Windows Firewall_
_Create a new rule in Windows Defender Firewall with Advanced Security called “Blocky” with a description of your first and last name. This new rule should block all inbound HTTP Traffic for domain, private, and public._
_Deliverable 8: Snip the block firewall “blocky” rule._
<img width="1187" height="144" alt="Screenshot 2026-10-26 194902" src="https://github.com/user-attachments/assets/82960d22-e2b8-4303-9fb2-8d7398dfc0b8" />


On your Kali VM, test the connection to see if you can access your webpage. It should not work, proving the “blocky” rule is working. 
Deliverable 9: Find the Log entry for this failed connection.
<img width="1352" height="680" alt="Screenshot 2026-10-26 195553" src="https://github.com/user-attachments/assets/4c09d559-05ef-4c97-91e4-16e8ecd868bd" />


_Open Windows Internet Information Services (IIS) application, and in the “sites” folder, right click “Default Web Site” and select “Edit Bindings…”._

_Click on the port 80 binding for the website, and edit the connection to use port 8888 instead of port 80 for connections._
_On your Kali VM, try connecting to the site through port 8888._
_http://(WindowsIP)/(WebPageFileName):8888_
_Deliverable 10: Troubleshoot and reflect. If the connection does not work, explain why. Think about what the firewall currently knows about port 8888. Describe what change you made to fix it, and explain why that fix was necessary. _
    I had to make a new rule that allowed port 8888.

_Successfully connect to the website using the new port on the Kali VM._
_Deliverable 11: Find the entry for the successful connection in your Windows Firewall Logs. _
<img width="1208" height="186" alt="Screenshot 2026-10-26 202308" src="https://github.com/user-attachments/assets/442e1e65-c27b-4276-99ba-944ccf0515ed" />


_Please go back and delete your custom rules. Turn off your VM when you are done._
