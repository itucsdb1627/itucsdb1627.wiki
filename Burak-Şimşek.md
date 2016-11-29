# Ara Aşama 2
baglantilar.html sayfasının ekran görüntüsü eklendi. Bu sayfada Sosyal Medya sitesindeki bağlantı kurulan kişiler bulunacaktır.
![baglantilar.html(ScreenShot)](https://s16.postimg.org/5nebf62z9/dbdeneme.png)

#ARA AŞAMA 4
Bu aşamada Varlıkların eklenme,silinme,güncellenme ve aranma fonksiyonları gerçeklendi.Ekran görüntüleri aşağıya yüklendi.

![Varlık Ekleme](https://s13.postimg.org/smz578dxj/image.png)
    
  Ekleme Yapıldı

![Varlık Silme](https://s21.postimg.org/kmqwn8e1j/image.png)
     
 Silme Yapıldı

![Varlık Arama](https://s14.postimg.org/bhc9lfhtt/image.png)
     
 Arama Yapıldı

![Varlık Güncelleme](https://s15.postimg.org/f8339vkxn/image.png)
     
 Güncelleme Yapıldı

![Varlıkların Görüntülenmesi](https://s11.postimg.org/x5al301ar/image.png)
     
 Son Durum


# ARA AŞAMA 5
# ARA AŞAMA 5

Bu aşamada bir önceki aşamada yarattığımız tablonun dışında 2 tablo daha yaratmamız gerekiyordu. İlk aşamada yaratmış olduğum maindata tablosuna iki kolon eklenerek id,email,şifreden,isim,soyisim 'den oluşan geliştirilti.Ayrıca FriendRequest ve FriendList adlı tablolar oluşturuldu ve bu tablolara ait gerekli işlemler yapıldı. Bu tablolar kısaca kullanıcı girişi yapıldıktan sonra o kullanıcının arkadaş olma isteği gönderdiği kişilerin id lerini ve arkadaşlarının id ve title larını tuttukları tablolar olarak tasarlandı. Bu tablolar aracılığı ile /bağlantılar sekmesinde bir sosyal medyanın içermesi gereken arkadaş ekleme-çıkarma-güncelleme içerikleri sağlanmış oldu.

![](https://s3.postimg.org/m5l8xcur7/1_arkadas_istekleri.png)

Yukarıdaki fotoğrafta bağlantılar sekmesine giren kullanıcı arkadaş olabileceği kişileri görmekte onlara arkadaşlık isteği gönderebilmekte ve kendisine ulaşan arkadaş isteklerini görebilmektedir.

![](https://s15.postimg.org/53f4wdct7/2_baglantikurulduktan_sonra.png)

Burada ise kullanıcı görmüş olduğu  bağlantı isteklerini kabul ettiği durum görülmektedir. Kullanıcı tarafından kabul edildiğinde , FriendList tablosuna varlık eklenirken,FriendRequest tablosundan varlık silinmektedir. Kullanıcı aynı zamanda isteği reddetmesi durumunda da Varlık FriendRequest ten silinecektir. 

![](https://s16.postimg.org/47l6mk0ol/3_arkadassilmeden_nce.png)

Kullanıcı aynı şekilde bir çok isteği onaylayabilir ya da reddebilir. Alttaki fotoğrafta ise Arkadaş tablosundan silme yapma gösterilmiştir. Arkadaş Sil tuşu ile FriendList tablosundan o değere ait satırı silebilir.

![](https://s11.postimg.org/ya01unt8z/image.png)

Son olarak kullanıcı arkadaşının ünvanını değiştirerek FriendList üzerinde güncelleme yapabilir. Ayrıca FriendRequest ve FriendList tabloları Maindata tablosuna bağlanmışlardır.