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
``` bash
# Download [check_yum.py](https://github.com/HariSekhon/nagios-plugins/blob/master/check_yum.py) to the machine in its plugin folder /usr/local/nagios/libexec.
# Rename it to check_yum and make it executable by nagios (chmod +x check_yum)
# Specify the *USERNAME* to login as and which ssh key to use
# Ensure the key has been added to the Nagios server and the nagio user has access to it
define service{
        use                             generic-service
        host_name                       HOSTNAME
        service_description             Updates Required - YUM
        check_command                   check_ssh_yum!*USERNAME*!/usr/local/nagios/etc/ssh_keys/*NAMEofKEY.key
        notifications_enabled   0
        }
```
##### DNF
``` bash
# Requires that ruby is installed on the machine
# Download [check_dnf.rb](https://github.com/nikkolasg/check_dnf/blob/master/check_dnf.rb) to the machine in its plugin folder /usr/local/nagios/libexec.
# Rename it to check_dnf and make it executable by nagios (chmod +x check_dnf)
# Specify the *USERNAME* to login as and which ssh key to use
# Ensure the key has been added to the Nagios server and the nagio user has access to it
define service{
        use                             generic-service
        host_name                       HOSTNAME
        service_description             Updates Required - DNF
        check_command                   check_ssh_dnf!*USERNAME*!/usr/local/nagios/etc/ssh_keys/*NAMEofKEY.key
        notifications_enabled   0
        }
```
##### Zypper
``` bash
# Create a new file check_zypper in the machine in its plugin folder /usr/local/nagios/libexec.
# Make it executable by nagios (chmod +x check_dnf)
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

``` bash
# Specify the *USERNAME* to login as and which ssh key to use
# Ensure the key has been added to the Nagios server and the nagio user has access to it
define service{
        use                             generic-service
        host_name                       HOSTNAME
        service_description             Updates Required - zypper
        check_command                   check_ssh_zypper!*USERNAME*!/usr/local/nagios/etc/ssh_keys/*NAMEofKEY.key
        notifications_enabled   0
        }
```

##### softwareupdate - MAC
``` bash
# Create a new file check_sw_up in the machine in its plugin folder /usr/local/nagios/libexec.
# Make it executable by nagios (chmod +x check_sw_up)
#!/bin/bash
# Test for patches required
MAC_sec=`/usr/sbin/softwareupdate -l | grep "*" | grep -i Security | wc -l`
MAC_needed=`/usr/sbin/softwareupdate -l | grep "*" | wc -l`

if [[ $MAC_sec -gt 0 ]] ; then
        echo "SW_Updates CRITICAL: "$MAC_needed "packages available for upgrade ("$MAC_sec" critical updates)"
        exit 2
fi
if [[ $zypper_needed -gt 0 ]] ; then
        echo "SW_Updates WARNING: "$MAC_needed "packages available for upgrade"
        exit 1
fi

echo "SW_Updates OK: No updates available"
exit 0
# Ensure the following command is enabled in /usr/local/nagios/etc/nrpe.cfg.d/common.cfg
command[check_sw_up]=/usr/local/nagios/libexec/check_sw_up

define service{
        use                             local-service
        host_name                       HOSTNAME
        service_description             Updates Required - softwareupdate
        check_command                   remote_check_sw_up_mac
        notifications_enabled   0
        }

```
