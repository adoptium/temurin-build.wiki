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
#### CentOS 7

``` bash
yum -y install epel-release
yum -y install nagios-plugins nagios-nrpe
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
# When prompted for "Allow from:" enter:
nagios.adoptopenjdk.net
```
* [[Additional steps for Firewalled or Nat'ed Nagios Clients]]
* [[Clients that have ICMP Disabled]]

## Nagios Server Side:
 Run commands as root 

#### Create a configuration file for the new client machine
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