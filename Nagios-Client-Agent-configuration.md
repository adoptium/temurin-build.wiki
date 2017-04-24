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
#### Fedora 24
``` bash
dnf -y install nagios-plugins nagios-nrpe
sed -i '/allowed_hosts/c\allowed_hosts=127.0.0.1,nagios.adoptopenjdk.net' /etc/nagios/nrpe.cfg
systemctl start nrpe.service 
systemctl enable nrpe.service

```

#### OpenSuse 42
``` bash
zypper refresh && zypper install gcc make nagios-nrpe 
cd /tmp && wget https://nagios-plugins.org/download/nagios-plugins-2.2.1.tar.gz
tar -zxvf nagios-plugins-2.2.1.tar.gz && cd nagios-plugins-2.2.1/
./configure --build=ppc64le
make
make install
zypper install xinetd
cd /tmp && wget http://downloads.sourceforge.net/project/nagios/nrpe-2.x/nrpe-2.13/nrpe-2.13.tar.gz 
tar -zxvf nrpe-2.13.tar.gz && cd nrpe-2.13
./configure --build=ppc64le --disable-ssl
make all
make install-plugin
make install-daemon
make install-daemon-config
vi /etc/xinetd.d/nrpe 
# Uncomment the line 'only_from' and replace it with
only_from       = 127.0.0.1,nagios.adoptopenjdk.net 
service xinetd restart
service nrpe start
chkconfig nrpe on
```
#### s390 RHEL 6/7
``` bash
yum -y install gcc glibc glibc-common openssl-devel perl
cd /tmp && wget https://github.com/NagiosEnterprises/nrpe/archive/nrpe-2-15.tar.gz
tar -zxvf nrpe-2-15.tar.gz && cd nrpe-nrpe-2-15
useradd nagios
./configure --enable-command-args
make
make install
mkdir -p /usr/local/nagios/etc
cp sample-config/nrpe.cfg /usr/local/nagios/etc
yum -y install xinetd
make install-xinetd
vi /etc/xinetd.d/nrpe 
# Replace the line 'only_from' with
only_from       = 127.0.0.1,nagios.adoptopenjdk.net 
echo "nrpe 5666/tcp" >> /etc/services
service xinetd start
cd /tmp
wget https://www.nagios-plugins.org/download/nagios-plugins-2.2.1.tar.gz
tar zxvf nagios-plugins-2.2.1.tar.gz
cd /tmp/nagios-plugins-2.2.1
./configure --with-nagios-user=nagios --with-nagios-group=nagios
make
make install
```
#### s390 SLES 12 
``` bash
zypper refresh && zypper install gcc make nagios-nrpe 
cd /tmp && wget https://nagios-plugins.org/download/nagios-plugins-2.2.1.tar.gz
tar -zxvf nagios-plugins-2.2.1.tar.gz && cd nagios-plugins-2.2.1/
./configure 
make
make install
zypper install xinetd
cd /tmp && wget http://downloads.sourceforge.net/project/nagios/nrpe-2.x/nrpe-2.13/nrpe-2.13.tar.gz 
tar -zxvf nrpe-2.13.tar.gz && cd nrpe-2.13
./configure --disable-ssl
make all
make install-plugin
make install-daemon
make install-daemon-config
vi /etc/xinetd.d/nrpe 
# Uncomment the line 'only_from' and replace it with
only_from       = 127.0.0.1,nagios.adoptopenjdk.net 
service xinetd restart
service nrpe start
chkconfig nrpe on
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