1 Wordpress eklenti güncellemesi yaparken dikkat edilecekler:
* readme.txt dosyasına mutlaka versiyon bilgisi verilmesi.
* commit yapılırken kesinlikle mesaj bölümüne bir içerik yazılmalı. (Commit comment)
* trunk klasörü commit olunca sağ tıklayıp yeni versiyonun aktif edilmesi gerekiyor. Branch/tag kısmından yeni versiyonu yaz ve yine commit comment bölümünü doldur. Yolladığın urlnin tags/versiyon numarası şeklinde olmasına dikkat et..

- Tüm bunlar yapıldığı takdirde "pre commit hook" hatası almadan sorunsuz şekilde versiyon güncelleyebilirsiniz.