#### Monitoring Additional Services: Client specific services

##### Web Services:
check_http vs https
``` bash
define service{
        use                             generic-service      
        host_name                       HOSTNAME
        service_description             HTTP
        check_command                   check_http
        }
```
``` bash
define service {
        use                             generic-service
        host_name                       HOSTNAME
        service_description             HTTPS
        check_command                   check_https_url
        }
```

##### apt-get
``` bash
define service{
        use                             generic-service
        host_name                       HOSTNAME
        service_description             Updates Required - apt
        check_command                   check_by_ssh!/usr/lib/nagios/plugins/check_apt
        notifications_enabled   0
        }
```

##### YUM
###### Ensure the yum Security plugin is installed - 'yum install yum-security' (RHEL5) or 'yum install yum-plugin-security' (RHEL6)
###### Edit the sudoers file and add nagios to use yum while restricting it to ARGs for check-update only.
``` bash
nagios ALL = NOPASSWD: /usr/bin/yum --security check-update
```
###### Create a new file check_yum in the machine in its plugin folder /usr/local/nagios/libexec.
###### Make it executable by nagios (chmod +x check_yum)
``` bash
#!/bin/bash
# Test for yum
if [ ! -x /usr/bin/yum ] ; then
        echo 'yum CRITICAL - Zypper not found!'
        exit 2
fi
# Test for patches required
/usr/bin/yum --security check-update 2> /dev/null > /tmp/nagios_yum.tmp
yum_sec=`cat /tmp/nagios_yum.tmp | grep 'package(s)' | awk '{print $1}' `
yum_needed=`cat /tmp/nagios_yum.tmp | grep 'package(s)' | sed 's/.*out of //' | awk '{print $1}'`

if [[ $yum_needed = "" ]] ; then
	yum_needed=`cat /tmp/nagios_yum.tmp | grep 'packages' | sed 's/.*; //' | awk '{print $1}'`
fi
if [[ $yum_sec -gt 0 ]] ; then
        echo "yum CRITICAL: "$yum_needed "packages available for upgrade ("$yum_sec "critical updates)"
	rm /tmp/nagios_yum.tmp
        exit 2
fi
if [[ $yum_needed -gt 0 ]] ; then
        echo "yum WARNING: "$yum_needed "packages available for upgrade"
	rm /tmp/nagios_yum.tmp
        exit 1
fi

echo "yum OK - No updates available"
rm /tmp/nagios_yum.tmp
exit 0

```
###### 
``` bash
define service{
        use                             generic-service
        host_name                       HOSTNAME
        check_period                    once-a-day-at-8
        service_description             Updates Required - YUM
        check_command                   check_by_ssh!/usr/local/nagios/libexec/check_yum
        notifications_enabled   0
        }
```
##### DNF
###### Requires that ruby is installed on the machine
###### Download [check_dnf.rb](https://github.com/nikkolasg/check_dnf/blob/master/check_dnf.rb) to the machine in its plugin folder /usr/local/nagios/libexec.
###### Rename it to check_dnf and make it executable by nagios (chmod +x check_dnf)
###### Specify the *USERNAME* to login as and which ssh key to use
###### Ensure the key has been added to the Nagios server and the nagio user has access to it
``` bash
define service{
        use                             generic-service
        host_name                       HOSTNAME
        check_period			once-a-day-at-8
        service_description             Updates Required - DNF
        check_command                   check_ssh_dnf!*USERNAME*!/usr/local/nagios/etc/ssh_keys/*NAMEofKEY.key
        notifications_enabled   0
        }
```
##### Zypper
###### Create a new file check_zypper in the machine in its plugin folder /usr/local/nagios/libexec.
###### Make it executable by nagios (chmod +x check_zypper)
``` bash
#!/bin/bash
# Test for zypper
if [ ! -x /usr/bin/zypper ] ; then
        echo 'Zypper CRITICAL - Zypper not found!'
        exit 2
fi
# Refresh Repo
/usr/bin/zypper ref >/dev/null 2>&1
# Test for patches required
zypper_sec=`/usr/bin/zypper list-patches | grep "security  " | wc -l`
zypper_needed=`/usr/bin/zypper list-patches | grep "needed |" | wc -l`

if [[ $zypper_sec -gt 0 ]] ; then
        echo "Zypper CRITICAL: "$zypper_needed "packages available for upgrade ("$zypper_sec "critical updates)"
        exit 2
fi
if [[ $zypper_needed -gt 0 ]] ; then
        echo "Zypper WARNING: "$zypper_needed "packages available for upgrade"
        exit 1
fi

echo "Zypper OK - No updates available"
exit 0
```

