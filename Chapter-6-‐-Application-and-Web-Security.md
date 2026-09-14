# **Application and Web Security**

<img width="608" height="608" alt="image" src="https://github.com/user-attachments/assets/197dac11-bbb3-4a68-88ca-7a1911ad4c1a" />

# Software Application Security
### Completeness of the Inputs
-Ineffective database design or inadequate input validation can lead to errors related to completeness of inputs.

### Correctness of the Inputs
-Another important characteristic every application has to ensure and every software developer has to ensure is that the inputs are correct (i.e., accurate).

-Inadequate input validation or bounds checking or checks with respect to acceptable values lead to errors related to accuracy or correctness of the inputs.

### Completeness of Processing
-Completeness of processing has to be checked by every critical application and confirmed.

-In a transaction oriented system, the check on the completion of all parts of the transactions is critical to ensure the completeness of the processing.

### Correctness of Processing
-Correctness (i.e., accuracy) of processing has to be checked by every critical application for every critical processing and confirmed. If the processing is wrong, then the defects in the application have to be fixed appropriately.

### Completeness of the Updates
-Verification of all critical updates has to be provided through the application to ensure that no critical update is left out and the critical updates are complete in all respects and not partially.

### Correctness of the Updates
-Verification of all critical updates for correctness has to be provided through the application to ensure that no critical update is wrong and that the critical updates are accurate in all respects and not partially.

### Preservation of the Integrity of the Data in Storage
-This refers to the integrity of the data in the underlying database of any application or data under the custody of any application. It should not be possible for anybody to modify this data directly without the authorized provisions of the application.

### Preservation of the Integrity of the Data while in Transmission
-Application security should consider the security of the data while in transmission and ensure secure transmission of critical data through mechanisms like encryption.

### Importance of an Effective Application Design and Development Life Cycle
-Strong testing at various phases of development right from Unit Testing to System Testing to Integrated Testing has to be ensured.

-At each phase, strong risk assessment focus should be provided which should bring out what can go wrong.

### Important Guidelines for Secure Design and Development
-Understand the Security Requirements of the application (functionality and data related) and document them as part of the Requirements Specifications Document.

-Ensure that the Security Requirements are considered during Architecture and Design

-Follow Secure Coding Standards

-Validate all the inputs including the boundary checks, check against allowed values, and format.

-Ensure strong login mechanisms (including the need for strong passwords)

-Ensure encrypted transmission of data (where the confidentiality of the data has to be maintained and integrity is of prime importance) – like in case of banking applications, medical software involving patient health and safety, aviation, nuclear safety, military systems and weaponry, satellite systems, and such other critical domains / systems

-Ensure periodic mandatory change of passwords

-Appropriate privileges / access rights to various processes of the applications and various roles – work on Least Privilege Principle

-Appropriate handling of errors (including customized error messages which do not give out unnecessary information)

-Appropriate exception handling mechanisms built into the application

-Appropriate configuration – All settings have to be appropriately made

-Use of vetted algorithms

-Counter checks to ensure complete and accurate processing of critical processing

-Eliminate all unwanted / unused functions and routines

-Ensure proper log out mechanisms

-Use secure protocols

-Ensure proper logging and auditing mechanisms

-Have strong configuration management during development

-Have strong testing

-Have strong control over software releases

<img width="492" height="544" alt="image" src="https://github.com/user-attachments/assets/37345c26-ea51-4e7f-a609-2bff496bd044" />

<img width="750" height="750" alt="image" src="https://github.com/user-attachments/assets/fc16eb18-c932-44cb-b26e-94daff6f1c60" />

# Web Browsers, Web Servers, and Web Applications
<img width="575" height="604" alt="image" src="https://github.com/user-attachments/assets/c0ffbe82-c8a5-4931-a916-9a5ccf12e62c" />

## Vulnerabilities in Web Browsers

-Inappropriate Configuration

-Unnecessary or Untrusted Add-ons

-Malware (like scripts and executables) run on the Web Browser

-Not patching up or carrying out the security updates

### How to Overcome the Vulnerabilities of Web Browsers
-Configure the Web Browser with appropriate settings – Consult experts if required

-Keep the Web Browser regularly updated with Updates and Security Patches

-Disable or Uninstall unnecessary or untrusted add-ons

-Understand the errors thrown up by the browser like Expired Certificate alerts and then act on them appropriately – If not understood, do not simply act on the same – Consult the experts

-Configure your Operating System properly – Change the default settings to appropriate settings

-Have a well known and reputed Anti-Virus installed on your Operating System

## Vulnerabilities of Web Servers
-Default Users and default permissions not changed

