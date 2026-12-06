# FIRST arayüzü ve INTO mentorluk — PR önerisi

Durum: **İnceleme için öneri.** Bu belge ürün veya teknik kararların kabul edildiği ya da özelliklerin uygulandığı anlamına gelmez. Uygulama kodu içermez.

## Dayanak ve hedef

Ali'nin isteği doğrultusunda FIRST'in mevcut arayüzünü tamamlama yönünü ve INTO'nun ilk ürün akışını netleştirmek için hazırlanmıştır. FIRST'te ekran ve ortak UI altyapısı mevcuttur; burada sıfırdan arayüz yapımı önerilmiyor. INTO'da genel kapsam tanımlıdır, ancak görüşme, ücretlendirme ve öneri ayrıntıları henüz karara bağlanmamıştır.

Kaynaklar: [FIRST README](https://github.com/caglarkc/4-product-one-community/blob/main/FIRST/README.md), [FIRST tasarım dili](https://github.com/caglarkc/4-product-one-community/blob/main/FIRST/tasarim-dili.md), [INTO README](https://github.com/caglarkc/4-product-one-community/blob/main/INTO/README.md), [ürün sınırları](https://github.com/caglarkc/4-product-one-community/blob/main/.agent/skills/cross/product-boundaries/SKILL.md).

## INTO ürün yönü: ihtiyaçtan başla, projeyi bağla

Önerim, kullanıcıya iki açık giriş sunmak:

1. **Projem için mentor:** Öğrenci veya takım ihtiyaç duyduğu desteği, proje aşamasını, hedef zamanı ve ücretli/gönüllü tercihini anlatır. Varsa FIRST'teki aynı projeye referans verir; ikinci bir proje kaydı oluşturmaz.
2. **Kendi gelişimim için mentor:** Birey hedefini, alanını ve bütçesini anlatır. Mevcut ürün kuralına göre bu yol yalnız ücretlidir.

İki yolda da kullanıcıya uygun mentorlar gerekçesiyle gösterilebilir; isteyen kişi mentor kataloğunu ayrıca tarayabilir. İlk sürümde açıklanabilir alan/uygunluk/bütçe kuralları yeterli olabilir. AI eşleştirmesi, doğrulanmadan vaat edilmemeli.

INTO'nun diğer yönü de korunmalı: Mentorlar uygun açık projeleri keşfedip destek teklifi gönderebilir. Öneri veya teklif, mentor ve öğrenci/takım tarafı kabul etmeden kesin görüşmeye dönüşmez. Kapalı proje bilgisi veya kodu, FIRST bağlantısı kuruldu diye otomatik açılmaz; paylaşılacak kapsamı yetkili ekip belirler.

## İlk sürüm sınırı için öneri

- İlk doğrulama için tek seferlik görüşme ve proje ihtiyacı akışına odaklanalım. Düzenli ve proje boyunca mentorluk sonraki paket olabilir.
- Ödeme altyapısı hazır değilse yalnız **gönüllü proje mentorluğu pilotu** çalışır. Ücretli kişisel gelişim akışı çalışan özellik olarak sunulmaz; istenirse gelecekteki özelliği açıklayan sayfa olarak kalır.
- Ücretli mentorluk ilk sürüme alınacaksa ödeme sağlayıcısı, iptal, görüşmeye gelmeme, iade ve şikâyet kuralları lansman kapsamının zorunlu parçasıdır. STEP'in ödeme modelinin INTO için otomatik geçerli olduğu varsayılmamalı.
- “Acil” talep, gerçekten müsait mentor ve ölçülmüş yanıt süresi yokken anında yardım garantisi gibi gösterilmemeli.
- Takvim veya uygulama içi video ilk sürüm için şart olmayabilir; kabul edilmiş randevu ve açık bir dış görüşme bağlantısı yeterli olabilir. Bu tercih gizlilik ve operasyon kurallarıyla birlikte onaylanmalı.

## Önerilen PR paketleri

Bu satırlar **gelecekte açılabilecek ayrı PR kapsamlarıdır**; şu an açılmış görev veya kabul edilmiş uygulama kararı değildir. İlk PR yalnız bu planı ve karar sorularını tartışmaya açmalıdır.

| Sıra | Paket | Somut çıktı ve kabul noktası | Bağımlılık |
| --- | --- | --- | --- |
| 1 | INTO-01 Ürün ve ekran planı | İki giriş yolu, öğrenci/mentor akış şeması, ekran taslakları, ilk sürüm sınırı ve açık kararlar | Ali'nin kapsam değerlendirmesi |
| 2 | INTO-02 Mentor profili ve proje keşfi | Uzmanlık, destek türü, zaman kapasitesi, mentorun proje bulup teklif göndermesi; görünür güven bilgisi | INTO-01 |
| 3 | INTO-03 İhtiyaç talebi ve öneri | Öğrencinin ihtiyaç formu, isteğe bağlı mevcut FIRST proje referansı, gerekçeli kısa liste ve katalog; uygun mentor yok durumları | INTO-01/02 |
| 4 | INTO-04 Kabul ve görüşme | Talep/teklif kabul-red durumları, tarih önerisi, bildirim ve görüşme bağlantısı; kabul edilmemiş talep randevu sayılmaz | INTO-03 |
| 5 | INTO-05 FIRST bağlantısı ve izin | Aynı proje kimliğine bağlantı, yetkili ekip onayı, açık/kapalı veri ayrımı; özel bilgi otomatik taşınmaz | FIRST sözleşmesi ve INTO-01 |
| 6 | INTO-06 Ücretli akış ve güven | Ödeme, iptal/iade, gelmeme, şikâyet ve gerektiğinde değerlendirme; yalnız ücretli lansman kararı verilirse | Sağlayıcı ve iş kuralları kararı |
| 7 | INTO-07 Uçtan uca kabul | Öğrenci→mentor ve mentor→proje senaryoları; yetki, başarısız eşleşme ve iptal kontrolleri | İlgili paketler |

### FIRST arayüzü için ayrı paketler

| Sıra | Paket | Somut çıktı |
| --- | --- | --- |
| 1 | FIRST-UI-01 Mevcut ekran incelemesi | Ana akışları ve mevcut bileşenleri envanterle; eksik/karışık durumları, mobil uyumu ve erişilebilirlik sorunlarını ekran referanslarıyla önceliklendir. Tasarım dilinden sapmaları kaydet. |
| 2 | FIRST-UI-02 Öncelikli akış düzeltmeleri | İnceleme sonucu seçilen ekranları mevcut token ve bileşenlerle iyileştir; proje keşfi→detay→başvuru ve hesap/mesaj gibi öncelikli akışlarda boş, yükleniyor, hata ve başarı durumlarını kontrol et. |

FIRST-UI-02'nin tam ekran listesi, FIRST-UI-01 gözlemi ve Ali'nin önceliğiyle belirlenmeli. INTO'nun arayüzüne FIRST temasını otomatik kopyalamak bir tasarım kararı değildir.

## Ali ile netleştirilecek kararlar

1. İlk pilot yalnız gönüllü proje mentorluğu mu, yoksa ücretli görüşmeler de ilk sürümde mi?
2. Mentor başvurusunda hangi bilgi ve doğrulama gerekli; kim onay verir?
3. Görüşme talebi için kabul, iptal ve yanıt süreleri ne olacak? “Acil” etiketi kullanıcıya ne vaat edecek?
4. FIRST projesini INTO'ya bağlarken yetkili kişi kim; özel bilgi hangi işlemle paylaşılır?
5. Ücretli sürüm seçilirse ödeme, iade ve platform payı nasıl işleyecek?
6. FIRST arayüzünde Ali'nin ilk görmek istediği üç kullanıcı akışı hangileri?

Bu yanıtlar gelmeden teknoloji, ortak hesap, canlı ödeme ve kesin ekran kapsamı kararlaştırılmış sayılmamalı.

