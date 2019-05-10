## Senaryo:

Uygulama yeni kelimelerin eklenmesine olanak sağlamak için giriş yapmış kullanıcılar tarafından gerekli alanların doldurulup kelime kaydedilmesine olanak sağlayacaktır. 


***


## Problem Çözümü:

Kelime eklemek için oluşturulan bir sayfada `Kelime`, `Çevirisi`, `Kategorisi`, `Kelimeyi içeren bir cümle` girdilerini sağlamak için TextField'lar mevcut. Tüm girdiler sağlandıktan sonra kaydet butonuna tıklanılıp Kelime ekleme modeli ile iletişime geçilir. Model kullanıcının giriş yapıp yapmadığını doğruladıktan sonra API servis ile iletişime geçer. İşlem sonucunda ekrana bir bilgilendirme kartı ile sonuç gösterilir. İşlemin olumlu olması ile sayfa yeni kelime eklemeye hazır hale getirilir.
