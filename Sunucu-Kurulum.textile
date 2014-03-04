yum update 

### SSH Password Change:
* passwd
* reload sshd

### Cron: (not installed)
* yum install vixie-cron crontabs
* /sbin/chkconfig crond on
* /sbin/service crond start

<pre><code>
* * * * * - Every Minute
12 * * * * - 12th minute on the hour
0,15,30,45 * * * * - every 15 minutes
0 4 * * * - every day at 4:00am
0 4 * * 2 - every Tuesday at 4:00am
*/4 2-6 * * * - between the hours of 2:00am and 6:00am
</code></pre>

* crontab -e - Edit your crontab
* crontab -l - List
* crontab -r - Erase
* you can edit another user’s by specifying crontab -u <user> -e

* @hourly - Shorthand for 0 * * * *
* @daily - Shorthand for 0 0 * * *
* @weekly - Shorthand for 0 0 * * 0
* @monthly - Shorthand for 0 0 1 * *
* @yearly - Shorthand for 0 0 1 1 *

### SSH Port Change:

* yum install nano
* cp /etc/ssh/sshd_config /etc/ssh/sshd_config_backup
* vi /etc/ssh/sshd_config
* #Port 22 => Port (Newportnumber) => between 1025 and 65536

* killall -HUP sshd 
* netstat -nltp | grep sshd
* (Firewall is active) ufw allow (Newportnumber)/tcp

***

### Nginx:
nano /etc/yum.repos.d/nginx.repo

<pre><code>
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
</code></pre>

yum intall nginx
chkconfig nginx on

<pre><code>
# service nginx start
# service nginx stop
# service nginx restart
# service nginx status
# service nginx reload
</code></pre>

<pre><code>
Default configuration directory: /etc/nginx/
Default SSL and vhost config directory: /etc/nginx/conf.d/
Default log file directory: /var/log/nginx/
Default document root directory: /usr/share/nginx/html
Default configuration file: /etc/nginx/nginx.conf
Default server access log file: /var/log/nginx/access.log
Default server access log file: /var/log/nginx/error.log
</code></pre>

### Extras:
yum install wget
wget http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm
rpm -ihv rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm
yum install htop

wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
rpm -Uvh remi-release-6*.rpm epel-release-6*.rpm
nano /etc/yum.repos.d/remi.repo

* All enable=0 => enable=1

yum update
### Php And Extension:
yum --enablerepo=remi,remi-php55 install php-fpm php-common php-devel gcc php-pecl-apc php-cli php-pear php-pdo php-gd php-mbstring php-mcrypt php-xml 

yum install php-mysqlnd mysql-server 

<pre><code>
APC (php-pecl-apc) – APC caches and optimizes PHP intermediate code
CLI (php-cli) – Command-line interface for PHP
PEAR (php-pear) – PHP Extension and Application Repository framework
PDO (php-pdo) – A database access abstraction module for PHP applications
MySQL (php-mysqlnd) – A module for PHP applications that use MySQL databases
PostgreSQL (php-pgsql) – A PostgreSQL database module for PHP
MongoDB (php-pecl-mongo) – PHP MongoDB database driver
SQLite (php-sqlite) – Extension for the SQLite V2 Embeddable SQL Database Engine
Memcache (php-pecl-memcache) – Extension to work with the Memcached caching daemon
Memcached (php-pecl-memcached) – Extension to work with the Memcached caching daemon
GD (php-gd) – A module for PHP applications for using the gd graphics library
XML (php-xml) – A module for PHP applications which use XML
MBString (php-mbstring) – A module for PHP applications which need multi-byte string handling
MCrypt (php-mcrypt) – Standard PHP module provides mcrypt library support
</code></pre>

service mysqld start
mysql_install_db
/usr/bin/mysql_secure_installation
password: ENTER
set root password: (write unique pass)
remove anonymous users? Y
Disallow root login remotely? [Y/n] y
Remove test database and access to it? [Y/n] y
Reload privilege tables now? [Y/n] y

yum --enablerepo=epel install phpMyAdmin
wget http://sourceforge.net/projects/phpmyadmin/files/phpMyAdmin/4.1.8/phpMyAdmin-4.1.8-all-languages.tar.gz
tar
tar -zxvf phpMyAdmin-4.1.8-all-languages.tar.gz
mv phpMyAdmin-4.1.8-all-languages /home/phpmyadmin

php.ini file:
session.save_path = "/var/lib/php/session"
and create "session" CHMOD 777 folder.

### Services Start
chkconfig nginx mysqld php-fpm on

### Phalcon
yum install git
git clone --depth=1 git://github.com/phalcon/cphalcon.git
cd cphalcon/build
sudo ./install

* If build folder install throw error, try this
cd ext
phpize
./configure
make
sudo make install


nano /etc/php.ini
extension=phalcon.so
gi.fix_pathinfo=0

nano /etc/php-fpm.d/www.conf
listen = 127.0.0.1:9000 => /var/run/php-fpm.sock

service php-fpm restart