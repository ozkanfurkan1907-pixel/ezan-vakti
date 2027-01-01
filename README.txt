EZAN VAKTİ & İBADET — V9.0

KURULUM
- GitHub Pages: ZIP'i açın ve index.html, sw.js, manifest.webmanifest, ikonlar
  ve books klasörü dahil bütün içeriği mevcut sitenin aynı kök dizinine yükleyin.
  books klasör yapısını bozmayın. HTTPS üzerinde sayfayı açın.
- Android PWA: Chrome > menü > Ana ekrana ekle / Uygulamayı yükle.
- iPhone PWA: Safari > Paylaş > Ana Ekrana Ekle.
- İlk PWA açılışında tüm sayfa görsellerinin önbelleğe alınmasını bekleyin.
  Güncellemeyi görmek için uygulamayı kapatıp yeniden açın; gerekirse yenileyin.
  Tarayıcı verilerini silmeyin; kişisel kayıtlar yereldir.
- Ayrı Android APK: V8.2 ile aynı paket kimliği ve aynı imzaya sahiptir.
  Android 6.0+ hedeflenir; cihazda kurulum/çalıştırma testi yapılmamıştır.
  Android uygulamasındaki kitap sayfaları HTML içine gömülüdür.
- Paket, App Store'a veya GitHub'a yayınlanmış değildir.

V9
- V8.2 ana sayfa ve beşli sabit alt menü, renkler ve kart stili korunur.
- Tesbihat: 5 vakit, kısa/kapsamlı okuma, ayrı tekrar sayaçları, okundu kaydı,
  yazı büyüklüğü. Sayaçlar gün ve vakte göre saklanır.
- Âyetel Kürsî (Bakara 255), Haşr 22–24 ve Bakara 285–286, kaynak
  doğrulamalarından geçen Kur'an API verisinden doğrudan tesbihat ekranında
  gösterilir. Kaynak okunuş ve meal mevcutsa gösterilir. İlk indirmeden önce
  çevrimdışı bulunmayabilir. Haşr için kullanıcı kitapçığındaki sayfa da açılabilir.
- İşrak için güneş doğuşuna göre ayarlanabilir kişisel tahmini saat.
  Bu bir fıkhî vakit hesabı veya zamanlanmış arka plan bildirimi değildir.
- Maneviyat Kütüphanesi: İşrak Dua Okumaları 39, Musiki Seçkisi 18 orijinal
  sayfa. Orijinal görünüm, içindekiler, sayfa geçişi, büyütme, kaldığı yer ve
  favoriler; musiki için Türkçe metin görünümü, arama ve otomatik kaydırma.
  books altındaki original.pdf dosyaları kullanıcının gönderdiği asıl PDF'lerdir.
  PWA kitap sayfaları uygulama önbelleğinde; PDF dosyaları ZIP içinde ayrıca durur.
- Hatme-i Hâcegân: gönderilen kitapçık s. 24 esaslı kişisel sayaçlar.
- Elif-Ba: 28 harf için başlangıç tanıma kartları; mahreç/sesli tecvid dersi değil.
- Kur'an okuyucusu: seçili sure/cüz/sayfa sesleri (seçili kâri) için indirme ve silme.
  İndirilen sesler cihaz IndexedDB'sinde saklanır. İndirme internet gerektirir,
  CDN erişimine ve depolama kapasitesine bağlıdır. Besmele gerekli yerde dahil edilir.
  Dua ve musiki için ayrıca ses kayıtları eklenmemiştir.

İNTERNETSİZ KULLANIM
- Kur'an metni için Ayarlar > Kur'an metnini çevrimdışı kaydet.
- İndirilen/kayıtlı namaz vakitleri, yerleşik nesih fontu, kitap sayfaları,
  kişisel sayaçlar ve temel rehber çevrimdışı kullanılabilir.
- GPS ve pusula sensör/izin gerektirir; yeni konumun vakitleri internet isteyebilir.
- Bildirim yalnız uygulama çalışırken kontrol edilir; kapalı uygulamada ezan garantisi yoktur.
- Tarayıcı depolaması temizlenirse kişisel kayıtlar ve indirilen metin/sesler kaybolabilir.

KAYNAK VE DOĞRULUK
Kur'an: Al Quran Cloud (quran-uthmani), varsa tr.diyanet / tr.transliteration
ve kaynak tecvit; ses Islamic Network CDN. Ayet metni elle değiştirilmez,
besmele ayrı gösterilir; ayet numaraları ve karakter yapısı kontrol edilir.
Font: Yerleşik Noto Naskh Arabic (OFL, FONT-LICENSE.txt); Amiri Quran çevrimiçi
yüklenebilir. Mushaf hatları cihazda varsa/yüklendiyse seçilebilir.
Namaz vakitleri AlAdhan, method=13; yerel resmî Diyanet takvimiyle karşılaştırın.
Dua/tesbihat/hadis metinleri ayrıca ilmî tashih gerektirir; farklı usuller
zorunlu ibadetler olarak sunulmamalıdır. Kitapçıklar görüntü olarak korundu,
Arapça OCR ile dönüştürülmedi. Herkese açık yayın öncesi kitapçık hak sahibinden
gerekli izinleri alın.

TEST
Node otomatik regresyon: önceki 114 sure/6236 ayet mantığı, besmele ve ses sırası,
vakitler, takvim, ibadet sayacı; V9 vakit seçimi, sayaç ayrımı, iki kitap,
favori/okuma görünümü, Hâcegân, Elif-Ba ve ses indirme aralığı kontrol edildi.
PWA önbellek listesi ve APK içindeki 57 sayfa dosyası/HTML doğrulandı.
APK imzası ve paket sürümü doğrulandı. Gerçek Chromium çalıştırılamadı,
gerçek telefon, canlı API/CDN ve gerçek PWA çevrimdışı yükleme testleri yapılmadı.
Bulut eşitleme, ortak hatim sunucusu, haritada yakındaki camiler, tam tecvid/mahreç
eğitimi, iOS native/widget ve arka plan ezan bildirimleri sonraki aşamadır.
