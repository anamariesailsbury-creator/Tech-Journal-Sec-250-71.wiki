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
- This refers to the integrity of the data in the underlying database of any application or data under the custody of any application. It should not be possible for anybody to modify this data directly without the authorized provisions of the application.

### Preservation of the Integrity of the Data while in Transmission
- Application security should consider the security of the data while in transmission and ensure secure transmission of critical data through mechanisms like encryption.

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





