_Part 1 - Hashes_
_Go to https://gchq.github.io/CyberChef/._
_Under “Input,” type the phrase in the screenshot below._

_Using the search tool, find hashes of the text for the requested algorithms by dragging the operations into the “Recipe” box. An example using Argon2 is below._

_Deliverable 1: Show screenshots of the hashes for MD5, SHA1, and SHA2._
<img width="1920" height="1080" alt="Screenshot 2026-09-28 181632" src="https://github.com/user-attachments/assets/18d9d9e3-a934-488d-bc27-2d83f7022986" />


_Now we’ll check the integrity of a file using hashes. On your Kali VM, download “Installer” at https://www.kali.org/get-kali/#kali-installer-images. _
_Please note that I have already downloaded this for most of you. If you didn’t change the champuser password, check your downloads folder._

_Once that file is done downloading, open a terminal and cd to /Downloads._

_Run ls to make sure that the file is there._

_Now, run the command sha256sum followed by the name of the file. This should show you the file’s SHA256 hash._
_Now click the “sum” button on the site you downloaded the file from._
_Deliverable 2: Show a screenshot of the sums. Do they match? Why or why not?_
<img width="1920" height="1080" alt="Screenshot 2026-09-28 182515" src="https://github.com/user-attachments/assets/3fa2d292-2b5d-43a6-9ab7-81ec44ebd49a" />
<img width="1920" height="1080" alt="Screenshot 2026-09-28 182454" src="https://github.com/user-attachments/assets/79c93cce-f782-4f11-ad06-f8bc556ca6ba" />
   They match.

_Part 2 - Base64_
_On your Kali VM_
_Create two text files in the /Desktop directory using nano._

_Name these text files part1.txt and part2.txt  _
_In the part1.txt file add the encoded text below:_
_YUhSMGNITTZMeTlsYmk1M2FXdHBjR1ZrYVdFdWIzSm5MM2Rw_

_In the part2.txt file add the encoded text below:_
_YTJrdlEyOXRjSFYwWlhKZmMyVmpkWEpwZEhrPQ==_


_Deliverable 3: Take a screenshot of the output of cat command on both of your text files_
<img width="1920" height="1080" alt="Screenshot 2026-09-28 182931" src="https://github.com/user-attachments/assets/331eca33-f05f-4800-b632-df969eb7bb0e" />


_Open a terminal window and navigate to your /Desktop directory where your files were created_
_Using the built in base64 command we’ll decode these parts, type the command base64 -d followed by the filename followed by an > and a new output file name_

_Do the same for the part2 text file_
_Deliverable 4: The output of the cat command for both the newly decoded files_
<img width="1920" height="1080" alt="Screenshot 2026-09-28 183132" src="https://github.com/user-attachments/assets/97ae6f7d-0390-4724-9058-3d26bb07f370" />


_You might notice they still seem encoded; both pieces might be double encoded!_
 _Use the first part of the command to decode our part1decoded.txt and part2decoded.txt again_

_Deliverable 5: The output of the base64 -d command for both your files_
<img width="1920" height="1080" alt="Screenshot 2026-09-28 183326" src="https://github.com/user-attachments/assets/2c3d1a9f-e33c-421f-92a2-da8d90bf7af3" />


_Deliverable 6: What do the two decoded files look like they could be?_
     The two files look like they make a website url.

_Open a browser of your choice and now combine the two url pieces to find the website_
_Deliverable 7: Take a screenshot of the website the combined url produces_
<img width="1920" height="1080" alt="Screenshot 2026-09-28 183420" src="https://github.com/user-attachments/assets/2c9f26fd-dd8b-4c31-b7c3-21c911edbd4f" />


_Part 3 - XOR_
_In your browser, open https://gchq.github.io/CyberChef/. _
_On your desktop, create a file named “secret.txt”. Add the following to the contents:_
_fDK|JPa@FW\UQh@_


_Deliverable 8: Show a screenshot of the new file and its contents._
<img width="1920" height="1080" alt="Screenshot 2026-09-28 184824" src="https://github.com/user-attachments/assets/43f3e10a-7414-4744-91cb-b8debc416b59" />

_In Cyberchef, select the option “Open File as Input”. This is located in the top left._

