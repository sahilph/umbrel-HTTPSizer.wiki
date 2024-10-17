1. Ensure you have downloaded your Root CA

2. Locate your downloaded Root CA. Right click it and select Show in Folder

3. Finder will open. Locate your root-ca.crt file in your Downloads folder and double click it to import it into the _Keychain Access_ program. You will be prompted for your macOS username and password, or thumbprint. Then select _Modify Keychain_:
![image](https://github.com/user-attachments/assets/5a73c660-09a5-48e1-9c23-acefd900243f)
<br /> <br /> 
4. Press Command + Spacebar to launch a program, type in _Keychain Access_ and select the resulting Keychain Access program to open it.
![image](https://github.com/user-attachments/assets/ebda98e8-cfc4-45b2-b8ab-a066cf0fb5be)
<br /> <br /> 
5. Your server’s CA certificate will be displayed among the imported certificates in Keychain Access. Right-click on the imported CA cert and select _Get Info_:
![image](https://github.com/user-attachments/assets/14541013-c28e-4a2d-afcb-799778dc70cb)
<br /> <br /> 
6. The details of your CA certificate will be displayed in a new dialog window. Expand the **Trust** heading, then select “**Always Trus**t” on **Secure Sockets Layer (SSL)** and **X.509 Basic Policy**.
![image](https://github.com/user-attachments/assets/2abb4892-c2ff-46ca-b691-873f99160d10)

Click the red (x) button at the top left of the Local Root CA dialog window.
<br /> <br /> 
7. You will then be prompted again for your username and password, or thumbprint. Enter those and click **Update Settings**:
![image](https://github.com/user-attachments/assets/6e81d4bf-5142-4476-9c35-462926969044)
<br /> <br /> 

8. You will see your server’s CA certificate as trusted now, signified by a blue (+) sign and the CA cert information will now say “This certificate is marked as trusted for all users” in Keychain Access:
![image](https://github.com/user-attachments/assets/1acbb06f-8c7e-4023-8fa8-9452737a3afc)

>Tip:
If the keychain console did not show the certificate as trusted, press “Command + spacebar” and type “Keychain Access”, and hit enter to re-open it.
<br /> <br /> 
9. If using Firefox or TorBrowser, complete this [final step](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Configuring-Firefox-to-Respect-Your-Root-CA#windowsmac)

<br /> 
<br /> 

[Reference](https://docs.start9.com/0.3.5.x/device-guides/mac/ca-mac)