###### Specify the *USERNAME* to login as and which ssh key to use
###### Ensure the key has been added to the Nagios server and the nagio user has access to it
``` bash
define service{
        use                             generic-service
        host_name                       HOSTNAME
        check_period			once-a-day-at-8
        service_description             Updates Required - zypper
        check_command                   check_ssh_zypper!*USERNAME*!/usr/local/nagios/etc/ssh_keys/*NAMEofKEY.key
        notifications_enabled   0
        }
```

##### softwareupdate - MAC
###### Create a new file check_sw_up in the machine in its plugin folder /usr/local/nagios/libexec.
###### Make it executable by nagios (chmod +x check_sw_up)
``` bash
#!/bin/bash
# Check if any patches are required
/usr/sbin/softwareupdate -l > /tmp/check_sw_up.tmp
# Test if any are Security patches or just normal patches
MAC_sec=`cat /tmp/check_sw_up.tmp | grep "*" | grep -i Security | wc -l`
MAC_needed=`cat /tmp/check_sw_up.tmp | grep "*" | wc -l`
#
if [[ $MAC_sec -gt 0 ]] ; then
        echo "SW_Updates CRITICAL: "$MAC_needed "packages available for upgrade ("$MAC_sec" critical updates)"
        rm /tmp/check_sw_up.tmp
        exit 2
fi
if [[ $MAC_needed -gt 0 ]] ; then
        echo "SW_Updates WARNING: "$MAC_needed "packages available for upgrade"
        rm /tmp/check_sw_up.tmp
        exit 1
fi
#
echo "SW_Updates OK: No updates available"
rm /tmp/check_sw_up.tmp
exit 0
```

``` bash
define service{
        use                             local-service
        host_name                       HOSTNAME
        check_period			once-a-day-at-8
        service_description             Updates Required - softwareupdate
        check_command                   remote_check_sw_up_mac
        notifications_enabled   0
        }
```
##### Account Passwd Expiry
###### Edit the sudoers file and allow nagios to execute the chage command
``` bash
nagios ALL = NOPASSWD: /usr/bin/chage -l * 
```
###### Download and configure plugin
``` bash
# Ubuntu: 
apt-get install libmonitoring-plugin-perl libnagios-object-perl libnagios-plugin-perl
cd /usr/local/nagios/libexec && wget https://raw.githubusercontent.com/elio78/nagios/master/check_passwd_expiration.pl && mv check_passwd_expiration.pl check_passwd && chmod +x check_passwd
# Test
su - nagios
/usr/local/nagios/libexec/check_passwd
```
``` bash
# CentOS:
yum -y install perl-Nagios-Plugin
# Edit the sudoers file and comment out "Defaults    requiretty"
vi /usr/local/nagios/libexec/check_passwd
# replace line 1 with 
#!/usr/bin/perl -w
no warnings;
no warnings 'all';

cd /usr/local/nagios/libexec && wget https://raw.githubusercontent.com/elio78/nagios/master/check_passwd_expiration.pl && mv check_passwd_expiration.pl check_passwd && chmod +x check_passwd
# Test
su - nagios
/usr/local/nagios/libexec/check_passwd
```

``` bash
define service{
        use                             generic-service
        host_name                       HOSTNAME
        check_period			once-a-day-at-8
        service_description             Passwd Expiry
        check_command                   check_by_ssh!/usr/local/nagios/libexec/check_passwd -w 14 -c 3
        }
```