-Sample files / scripts not removed

-Default configuration not changed

-File and Directory permissions not set up properly

-Security loop-holes or defects in the web server software or underlying operating system not fixed / patched up

### How to Overcome the Web Server Vulnerabilities
-Change / Disable Default Users and Default Settings and Configure the Web Server appropriately – Disable serving malicious file types which are not required from the perspective of the Web Application

-Regularly patch the Web Server

-Unnecessary and unwanted sample files / scripts to be removed

-Patch up the security loop holes on the underlying Operating System

-Set up file / directory permissions appropriately – Use Least Privilege Method – Set up only the privileges as absolutely required – Evaluate privileges before providing them – Apply the Least Privilege Method even to the database side and to the processes

-Analyze the impact of the changes from a security perspective and carry them out appropriately – Do not jump in and perform the changes without impact analysis

-Ensure strong passwords for both the user accounts and for administrator accounts – Implement periodic mandatory change of password policy

-Ensure that only the need-based ports are open and only the need-based services are active – Disable services like FTP, SMTP, and so on if not needed

-Encrypt the traffic as necessary

-Ensure data files are kept out of the Web Server

-Monitor the Logs regularly

-Delete unnecessary file shares

-Disable Tracing and Debugging

-Check for the validity of the Certificates

-As much as possible, use a dedicated machine for Web Server, other servers like database services should be installed on separate physical servers

-No local logins on the Web Server machine should be allowed

-Server side session ID validation

-Scan the Web Server periodically through Vulnerability Scanners to identify and fix the vulnerabilities

-Perform boundary checking / validations on the inputs

## Web Applications
<img width="402" height="423" alt="image" src="https://github.com/user-attachments/assets/16ec7f65-185e-4adf-abb8-866dd56b9537" />

### SQL Injection Attacks
-Most of the SQL injection methods fool the internal processing mechanism by defaulting the validation of input to be “true” so that the underlying SQL Query is fired even when the actual input is not the right one.

-SQL Injection attacks are typically used to understand the database structure and database contents, getting data from the database, adding / modifying / dropping data from the table, and bypassing authentication, for executing commands remotely.

### Command Injection Attacks
-Command Injection Attacks are carried out by the attackers by creating an input string which enables gaining shell access to the underlying web server.

-This type of vulnerability can also be used to inject code with malicious intent into the system files and also to execute scripts like HTML scripts.

### Buffer Overflow Attacks
-Buffer Overflow Attacks allow the attacker to alter the sequence of process / program execution, control the process / program execution, and modify the internal variables leading to the execution of malicious code planted in the memory at a particular address.

    Stack Based Buffer Overflows
    Heap Based Buffer Overflows

### Cross-Site Scripting
-Cross-Site Scripting again occurs mostly when the inputs are not validated. Attackers will embed the client side script in a Web Form in a field (e.g., “Comments” field) which is stored by the server and is provided to another unsuspecting user, in whose browser, the script embedded by the earlier user gets executed.

### Cookie Poisoning
-The attacker initiates a phishing attack, where a genuine looking link is sent to the user while he is in transaction with a genuine site and is convinced to click on the link which will steal the cookie and transfer the same to the attacker. The attacker can then modify the contents of the cookie as required to fool the genuine site or to carry out unauthorized transactions on the genuine site.

### Session Hijacking
-Session Sidejacking

-Session Prediction

-Session Fixation

-System Access

-Cross Site Scripting

##  How to Overcome Web Application Vulnerabilities
-Invariably validate all the inputs including format checking, bounds checking, and acceptable values.

-Invariably configure Web Applications appropriately

-Regularly patch up all the servers including Web Server, Application Server, Database Server (as relevant and applicable)

-Do not save your Login credentials including passwords on the Web Browser

-Do not save unnecessary information on your Web Browser

-Log off immediately after the work on a Web Application is over – Do not keep the session open unnecessarily for long

-Use strong encryption keys and strong encryption where required - Do not store the encryption keys on the Web Server - Use Secure Socket Layer (SSL) and Digital Certificate for strong authentication

-Define appropriate access rights

-Ensure appropriate Log Out mechanisms in the Web Applications

-Ensure that the Certificate is Valid and has not expired

-Implement effective Cookie Management including Cookie time-out, do not store passwords in a Cookie, authenticate Cookies

-Carry out regular Vulnerability Scans and Penetration Testing to understand and fix the underlying vulnerabilities

<img width="725" height="490" alt="image" src="https://github.com/user-attachments/assets/3e6b98b1-75d8-49b4-acd1-f932db09ef06" />


