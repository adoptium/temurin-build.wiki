#### For clients that have ICMP Disabled (ie. ping is blocked) additional configuration is required to change the way Nagios detects the client system is alive.

#### Edit the cfg file for the client
``` bash

vi /usr/local/nagios/etc/servers/*HOSTNAME*.cfg
# In the 'define host' section add the following line
check_command                   noping
# In the 'define service' section for 'PING' change the 'check_command' to:
check_command			noping
```

### Restart nagios to reload config
``` bash
/etc/init.d/nagios restart
```