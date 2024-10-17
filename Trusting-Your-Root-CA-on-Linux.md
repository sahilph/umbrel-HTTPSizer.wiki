* [Debian/Ubuntu](#debianubuntu)
* [Arch/Garuda](#archgaruda)
* [CentOS/Fedora](#centosfedora)

# Debian/Ubuntu

These instructions will work for most Debian-based Linux distributions, such as Debian, Linux Mint, PopOS, Ubuntu, etc.

1. Ensure you have downloaded your Root CA

2. Perform the following commands in the Terminal:
```
sudo apt update
sudo apt install -y ca-certificates p11-kit
```

3. Move into the folder where you downloaded your Start9 server’s Root CA (usually `~/Downloads`), and run the following commands to add your Start9 server’s CA certificate to the OS trust store:
```
cd ~/Downloads
sudo mkdir -p /usr/share/ca-certificates/umbrel
sudo cp "root-ca.crt" /usr/share/ca-certificates/umbrel/
sudo bash -c "echo 'umbrel/adjective-noun.crt' >> /etc/ca-certificates.conf"
sudo update-ca-certificates
```
In the output it should say `1 added` if it was successful. For most applications, you will now be able to securely connect via `https`.

<br /><br /><br />
4. If you are using Firefox, complete [this final step](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Configuring-Firefox-to-Respect-Your-Root-CA#debianubuntu)

If you are using Chrome or Brave, complete [this final step](https://github.com/sahilph/umbrel-HTTPSizer/wiki/Configuring-Chrome-to-Respect-Your-Root-CA-(Linux-Only))

# Arch/Garuda

1. Ensure you have downloaded your Root CA

2. From the folder you have downloaded your Start9 server’s Root CA, run the following commands.  If you have changed the certificate’s filename, be sure to change it here.
```
sudo pacman -S ca-certificates
sudo cp "root-ca.crt" /etc/ca-certificates/trust-source/anchors/
sudo update-ca-trust
```
<br /><br />
Despite no output from the last command, you can test your app right away.

# CentOS/Fedora

1. Ensure you have downloaded your Root CA

2. In `/etc/systemd/resolved.conf`, ensure you have `MulticastDNS=Yes`

3. Restart systemd-resolved
```
sudo systemctl restart systemd-resolved
```

4. From the folder you have downloaded your server’s Root CA, run the following commands. If you have changed the certificate’s filename, be sure to change it here.
```
sudo yum install ca-certificates
sudo cp "root-ca.crt" /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```