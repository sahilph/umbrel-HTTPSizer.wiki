* [Windows/Mac](#windowsmac)
* [Debian/Ubuntu](#debianubuntu)
* [Arch/Garuda/CentOS/Fedora](#archgarudacentosfedora)
* [Android](#android)

# Windows/Mac

1. Open Firefox and enter `about:config` in the URL bar. Accept any warnings that appear
2. Search for `security.enterprise_roots.enabled`, set it to true.
![security.enterprise_roots.enabled](https://github.com/user-attachments/assets/83e58dd5-976f-4c1e-8f0b-77c1127fda11)
3. ***Restart Firefox***

# Debian/Ubuntu

This guide applies to Firefox, Firefox ESR, Librewolf, and Thunderbird. Mozilla apps need to be configured to use the certificate store of your device. To find out why Mozilla does this differently, you can read their [blog post](https://blog.mozilla.org/security/2019/02/14/why-does-mozilla-maintain-our-own-root-certificate-store/) on the topic (TLDR: for security purposes).

1. Select the hamburger menu -> `Settings`. Search for `security devices` and select `Security Devices`...
![image](https://github.com/user-attachments/assets/dc5d5ab7-eb80-4d3f-876e-43c01164cb0a)

2. When the Device Manager dialog window opens, select `Load`
![image](https://github.com/user-attachments/assets/4e2e69d3-6e95-4684-a2fc-cf28a9b13535)

3. Give the Module Name a title such as “System CA Trust Module”. For the Module filename, paste in `/usr/lib/x86_64-linux-gnu/pkcs11/p11-kit-trust.so` and hit `OK`
![image](https://github.com/user-attachments/assets/bd96eac2-e2af-4603-8d93-1cc6b9d437ac)

>The path to p11-kit-trust.so will be slightly different if your processor’s architecture is not x86_64.

4. Verify that the new module shows up on the left hand side and select `OK` at the bottom right:
![image](https://github.com/user-attachments/assets/bc71ab21-99f6-48dd-88b5-c2e9da6011e4)


5. _**Restart Firefox**_


# Arch/Garuda/CentOS/Fedora.
No special steps are needed for Arch/Garuda/CentOS/Fedora.

# Android
> You must use [Firefox Beta](https://blog.mozilla.org/security/2019/02/14/why-does-mozilla-maintain-our-own-root-certificate-store/) on Android. The regular Firefox app will not work.

1. Tap `Kebab Menu > Settings > About Firefox1 and tap the Firefox icon 5 times to enable “developer mode”
2. Go back to `Kebab Menu > Settings > Secret Settings` (at the bottom), and tap `Use third party CA certificates`
