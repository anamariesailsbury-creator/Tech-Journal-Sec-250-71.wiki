# Part one
**Instructions:**
Enabling Windows Firewall Logs
	In order to see all of the activity from the actions we are taking, we need to enable Windows Firewall logs.
Open “Windows Defender Firewall with Advanced Security” by searching for it in the Windows search bar. Open as administrator.
Right click on the top most item in the left pain (Windows Defender Firewall with Advanced Security) and select properties. On each profile (Domain, Private, and Public), select “Customize” to configure the logging. Use the following settings:
Log dropped packets: Yes
Log  successful connections: Yes
The rest of the settings can remain. It may be helpful to note where these logs are stored.

Enabling Windows IIS
You will enable Windows IIS through Windows features, as well as create and access hosted webpages.
Open “Windows Control Panel” by searching for it in the windows search bar. Click either “programs” or “programs and features,” then, “Turn Windows features on or off,” where you can enable IIS. 
If you are getting hung up by a never ending “searching for required files”, use the following commands as administrator in cmd.



taskkill /im TiWorker.exe /f net stop wuauserv /y rmdir "%systemroot%\SoftwareDistribution\Download" /s /q del "%ALLUSERSPROFILE%\Application Data\Microsoft\Network\Downloader\qmgr*.dat" /s /f /q cleanmgr /sageset:65535 & cleanmgr /sagerun:65535 ​Dism /Online /Enable-Feature /FeatureName:NetFx3 /All



Start up a browser and enter localhost in the URL. You should get the generic splash page for Windows Internet Information Service (IIS). If you ever want to test changes, then use this as a quick spot check.
In order to make sure we know which computers and web servers you are dealing with, create a personal page. 
Copy the following into notepad:
<html>
<body bgcolor="33bb77">
This is FirstName Lastname’s web page … sweet!
</body>
</html>
Save it to “C:\inetpub\wwwroot” as “web1.html” 
If it says access denied, add permissions on the wwwroot folder (Pro Tip: This is access control in action!) 🡪 Right-click on folder, Properties, add your user if not there, and give full permission for that user. #SharingIsCaring

Test it out by entering localhost/web1.html. You should see your web page.
Now check connectivity to neighbor’s pages by browsing for http://TheirActualIPaddressHere/web1.html.


Deliverable 1
<img width="1920" height="1080" alt="Screenshot 2026-09-07 185416" src="https://github.com/user-attachments/assets/1f77a8d1-c031-4ab4-a67e-976c4b35f0f4" />

deliverable 2
<img width="1920" height="1080" alt="Screenshot 2026-09-07 190200" src="https://github.com/user-attachments/assets/f2203159-01fb-427d-808b-2f9253e65851" />

Deliverable 3
<img width="1920" height="1080" alt="Screenshot 2026-09-07 193658" src="https://github.com/user-attachments/assets/27cc8e9a-8aca-42de-8955-25c34e39c17b" />

<img width="1920" height="1080" alt="Screenshot 2026-09-07 194208" src="https://github.com/user-attachments/assets/1a6ea810-6a2f-420a-86b0-bf27aa60ea58" />
<img width="1920" height="1080" alt="Screenshot 2026-09-07 194237" src="https://github.com/user-attachments/assets/446cbf8c-acdc-44c1-8902-bbd6c2b0f1eb" />

Deliverable 4

Deliverable 4: Answer the following questions based on your experience in this lab:
Why is it important to have multiple layers of access instead of relying on just one? Give a specific example from the lab.


When you blocked your neighbor's web access with the firewall, it was very secure… but they couldn't access your website at all. In a real business, you need to balance security with legitimate access. Describe one scenario where you might need to allow access through a firewall while still maintaining security.


Imagine you accidentally gave a user "Full Control" permissions instead of "Read Only" on a folder containing sensitive company financial data. What could go wrong? What would be the potential consequences?


You created user accounts with "simple passwords for sharing purposes" in this lab. Why would this be a terrible idea in a real production environment? What should you do instead?


Think about a website or online service you use regularly. Identify at least TWO types of access control that service probably uses to protect your data. Be specific.


# Part two