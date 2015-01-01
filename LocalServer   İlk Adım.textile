Evimde kendime ait server hazırlıyorum. Centos ile adım attım ve aklımdakiler yap-boz-öğren şeklinde adım adım buraya yazmak amacındayım. Yazdığım şeyler yda uyguladığım yöntem ve yollar doğru olmayabilir. 

Makinamın Özellikleri: 1050 TL ye denk geldi. 
Asrock 960GM-VGS3 FX Amd 760G 1333MHz DDR3 Soket AM3+ mATX Anakart
Amd FX-4300 3.8GHz Soket AM3+ İşlemci
Frisby FC-S6040B 300W Kulplu Slim Tower mATX Kasa
Kingston HyperX Fury Black 8GB 1600MHz DDR3 Ram (HX316C10FB/8)
Seagate Desktop SSHD 1TB 3.5" 7200RPM + 8GB Hybrid SSD Sata 3.0 64Mb Sabit Disk (ST1000DX001)

Başlangıç:
Windows kullandığım için elimde hiç Linux CD si yada boot edilebilir diski bulunmuyordu. 
1 http://ftp.cc.uoc.gr/CentOS/7.0.1406/isos/x86_64/CentOS-7.0-1406-x86_64-Everything.torrent Torrentten dosya indirdim. Boyutu 6.5GB
2 Bu iso dosyasını doğal olarak diske yada USB Diske kayıt etmek gerekiyor. Bunun için unetboothin, Win32DiskImager, is2USB gibi bir yığın program yükledim bilgisayarıma ama ne yazikki başarılı olamadım. EN son Fedoranın sitesinden liveusb-creator-3.12.0-setup isimli bir program ile sorunsuz Centos 7 kurulumu yapabileceğim yazılı bir dökümana ulaştım. https://fedorahosted.org/liveusb-creator/
3 Centos iso dosyasını liveusb-creator ile açıp USB diskime yazdırdım. (NOT: iso dosyasını USB diskinin içine kopyalamayı unutmayın. Centos kurulumu sırasında iso dosyasının yolunu vermenizi isteyebilir. En başa dönmeyesiniz.)
4 LocalServer olacak makinama BIOS ayarlarından USB ile başlatmayı seçip USB mi taktım. 
5 Centos kurulum ekranı geldi. Sırası ile Centos'un sayfasındaki adımları uygulayarak (klavyeyi seçerken Turkish olanı seçin sonra üğişçö gözükmeden kullanmak zorunda kalmayasınız.)
6 Diskimi 2 ye ayırdım 350GB - 550GB şeklinde. 1.63MB gereksiz alan kaldı. Onuda feda ettim.
7 Sabit Ip adresi tanımladım cihazıma. Daha sonra kendi bilgisayarımdan SSH ile bağlanabilmek için.
8 Root parolamı ve kendime ait root yetkilerine sahip kullanıcımı oluşturdum.
9 Centos 7'de kurulum versiyonu olarak Virtualisation tools bölümündeki tüm seçenekleri işaretledim. Amacım sanallaştırma olduğu için bunu seçmek istedim. (Hayatım boyunca en fazla 3 kez Centos - 2 kezde UBUNTU kurmuşumdur. Digitalocean sağolsun 50sn de geliştirme ortamımı sağladığı için hiç bu kadar detaylı kurulum yapmamıştım.)
10 Son adım Centosun kurulumu ve o meşhur siyah ekran. 
11 Artık monitöre ihtiyacı yok serverımın. Kendi bilgisayarımdan SSH üzerinden IP, root ve parolamı yazarak giriş yapabilirim. 
