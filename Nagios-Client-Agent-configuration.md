## Client Configuration: 
 Run commands as root or with sudo
### Install and configure client:
#### Ubuntu 14/16
``` bash
apt-get update && apt-get -y install nagios-plugins nagios-nrpe-server
sed -i '/allowed_hosts/c\allowed_hosts=127.0.0.1,nagios.adoptopenjdk.net' /etc/nagios/nrpe.cfg
service nagios-nrpe-server restart
```
#### RHEL 6 
``` bash
yum -y install http://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm
yum -y install nrpe nagios-plugins-users nagios-plugins-load nagios-plugins-swap nagios-plugins-disk nagios-plugins-procs
sed -i '/allowed_hosts/c\allowed_hosts=127.0.0.1,nagios.adoptopenjdk.net' /etc/nagios/nrpe.cfg
service nrpe restart
chkconfig nrpe on
```
#### RHEL 7
``` bash
cd /tmp && wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-9.noarch.rpm
rpm -ivh epel-release-7-9.noarch.rpm && rm epel-release-7-9.noarch.rpm
yum -y install nagios-plugins nagios-nrpe-server
sed -i '/allowed_hosts/c\allowed_hosts=127.0.0.1,nagios.adoptopenjdk.net' /etc/nagios/nrpe.cfg
systemctl start nrpe.service 
systemctl enable nrpe.service
```
#### Mac OSX
``` bash
# If you haven't already done so, accept the xcode license agreement
xcodebuild -license
# Install homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# Download and install the Nagios Mac OS X Agent
cd /tmp
curl -o macosx-nrpe-agent.tar.gz https://assets.nagios.com/downloads/nagiosxi/agents/macosx-nrpe-agent.tar.gz
tar -zxvf macosx-nrpe-agent.tar.gz
cd macosx
sudo ./fullinstall
# When prompted for "Allow from:" enter: nagios.adoptopenjdk.net
```

#### Configure the nagios user account
``` bash
chsh -s /bin/bash nagios
passwd nagios
su - nagios
ssh-keygen -t rsa
ssh-copy-id -i ~/.ssh/id_rsa.pub nagios@nagios.adoptopenjdk.net
```
#### Ensure ssh connects to the Nagios server works without a password
``` bash
ssh nagios@nagios.adoptopenjdk.net
exit
```
#### Create a script to establish a reverse SSH tunnel
``` bash
vi ~/Nagios_RemoteTunnel.sh
#### Change REMOTE_PORT ####
#!/bin/bash
# script to establish Reverse SSH Tunnel to the Nagios server
# Workaround for clients where the Nagios server don't have a directly connect (NAT, Firewalled, etc) 
#
# Vars
REMOTE_HOST="nagios.adoptopenjdk.net"
USER_NAME="nagios"
REMOTE_PORT="222*"
LOCAL_PORT="22"
LOGIN_PORT="22"
IDENTITY_KEY="~/.ssh/id_rsa"
# Command
Reverse_Tunnel="ssh -o StrictHostKeyChecking=no -f -n -N -R $REMOTE_PORT:127.0.0.1:$LOCAL_PORT $USER_NAME@$REMOTE_HOST -p $LOGIN_PORT -i $IDENTITY_KEY"
# Running? if not start it
pgrep -f -x "$Reverse_Tunnel" > /dev/null 2>&1 || $Reverse_Tunnel
```
####  Make the script executable
``` bash
chmod +x Nagios_RemoteTunnel.sh
```
####  Ensure its always running
```
crontab -e
* * * * * ~/Nagios_RemoteTunnel.sh
```


## Nagios Server Side:
 Run commands as root 
#### Test Reverse SSH Tunnel connection
``` bash
# Change *PORTNUMBER* to the remote port number set above
ssh-copy-id -i ~/.ssh/id_rsa.pub root@127.0.0.1 -p *PORTNUMBER*
# Test with Nagios
/usr/local/nagios/libexec/check_by_ssh -H 127.0.0.1 -p *PORTNUMBER* -n lh -s c1:c2:c3 -C uptime -C uptime -C uptime
```
#### Create a new configuration file for the new client machine
``` bash
# Change *HOSTNAME* to the hostname of the client
cp ~/template.cfg  /usr/local/nagios/etc/servers/*HOSTNAME*.cfg
sed 's/ReplaceHost/*HOSTNAME*/' -i /usr/local/nagios/etc/servers/*HOSTNAME*.cfg
# Manually update 'alias" and 'address' as required
vi /usr/local/nagios/etc/servers/*HOSTNAME*.cfg
```

#### Restart nagios to reload config
``` bash
/etc/init.d/nagios restart
````
#### Log into the web site and take a look
http://nagios.adoptopenjdk.net