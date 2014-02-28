### SSH Port Change:

* yum install nano
* cp /etc/ssh/sshd_config /etc/ssh/sshd_config_backup
* vi /etc/ssh/sshd_config
* # Port 22 => Port (Newportnumber)

* killall -HUP sshd 
* netstat -nltp | grep sshd
* (Firewall is active) ufw allow (Newportnumber)/tcp

***
