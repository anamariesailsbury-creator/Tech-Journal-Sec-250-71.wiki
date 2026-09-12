# Part one
(Instructions from the lab worksheet are in italics)


_**Instructions:**_
_Enabling Windows Firewall Logs_
	_In order to see all of the activity from the actions we are taking, we need to enable Windows Firewall logs._
_Open “Windows Defender Firewall with Advanced Security” by searching for it in the Windows search bar. Open as administrator._
_Right click on the top most item in the left pain (Windows Defender Firewall with Advanced Security) and select properties. On each profile (Domain, Private, and Public), select “Customize” to configure the logging. Use the following settings:_
_Log dropped packets: Yes_
_Log  successful connections: Yes_
_The rest of the settings can remain. It may be helpful to note where these logs are stored._

I did not need further instruction for this part.

_Enabling Windows IIS_
_You will enable Windows IIS through Windows features, as well as create and access hosted webpages._
_Open “Windows Control Panel” by searching for it in the windows search bar. Click either “programs” or “programs and features,” then, “Turn Windows features on or off,” where you can enable IIS. _
_If you are getting hung up by a never ending “searching for required files”, use the following commands as administrator in cmd._

I had to ask for help on where to find the place to enable ISS

_Start up a browser and enter localhost in the URL. You should get the generic splash page for Windows Internet Information Service (IIS). If you ever want to test changes, then use this as a quick spot check._
_In order to make sure we know which computers and web servers you are dealing with, create a personal page. _
_Copy the following into notepad:_
_<html>_
_<body bgcolor="33bb77">_
_This is FirstName Lastname’s web page … sweet!_
_</body>_
_</html>_
__Save it to “C:\inetpub\wwwroot” as “web1.html” __
__If it says access denied, add permissions on the wwwroot folder (Pro Tip: This is access control in action!) 🡪 Right-click on folder, Properties, add your user if not there, and give full permission for that user. #SharingIsCaring__

I needed help with saving my website. I need further clarification on the intructions because I didn't understand the last bit.

_Test it out by entering localhost/web1.html. You should see your web page._
_Now check connectivity to neighbor’s pages by browsing for http://TheirActualIPaddressHere/web1.html._

_Deliverable 1: Enter and see if you get their page. _
_(Take a Snip of a successful connection)_ featured below.
_If you don’t, troubleshoot a bit & figure out what might be the main suspects._

<img width="1920" height="1080" alt="Screenshot 2026-09-07 185416" src="https://github.com/user-attachments/assets/1f77a8d1-c031-4ab4-a67e-976c4b35f0f4" />

_Network Access Control_
_You will use a firewall to get some experience and gain some understanding of the concepts by blocking some hosts and services._
_Open Windows Firewall Advanced Security_
_First, you need to disable a pre-defined rule set up to allow all traffic in for IIS. Look at the firewall rules. Find the one labelled World Wide Web Services (HTTP Traffic-IN) and disable it._
_Create a new inbound rule to block the use of port 80 and 443 on your system._
_Select “New rule,” “port” enter port 80 and 443, “block the connection,” block for domain, private, and public, then name the rule “HTTP” before clicking finish._

I had a couple clarifying questions for this bit. I just wanted to double check I was doing everything correct. 

_deliverable 2: Attempt to connect to a neighbor’s website page again. This time, the port 80 rule should block it.  _
_(Take a Snip of an unsuccessful connection)_ shown below.

<img width="1920" height="1080" alt="Screenshot 2026-09-07 190200" src="https://github.com/user-attachments/assets/f2203159-01fb-427d-808b-2f9253e65851" />

_Remove your firewall rule, and re-enable the Predefined HTTP rule._
_Make sure your web traffic works again._
_Common Troubleshoot Suspects: check permissions, check file type, check rules, check firewall, check services, check IP addresses, check syntax. _


_File Level Access Control_
_Do this part in groups. All computers should create access rights for other group members._
_On the Windows 10 virtual machine, create users: _
_Create a user for yourself_
_Create a user for neighbor1_
_Create a user for neighbor2_
_Now create a folder under C:\ called “CyberTest”_
     I needed help with this step because I forgot where C:\ was.
