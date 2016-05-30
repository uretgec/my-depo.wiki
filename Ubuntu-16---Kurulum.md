1 Nginx Son Sürüm Kurulumu
sudo -s
nginx=stable # use nginx=development for latest development version
Ubuntu Sürümü Adı: Xenial (https://launchpad.net/~nginx/+archive/ubuntu/development)
add-apt-repository ppa:nginx/$nginx
apt-get update
apt-get install nginx

1.1. Nginx Konfigrasyonu

2 Redis Kurulumu
apt-get install build-essential tcl
cd /tmp
wget http://download.redis.io/releases/redis-stable.tar.gz
tar xzvf redis-stable.tar.gz
cd redis-stable
make
make test
sudo make install

2.1. Redis Konfigrasyonu

Selected config:
Port           : 6379
Config file    : /etc/redis/6379.conf
Log file       : /var/log/redis_6379.log
Data dir       : /var/lib/redis/6379
Executable     : /usr/local/bin/redis-server
Cli Executable : /usr/local/bin/redis-cli
Is this ok? Then press ENTER to go on or Ctrl-C to abort.
Copied /tmp/6379.conf => /etc/init.d/redis_6379


sudo mkdir /etc/redis
sudo cp /tmp/redis-stable/redis.conf /etc/redis
sudo nano /etc/redis/redis.conf

Dosya içindeki değişiklikler:
supervised systemd (Devamlı çalışması için)
dir /var/lib/redis
requirepass foobared (güvenli şifre -  echo "digital-ocean" | sha256sum )
daemonize yes

Systemd ye eklemek için:
sudo nano /etc/systemd/system/redis.service dosyasını oluştur ve içine:

[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
Type=forking
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli shutdown
Restart=always
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target

Redis Kullanıcı + Grup Oluşturma ve Yetkilendirme:
sudo adduser --system --group --no-create-home redis
sudo mkdir /var/lib/redis
sudo chown redis:redis /var/lib/redis
sudo chown redis:redis /var/log/redis_6379.log
sudo chmod 770 /var/lib/redis


systemctl start redis
systemctl enable redis

3 MariaDB Kurulumu
sudo apt-get install mariadb-server
mysql_secure_installation

Tüm sorulara Y cevabı veriliyor. Yeni bir şifre giriliyor root kullanıcısı için.

4 Nodejs Kurulumu (https://github.com/nodesource/distributions#debinstall)
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs

# Using Debian, as root
curl -sL https://deb.nodesource.com/setup_6.x | bash -
apt-get install -y nodejs

