Welcome to the umbrel-HTTPSizer wiki!


## Root CA Trusting guide
To trust your Root CA, select your operating system and follow the guide:

(_Note_: You will have to do this on every device from which you will be accessing your Umbrel.)

* [Windows](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Trusting-Your-Root-CA-on-Windows)
* [Linux](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Trusting-Your-Root-CA-on-Linux)
* [Mac](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Trusting-Your-Root-CA-on-Mac)
* [Android](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Trusting-Your-Root-CA-on-Android)
* [iOS](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Trusting-Your-Server%E2%80%99s-Root-CA-on-iOS)

Additional Special Instructions for certain browsers:
* [Firefox](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Configuring-Firefox-to-Respect-Your-Root-CA)

## Uninstallation guide:
The app contains a `pre-uninstall` hook which reverts everything to the previous state. But it seems that there is [a bug](https://github.com/getumbrel/umbrel/issues/1918) which is preventing it from getting executed.

So for now you will have to manually uninstall it.
1. Uninstall the app in regular way. (From the dashboard, Right Click on the app -> Uninstall)
1. Login via SSH
2. Download Uninstallation script:
```
curl -fsSL https://gist.github.com/sahilph/c799935439999b77e8d47f7c0567729b/raw/f8e225ad87b22c6673862f5fd6824478519d1adb/Umbrel-HTTPSizer-uninstall.sh -o Umbrel-HTTPSizer-uninstall.sh
```
3. Run the script:
```
sudo bash Umbrel-HTTPSizer-uninstall.sh
```
4. Enter Your password and wait for script to finish.
5. Restart you Umbrel.