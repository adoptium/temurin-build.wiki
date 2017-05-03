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
# Download [check_zypper.sh](https://github.com/teamix/monitoring-plugins/blob/master/check_zypper.sh) to the machine in its plugin folder /usr/local/nagios/libexec.
# Rename it to check_zypper and make it executable by nagios (chmod +x check_dnf)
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