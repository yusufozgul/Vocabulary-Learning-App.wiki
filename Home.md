# Kelime Öğrenme Uygulaması

* Platform: **[iOS](https://www.apple.com/ios/ios-12/)**
* Programlama Dili: **[Swift](http://swift.org)**
* Uyumluluk: min **iOS 11**

***

Uygulama Tanımı:

Uygulama **sunucudan** çektiği kelimeleri kullanıcıya sorarak kullanıcının öğrenmesini sağladıktan sonra belirli periyotlarda bu kelimelerin test edilmesini sağlar. Bu periyotlar bir kelime öğrenildikten sonraki **gün** sonraki **hafta** sonraki **ay** ve sonraki **altı ayı** kapsar. Altı ay sonucunda bir kelimenin doğru bilinmesi ile o kelime **tamamlanmış** olarak kaydedilir. Eğer testler sırasında bir kelimenin hatalı cevaplanmasında ise test periyodu başa alınarak yeniden başlatılır. 

Uygulama **üyelik sistemi** ile çalışmakta olup öğrenme ve kayıt sistemi sadece giriş yapmış kullanıcılar taradından kullanılabilir. Giriş yapmamış olan kullanıcılar ise sadece öğrenme kısmından yararlanabilir.

Uygulamanın gelişimi için veriler **internet** ortamında tutulmaktadır. Bunun için [Firebase](https://firebase.google.com) servisi kullanılmıştır. Her kullanıcının bağımsız verileri kayıt altındadır. Giriş yapılmış cihaza kullanıcının verileri geri yüklenir. Uygulamadaki kelime havuzunun gelişimi için giriş yapmış kullanıcılara izin verilen bir **kelime ekleme** sayfası bulunmaktadır. Böylece giriş yapmış kullanıcılar uygulamaya katkı sağlayabilir.