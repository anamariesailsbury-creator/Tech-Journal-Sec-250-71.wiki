_Instructions:_
_Part 1: OpenVPN Installation and Initial Setup _
_Both Students complete this part and Part 2 in their own VM. One student will be the server and the other will be the client, but you should run through the steps together since you will need both configurations and setups in your tech journal._
_Install [OpenVPN](https://swupdate.openvpn.org/community/releases/openvpn-install-2.4.10-I601-Win10.exe) v 2.4.10 (Right click on the installer and run as administrator)_
_Accept defaults until the Choose Components screen. Make sure the following are checked:_
_OpenVPN Service_
_TAP Virtual Ethernet Adapter_
_OpenVPN GUI_
_Complete the installation. When prompted to install the TAP-Windows driver, click Install._
_We are going to rename the TAP adapter to prevent confusion later: _
_Open Network Connections: press Win + R OR search for run. Use run to open ncpa.cpl_
_Find the new TAP-Windows Adapter that was just installed_
_Right-Click the adapter and select “Rename”_
_Name your adapter following this convention:_
_Server: Firstname-VPN_Server_
_Client: Firstname-VPN_Client_
_Take note of your IP address for later_
_Deliverable 1: Take a screenshot of both renamed TAP adapters similar to the one below_
<img width="595" height="228" alt="Screenshot 2026-11-03 190132" src="https://github.com/user-attachments/assets/73aef202-4a39-4bdd-bcd5-4c7dbc94094e" />
<img width="493" height="336" alt="Screenshot 2026-11-02 183737" src="https://github.com/user-attachments/assets/4e8a46f8-8ced-4516-9312-85473468748f" />


_Part 2: Key Generation and Distribution_
_OpenVPN has a static key mode that uses one symmetric key for both encryption and authentication. Both partner machines need to have a copy of this key. _
_Server: Open a command prompt as an administrator_
_Navigate to the OpenVPN Folder: cd “C:\Program Files\OpenVPN\bin”_
_Generate the Static Key: openvpn --genkey --secret “C:\Program Files\OpenVPN\config\key.txt”_
_Figure out a way to send your key to the client machine, using any available SECURE method._
_It’s super important that it is secure. Think about it- if you share your symmetric key over an insecure channel and it is intercepted, your VPN tunnel is compromised and essentially useless (HINT: SCP or some other secure file transfer protocol. When installing SSH make sure to start it via powershell)._
_Deliverable 2: Take a screenshot of the identical keys in both the server's notepad and the client’s notepad._
<img width="345" height="480" alt="Screenshot 2026-11-03 190222" src="https://github.com/user-attachments/assets/0b534107-e3b5-4fd1-b52f-ad676baf3361" />
<img width="895" height="840" alt="Screenshot 2026-11-02 184941" src="https://github.com/user-attachments/assets/7323ecd7-de26-4a2e-8d03-4e5eb608a2d5" />


_Part 3: Configuration and Tunnel Setup_
_We will be using the private IP space of 10.0.0.0/8 for our VPN tunnel. Coordinate with your partner to pick a random value for X between 0 and 255 to use as a subnet for your connection. _
_Deliverable 3: Screenshots of both the server and the client VPN config files_
<img width="518" height="550" alt="Screenshot 2026-11-03 190313" src="https://github.com/user-attachments/assets/996756d6-28f0-4a1d-b807-b7bd85e362fc" />


_Server: The server must start the VPN tunnel first and then the client will connect to it. _
_Right-click on the OpenVPN icon in the Notification Area, select “connect”_
_If there is no OpenVPN icon, run OpenVPN GUI from the OpenVPN Menu._

_Client: Right-Click the OpenVPN GUI icon in the Notification Area, select “connect”_
_Both systems should show a green icon and display the tunnel IP in the connection notification. _
_Open the command prompt window. Run ipconfig  and find the interface for your new VPN IP address. _
_Deliverable 4: Screenshots of both VPN’s Ethernet adapter names, IPv4 addresses, subnet mask & gateway from the CLI_




_Ping each other’s VPN IP address (10.X.X.X) to verify connectivity via the tunnel._
_Deliverable 5: Screenshots of both successful pings of each other’s VPN IPs via the command window CLI._





_Part 4: VPN Log Analysis_
_OpenVPN writes detailed logs that record every stage of the connection. We’re going to check them while the tunnel is active. _
_Right-click on the OpenVPN GUI icon and select View Log. This should open a text file. You can also open the log file directly from C:\Program Files\OpenVPN\log\ _
_You can also check the Windows Event Viewer: Press Win + R, type eventvwr.msc, navigate to Windows Logs, then Application and filter by source “Open VPN”_
_Deliverable 6: Using the logs from the locations above, answer the following questions, provide screenshot evidence from the logs for each question._

_What time did the VPN tunnel come up? Find the line that shows that the interface was assigned the tunnel IP._
        19:12:25

_Search for the phrase “Initialization Sequence Completed”. What does this show about the tunnel state?_
        The Initialization Sequence was Completed.

_Find the bytes sent and received when the client and server pinged each other (Hint: right click on the VPN in the status bar and click “show status” then look on the bottom left for Bytes in and out)._
        Server: 640 B in : 1340 B out.
        Client: 740 B in  640 B out


_Disconnect the VPN. Find the log entries from the disconnection. What is the last log entry before the process exits?_
    
<img width="906" height="61" alt="Screenshot 2026-11-09 185206" src="https://github.com/user-attachments/assets/395b8cf4-21c3-4784-9ce3-f973096915e8" />

_On one of the machines, create another key and change the config file to use that key. What error message appears in the log when you use the wrong key? Where in the handshake does the authentication fail?_
<img width="665" height="744" alt="Screenshot 2026-11-09 190713" src="https://github.com/user-attachments/assets/1f48cd4d-947a-4877-8dd6-eeb5b5d418c3" />



_Part 5: Other Windows Artifacts_
_There are other ways besides logs to see that we set up a VPN tunnel. For each of the Windows tools/locations below, run the associated command, screenshot the results, and reflect on what the results show._
_If you disconnected the VPNs in the last deliverable, reconnect and make sure the right key is back in the config file._
_Deliverable 7: For each of the Windows tools/locations below, run the associated command, screenshot the results, and reflect on what the results show._
_Routing Table: route print _
<img width="660" height="516" alt="Screenshot 2026-11-09 191808" src="https://github.com/user-attachments/assets/69d97d64-7a9e-44ed-9b38-9c4e23b996dc" />

_Network Interfaces: ipconfig /all _
<img width="618" height="619" alt="Screenshot 2026-11-09 191815" src="https://github.com/user-attachments/assets/27534528-ce4c-4a32-b786-82b1728ec18f" />

_Active Connections: netstat -an _
<img width="538" height="637" alt="Screenshot 2026-11-09 191819" src="https://github.com/user-attachments/assets/271b5bc3-3e02-4bde-9bcb-50174d20bf02" />

_Process Owner: netstat -b _
<img width="471" height="148" alt="Screenshot 2026-11-09 191823" src="https://github.com/user-attachments/assets/6d3e6004-0438-4317-9d03-50ce69a602c2" />

_Event Viewer: eventvwr.msc → Application _
<img width="644" height="324" alt="Screenshot 2026-11-09 191827" src="https://github.com/user-attachments/assets/e4c61e9b-6eb8-419b-80cf-15bff565078c" />

_Windows Firewall Log: WF → Monitoring → Logging _
<img width="637" height="366" alt="Screenshot 2026-11-09 191832" src="https://github.com/user-attachments/assets/e9581bc2-18fd-4470-87b2-4a757e1fda65" />


_Deliverable 8: Do some research on what this same process would be like with asymmetric encryption. How much more difficult would it be? What would some benefits be?_
    Having an asymmetric key would make the VPN more secure but it would make it harder to connect servers. Making two different keys and having to share on of them adds some difficulty to it.