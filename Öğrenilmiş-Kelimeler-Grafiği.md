# Senaryo:

Kullanıcı çözdüğü bir kelime tüm testlerden başarıyla geçerek Ööğrenmiş olarak kaydedildikten sonra öğrendiği kelimelerin istediği zaman aralığına göre grafiğini görebilmeli.


***

# Problem Çözümü:

Kullanıcı açılan menüden istediği zaman aralığını seçer, `Model'e` bağlanılıp istenilen zaman aralığına ait veriler istenir. `Model` `Firebase'den` verileri alıp getirir. Bar grafiği update edilir. İstenilen zaman aralığında kaç veri varsa grafiğe dökülür.