LocalServer'ın artık hazır. Sanallaştırma yapmam için bekliyor. Ama öncesinden yapılacaklar var. 

1 Hemen htop kurulumu. http://www.dreamcreative.net/2013/07/install-htop-in-centos/
cd /tmp
wget http://pkgs.repoforge.org/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm
rpm -Uhv rpmforge-release*.rf.x86_64.rpm
yum install htop

Bundan sonra sırasıyla root kullanıcı adını değiştirmek - ssh port değişikliği - ssh key tanımlama - v.b. ayarlarının yapılmasını bitirdikten sonra OpenVZ kurulum denemelerine başlayacağım.