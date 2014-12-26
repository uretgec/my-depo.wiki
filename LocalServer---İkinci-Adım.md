LocalServer'ın artık hazır. Sanallaştırma yapmam için bekliyor. Ama öncesinden yapılacaklar var. 

1 Hemen htop kurulumu. http://www.dreamcreative.net/2013/07/install-htop-in-centos/
cd /tmp
wget http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm
rpm -Uhv rpmforge-release*.rf.x86_64.rpm
yum install htop

2 SSH portunu değiştirmek. Centos 7 de biraz değişmiş. sshd_config dosyasından direkt değiştirebilirken şimdi firewalld ile ilgili porta izin vermek gerekiyor.

cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.orig
nano /etc/ssh/sshd_config
Port ****
ListenAddress LocalIpAddress:**** (Sadece bu local ipden girşe ve bu porta izin vermek istiyorum)

semanage port -a -t ssh_port_t -p tcp 2292
semanage port -l | grep ssh
Çıktısı: ssh_port_t                     tcp      ****, 22
systemctl restart sshd.service

firewall-cmd --permanent --zone=public --add-port=****/tcp
firewall-cmd --reload
ss -tnlp|grep ssh
Çıktısı: LISTEN     0      128                       *:2292                     *:*      users:(("sshd",2786,3)) (Tekl satır olması lazım. Çünkü sshdconfig dosyasında tek bir ip tanımladık. Eğer tanımlamasaydı 2 adet *.** ve ::.** şeklinde 2 adet listen listesi çıkacaktı. )

Dışarıdan bağlanmak için komut: 
ssh -p **** root@IPADDRESS


Bundan sonra sırasıyla root kullanıcı adını değiştirmek - ssh port değişikliği - ssh key tanımlama - v.b. ayarlarının yapılmasını bitirdikten sonra OpenVZ kurulum denemelerine başlayacağım.