_From here, select “XOR Brute Force” and add it to the Recipe column.  Ensure that the Key Length is set to 1._
_Deliverable 9: Show a screenshot of the secret message. What was the correct key?_
<img width="1920" height="1080" alt="Screenshot 2026-09-28 185202" src="https://github.com/user-attachments/assets/ac3f1149-63d9-4e85-be1f-6cf26089fb63" />
    The correct key is the one highlighted.

_Select “Clear Input and Output”, then select “Clear Recipe.”_
_From operations, select “XOR” and drag it to the Recipe Column.  _
_For the Key, select “HEX” and type 250. Keep the scheme as Standard. Inside Input, type “Cryptography is fun”._
_Deliverable 10: Show a screenshot of the  Cyberchef page. Be sure to include the input and output!_
<img width="1920" height="1080" alt="Screenshot 2026-09-28 185311" src="https://github.com/user-attachments/assets/87409c74-9b96-44a2-9dac-faadaf8e5171" />


_Part 4 - Public and Private Keys_
_On your Windows 10 VM, go to https://www.gpg4win.org/. Click on the green download box, then select the  option. By default, the website will attempt to get you to pay._


_When installing Gpg4win, be sure to select all of the components. _
_Once the installation is complete, open Kleopatra. Look under the File tab, then select the option “NewOpenPGP”. _
_Enter your name and email address, ensure the option for a passphrase is selected, then click “OK”. _
_You’ll be prompted to create a password for the key. Ensure that you will not forget it, or will it be lost. _
_Deliverable 11: Show a screenshot of your newly created key within Kleopatra, as well as a screenshot of the fingerprint assigned to it._
<img width="1920" height="1080" alt="Screenshot 2026-09-28 190249" src="https://github.com/user-attachments/assets/73153038-54ac-4c63-b66b-35af10e7517f" />
<img width="1920" height="1080" alt="Screenshot 2026-09-28 190306" src="https://github.com/user-attachments/assets/89754283-d00d-4a6c-b53a-3b85769fce4c" />


_Under File, select the option to backup your Secret Keys, then save your secret key to the Desktop. Name the file your first and last name, formatted as First_Last_SECRET. Save it._
_Deliverable 12: Show a screenshot of your saved secret key. _
<img width="1920" height="1080" alt="Screenshot 2026-09-28 190427" src="https://github.com/user-attachments/assets/dc9aa326-d15a-4207-bf21-2dd86b4988fb" />


_From here on, you’ll need a partner for the task. _
_Export your public key (name it firstname_lastname_PUBLIC), then send it to your partner._
_Deliverable 13: Show a screenshot of your shared public key, as well as a screenshot of the public key your partner sent._
<img width="1920" height="1080" alt="Screenshot 2026-09-28 192102" src="https://github.com/user-attachments/assets/4dddf3c8-efe6-4082-82bd-ba63d9e8dfe4" />


_To add your partner’s public key to your program, go under File and select the option “Import”. _
_Deliverable 14: Show a screenshot of the successful addition of your partner’s public key._
<img width="1920" height="1080" alt="Screenshot 2026-09-28 192145" src="https://github.com/user-attachments/assets/763a74e9-13be-401a-ba36-48010c974df2" />


_Create a text file and add a message saying hi to your partner. Then, use Kleopatra’s “Sign/Encrypt” feature to encrypt it with your message._
_When encrypting, ensure that you’ve selected your partner under “encrypt for others”. If the field is blank, they will not be able to read your message!_
_Send your partner the encrypted message._
_Deliverable 15: Show a screenshot of the exchanged files._
<img width="1920" height="1080" alt="Screenshot 2026-09-28 193014" src="https://github.com/user-attachments/assets/180fca33-48be-4bb4-92a7-3ac706e150ce" />


In Kleopatra, select the “Decrypt” option. Ensure you’ve selected your partner’s public key to be able to decrypt the message.
Deliverable 16: Show a screenshot of the decrypted message!
<img width="1920" height="1080" alt="Screenshot 2026-09-28 193143" src="https://github.com/user-attachments/assets/d108779d-64e9-48ea-8410-3e8d3185dcc8" />

