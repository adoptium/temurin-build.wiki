#### Overview:
###### Nagios client machines are monitored by the plugin ‘check_by_ssh’ where supported, as it offers increased security over Nagios Remote Plugin Executor (NRPE). ‘check_by_ssh’ relies on the client machine’s SSH daemon with data encryption using public key authentication. Whereas NRPE requires an additional daemon to be installed and only offers hostname/IP Address matching for authentication which can be spoofed.

The process to configure the client machines is fairly simple. However, the implementation will vary slightly by OS and architecture. Key requirements:
-	Local user named ‘nagios’
-	SSH public key authentication (authorized_keys)
-	Nagios plugins 

Additional steps are required for systems that block ICMP requests, those that are behind a Firewall or are NAT’ed.


#### Client Configuration: 
###### Only those operating system and architecture combinations that we have setup before are listed below.
_Run commands as root or with sudo_
#### Ubuntu 14/16 - x86
``` bash
apt-get update && apt-get -y install nagios-plugins-common nagios-plugins gcc perl fping qstat
mkdir -p /usr/local/nagios/ && ln -s /usr/lib/nagios/plugins /usr/local/nagios/libexec
# Setup nagios user account
adduser nagios --shell /bin/bash --disabled-password --gecos ""
su - nagios
install -d -m 0700 ~/.ssh && touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
vi authorized_keys
# Copy/Paste the key
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDLCl3cMafCiSK76iiT3kktL55QN/Cx2Ub0HT8wnJtw0bNn00KP+k+2u7DLF8OSI6v8MESgXIy6EDaSS7I+/sGV8xn0GLWWTSU8eUJ9DK5U0MWuvYM7kBl2z8s9VcW2rnZziSJcdBvgT60TWS3QEAZG78XM2E/h3iTR1UpbaCcECnsztbMyc9iwySLuN8u1p+D/KFlfvi8jm5Jn87WKH8PbEO9KU45PkukdQ14xk7h4xzDmWHc7cZweK8NvpSmLu5Ql0OB8bdmU6n876r0oNa2BvGucQZvkdd4UoaWkLDQ/4EPqQUfPvAJxbmXeQDo8SzE6J/a283aU92McNVwpcTVF nagios@Ubuntu-1604-xenial-64-minimal
# All plugins will be installed here: /usr/lib/nagios/plugins with symlink to: /usr/local/nagios/libexec/
```
#### CentOS 7, RHEL 6, RHEL 7 - x86 & s390
``` bash
# CentOS 7: 
yum -y install epel-release
# RHEL 7: 
yum -y install http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-9.noarch.rpm
# RHEL 6: 
yum -y install http://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm

# All
yum -y install nagios-common nagios-plugins gcc glibc glibc-common openssl-devel perl libdbi fping qstat bind-utils
# Setup nagios user account
chsh -s /bin/bash nagios
su - nagios
install -d -m 0700 ~/.ssh && touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
vi authorized_keys
# Copy/Paste the key
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDLCl3cMafCiSK76iiT3kktL55QN/Cx2Ub0HT8wnJtw0bNn00KP+k+2u7DLF8OSI6v8MESgXIy6EDaSS7I+/sGV8xn0GLWWTSU8eUJ9DK5U0MWuvYM7kBl2z8s9VcW2rnZziSJcdBvgT60TWS3QEAZG78XM2E/h3iTR1UpbaCcECnsztbMyc9iwySLuN8u1p+D/KFlfvi8jm5Jn87WKH8PbEO9KU45PkukdQ14xk7h4xzDmWHc7cZweK8NvpSmLu5Ql0OB8bdmU6n876r0oNa2BvGucQZvkdd4UoaWkLDQ/4EPqQUfPvAJxbmXeQDo8SzE6J/a283aU92McNVwpcTVF nagios@Ubuntu-1604-xenial-64-minimal
# Downloading and compile the plugin tools
cd /tmp && wget https://nagios-plugins.org/download/nagios-plugins-2.2.1.tar.gz
tar -zxvf nagios-plugins-2.2.1.tar.gz && cd nagios-plugins-2.2.1/
./configure --prefix=/usr/local/nagios
make && make install
cd /tmp && rm -rf nagios-plugins-2.2.1/ nagios-plugins-2.2.1.tar.gz
# All plugins will be located here: /usr/local/nagios/libexec/
```
#### Fedora 24
``` bash
**NEED TO CONFIRM**
dnf -y install nagios-plugins nagios-nrpe
sed -i '/allowed_hosts/c\allowed_hosts=127.0.0.1,nagios.adoptopenjdk.net' /etc/nagios/nrpe.cfg
systemctl start nrpe.service 
systemctl enable nrpe.service

```

#### OpenSuse 42
``` bash
**NEED TO CONFIRM**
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
#### s390 SLES 12 
``` bash
**NEED TO CONFIRM**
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
#### CentOS 7 - ARM64
``` bash
yum -y install epel-release
yum -y install gcc glibc glibc-common openssl-devel perl libdbi fping qstat bind-utils nagios-common
# Setup nagios user account
chsh -s /bin/bash nagios
su - nagios
install -d -m 0700 ~/.ssh && touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
vi authorized_keys
# Copy/Paste the key
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDLCl3cMafCiSK76iiT3kktL55QN/Cx2Ub0HT8wnJtw0bNn00KP+k+2u7DLF8OSI6v8MESgXIy6EDaSS7I+/sGV8xn0GLWWTSU8eUJ9DK5U0MWuvYM7kBl2z8s9VcW2rnZziSJcdBvgT60TWS3QEAZG78XM2E/h3iTR1UpbaCcECnsztbMyc9iwySLuN8u1p+D/KFlfvi8jm5Jn87WKH8PbEO9KU45PkukdQ14xk7h4xzDmWHc7cZweK8NvpSmLu5Ql0OB8bdmU6n876r0oNa2BvGucQZvkdd4UoaWkLDQ/4EPqQUfPvAJxbmXeQDo8SzE6J/a283aU92McNVwpcTVF nagios@Ubuntu-1604-xenial-64-minimal
# Downloading and install the plugin tools
cd /tmp && wget -r --no-parent --reject="index.html*" --cut-dirs=100 http://cbs.centos.org/kojifiles/packages/nagios-plugins/2.0.1/1.el7/aarch64/
cd cbs.centos.org && rm *all* *disk_smb* *ifoperstatus* *ifstatus* *ntp-perl* *pgsql* *radius* *sensors* *snmp*
rpm -ivh *
cd /tmp && rm -rf cbs.centos.org/
mkdir -p /usr/local/nagios/ && ln -s /usr/lib64/nagios/plugins /usr/local/nagios/libexec
# All plugins will be installed here: /usr/lib64/nagios/plugins with symlink to: /usr/local/nagios/libexec
```
#### Mac OSX (Mac OS client machines are using NRPE)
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