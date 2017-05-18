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
###### Download [check_yum.py](https://github.com/HariSekhon/nagios-plugins/blob/master/check_yum.py) to the machine in its plugin folder /usr/local/nagios/libexec.
###### Rename it to check_yum and make it executable by nagios (chmod +x check_yum)
###### Specify the *USERNAME* to login as and which ssh key to use
###### Ensure the key has been added to the Nagios server and the nagio user has access to it
``` bash
define service{
        use                             generic-service
        host_name                       HOSTNAME
        check_period			once-a-day-at-8
        service_description             Updates Required - YUM
        check_command                   check_ssh_yum!*USERNAME*!/usr/local/nagios/etc/ssh_keys/*NAMEofKEY.key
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
###### Make it executable by nagios (chmod +x check_dnf)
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