## This page will document the BlackBox Server setup.
The following assumes [you have decided where you will host your server](http://www.operant.io/BlackBox/#blackbox-server-considerations), and are running a recent version of Ubuntu (>= 12.04 LTS). Raspbian will work fine. 

### Initial Server Configuration

> Note: for the most part, this is a straightforward openVPN setup on a debian-based server.  There are many tutorials out there that may be better suited for your needs.  This is provided here for completeness.

Once your shiny new server is up and running, SSH into it.  Make sure your system is up to date with the usual `apt-get update && apt-get upgrade -y`, and then `apt-get dist-upgrade` if necessary.

> DNS: You may want to configure an easy-to-remember dns name for your server (i.e. "vpn.mydomain.com").  You will need the public IP address of your new server, and a DNS provider.  DynamicDNS will also work.  I recommend setting this up now, while you are configuring your server.  By the time you are done, the DNS name should have propagated. Remember the name you choose here, you will need it later.

Many VPS providers will allow you to SSH into the system as root by default.  You will want to disable this.  Create a standard user, if necessary: `adduser "username"`.  Accept the defaults at the prompts, and enter a password for the new user. Add the new user to the sudoers group: `adduser "username" sudo`. Log out, and then SSH back in as the new user. Edit ssh_config to disallow SSH as root: `sudo vim /etc/ssh/sshd_config` and change the line: `PermitRootLogin yes` to `PermitRootLogin no`.  Save the change and restart SSH `sudo /etc/init.d/ssh restart` for the change to take effect. Log out, and SSH back in as the new user.

### Download and Install Prerequisites
Now, let's make sure we have all of our prerequisite packages installed: `sudo apt-get install iptables-persistent fail2ban`. When iptables-presistent is installed, it will prompt to save the current rules (IPv4 and IPv6). Accepting the defaults is fine for now. Now we need to install openVPN itself.  Do not simply use the version in the default Ubuntu repositories.  It is typically several versions out of date, and there are important security-related upgrades in the official openVPN repositories that we need to take advantage of. To install, we first need to download and trust the repo's GPG key.  This requires root privileges, and will not work with a mere "sudo," so: `sudo -s` and enter your password. Now download the GPG key that is used to sign the packages: `wget -O - https://swupdate.openvpn.net/repos/repo-public.gpg|apt-key add -`.  Note: Don't forget the "-" at the end of the command!  Now to add the repo to our list of apt sources: `echo "deb http://swupdate.openvpn.net/apt trusty main" > /etc/apt/sources.list.d/swupdate.openvpn.net.list`.  Now we are ready to download and install openvpn: `apt-get update && apt-get install openvpn`.  Finally, let's remove an expired key that will throw errors in apt: `apt-key del E158C569`.  Now drop back to the user shell: `exit`.

### Fail2Ban Configuration

The package fail2ban protects the server from SSH brute-force attempts.  Depending on your selection of VPS host, this is **very** important. To configure, edit the jail.conf file: `sudo vim /etc/fail2ban/jail.conf`. By default, fail2ban will monitor SSH connections attempts.  I prefer to extend the amount of time an IP is "jailed,"  from 600 seconds (10 mins) to 3600 (60 mins): `bantime = 3600`. This means that if an IP is observed unsuccessfully attempting to connect three times in 10 minutes (default settings), fail2ban will enter the offending IP address into iptables and drop any further connection attempts for 60 minutes. This also means that you will be locked out of your own server for an hour if you fat-finger your password three times.  *Type carefully.*

### PKI Setup
Public key cryptography, done correctly, provides far better security than a simple password.  PKI enforces mutual authentication, so that the server must also prove to the client that it is the correct server, and the client must prove that it is authorized to connect. A password alone cannot do this, and therefore risks of man-in-the-middle attacks are much greater.  To get started, we need to setup a Certificate Authority (CA).

More to come...