_For that folder, set the names and permissions as given below:_
_Neighbor1 (use name) read only_
_Neighbor 2 (use name) read and write_
      I also needed help with this, because the first time I forgot to specifically deny access to one of them.
_Create a document named “SuperSecretPasswordList.txt”, and save it in the folder._
 _In order for your neighbors to access the files, enable remote access._
_Neighbors should launch the Remote Desktop app._
_Enter the IP address of the Win10 VM._
_One neighbor should log in with the Neighbor1 account, and another should log in with the Neighbor2 account. Both accounts should then be used to attempt to edit the document _
_If you get “the connection was denied because the user account is not authorized” error when users try to remote desktop: On the center machine -> Control Panel -> System and Security -> Under System “Allow Remote Access” -> Add user account_

_Deliverable 3: Show the instructor that this worked. _
_Take a snip of the result when Neighbor 1 edits (or attempts to edit) the file. _   first image
_Take a snip of the result when Neighbor 2 edits (or attempts to edit) the file. _   the second two images

<img width="1920" height="1080" alt="Screenshot 2026-09-07 193658" src="https://github.com/user-attachments/assets/27cc8e9a-8aca-42de-8955-25c34e39c17b" />

<img width="1920" height="1080" alt="Screenshot 2026-09-07 194208" src="https://github.com/user-attachments/assets/1a6ea810-6a2f-420a-86b0-bf27aa60ea58" />
<img width="1920" height="1080" alt="Screenshot 2026-09-07 194237" src="https://github.com/user-attachments/assets/446cbf8c-acdc-44c1-8902-bbd6c2b0f1eb" />

_Deliverable 4: Answer the following questions based on your experience in this lab:_
_Why is it important to have multiple layers of access instead of relying on just one? Give a specific example from the lab._

    Because if you multiple layers of security you have extra padding. If one layer of your security is broken you'll still have another in between your data and the hacker. In the lab we made sure that multiple people couldn't be logged in at the same time on one machine, kicking out another user to maintain integrity.

_When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security._

     You could allow it so that certain IP addresses could access the web or certified people were allowed through. 

_Imagine you accidentally gave a user "Full Control" permissions instead of "Read Only" on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?_

      If you accidently gave someone full control horrible thigs could happen, especially if the information sensitive or confidential. The person could mess with the financial records causing customers information and the companies information to be tampered with leading to mis-information.

_You created user accounts with "simple passwords for sharing purposes" in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?_

     For one of the passwords I made for the lab I just had the password be the same as the username which would be super easy to guess. In the real world that would be the worst idea ever, having a secure password is crucial. You should try to have a different password for every thing you would use a password for, avoiding repeats or common knowledge about yourself. Using numbers and symbols is a good idea to make sure you are super secure.

_Think about a website or online service you use regularly. Identify at least TWO types of access control that service probably uses to protect your data. Be specific._

     Amazon music using two factor authentication with either a phone number or an email. It also utilizes user access control to make sure users aren't removing or editing existing songs that aren't theirs.

# Part two
_Instructions:_
_More Network Access Control_
_Open Windows Firewall Advanced Settings again_
_Look at the top of the window_

_Deliverable 1: Answer the following questions_
_What does "Inbound connections" show for each profile (Domain, Private, Public)? What is the default behavior… block or allow?_
     The default is "Inbound connections do not match a rule are blocked" for Domain, Private, and Public.

_Why might this default make sense from a security perspective?_
     If something does not follow the rules it is a good idea to not allow it to access your machine.

_Create a new inbound rule to block Remote Desktop._
_New Rule → Port → TCP → Specific port: 3389_
_Block the connection → All profiles → Name it "Block RDP"_
_Create a new inbound rule to block a specific neighbor's IP completely:_
_New Rule → Custom → All programs_
_Any protocol → Scope tab_
_Under "Remote IP address" → "These IP addresses" → Add [neighbor's IP]_
_Block → All profiles → Name it "Block [Neighbor 2’s Name]"_
_Deliverable 2: Take a screenshot showing your custom firewall rules list_
<img width="1920" height="1080" alt="Screenshot 2026-09-10 212508" src="https://github.com/user-attachments/assets/0c7def47-16b2-4e0a-a042-7621133ed9e4" />

_Test both rules:_
_Both neighbors should now attempt an RDP session to the middle computer._
_Enable the two “File and Printer Sharing (Echo Request - ICMPv4-in)” rules_
_Have the blocked IP  attempt to ping the middle computer._
_Deliverable 3: Take a screenshot of a failed RDP session for your neighbors._
<img width="1920" height="1080" alt="Screenshot 2026-09-12 105855" src="https://github.com/user-attachments/assets/fb40a642-6e15-42d2-8a2d-008daaa0e113" />

_Deliverable 4: Take a screenshot of a failed ping from the blocked IP address._
<img width="1920" height="1080" alt="Screenshot 2026-09-12 111033" src="https://github.com/user-attachments/assets/66800941-11aa-42ac-84ef-96f370f93283" />

_Delete/disable all your custom rules before continuing_

_Log Correlation & Attack Timeline_
_Now you'll act as a security analyst investigating a simulated incident._
_Have a Neighbor 1 perform these actions in order:_
_Successfully access your web1.html three times_
_Try to RDP with wrong password three times_
_Successfully RDP with correct credentials one time_
_Access your web1.html once more while RDP'd in_
_Now re-enable your firewall rule blocking port 80 and your rule blocking RDP._
_Have Neighbor 2:_
_Attempt to access your web1.html five times_
_Attempt RDP two times_
_Review and analyze IIS logs_
_Open File Explorer and navigate to: C:\inetpub\logs\LogFiles\W3SVC1\_
_Open the most recent log file (named with today's date, format: u_exYYMMDD.log). You can open this in Notepad. It will show all HTTP requests to your web server_
_Look for columns including:_
_date and time - when the request occurred_
_c-ip - client IP address (who made the request)_
_cs-uri-stem - the file requested (like /web1.html)_
_sc-status - HTTP status code (200 = success, 404 = not found)_
_Review and analyze logs in Windows Event Viewer_
_Right click on the start menu_
_Choose Event Viewer from the menu_
_Navigate to: Windows Logs → Security_
_Click Filter Current Log in the right panel_
_In the Event IDs field, type: 4624,4625 and click OK_
_Event ID 4624 = Successful login_
_Event ID 4625 = Failed login attempt_
_Look for these details in each event:_
_Date and Time_
_Source Network Address (the IP trying to connect)_
_Logon Type (Type 3 or Type 5 = Network Login)_
_Account Name (username used)_

The above instructions were very confusing and we had to try multiple times to get the required information. A lot of trial and error.

_Deliverable 5: Create an Attack Timeline (well, what would be an attack timeline if we had been attacked…). Fill in entries for:_
_All web access attempts (successful and blocked)_
_All RDP attempts (successful and failed)_
<img width="928" height="449" alt="Screenshot 2026-09-12 125028" src="https://github.com/user-attachments/assets/8a1072cd-9df3-4e62-bfe1-fa979dbad339" />

_Deliverable 6: Answer these analysis questions_
_What activity shows up in IIS logs but NOT in Event Viewer?_

      Web access is shown on IIS logs.

_What activity shows up in Event Viewer but NOT in IIS logs?_

      RDP access is shown in Event Viewer.

_Which neighbor's blocked web attempts appear in your logs? Why?_

      10.0.17.20 the is one who was blocked. The other user that didn't get block isn't logged because the wall was just not tracking traffic because it was off.

_If you saw 50 Event ID 4625 entries in 2 minutes, what would that indicate?_

       It would indicate that someone was trying to logon in rapid succession and failing, meaning they were most likely trying to login when they aren't supposed to.

_How many failed login attempts before you'd investigate?_

       Roughly 5-7 attempts, because I have a lot of passwords so sometimes it takes a couple try's but that many I would get suspicious.

