# Frekans Radio — TODO

## 1. Dünya radyolarını keşfetme ve arama
- [x] Dünya genelinden internet radyolarını açık radyo dizini üzerinden göster.
- [x] Ana kategori listesinde şu türleri ayrı ve görünür biçimde sun: `80s`, `90s`, `Country`, `Synthwave`, `Darkwave`.
- [x] İstasyonları ada, ülkeye ve türe göre arama ve filtreleme olanağı sağla.

## 2. Oynatıcı ve kesintiye dayanıklılık
- [x] Oynat, duraklat, ses düzeyi ve istasyon bilgileri içeren bir oynatıcı sun.
- [x] Sayfa/kategori görünümü değişse de aynı oynatıcıyı ve seçili istasyonu koru.
- [x] Akış veya ağ bağlantısı kesildiğinde otomatik yeniden bağlanmayı ve erişilebilir alternatif yayın adresine geçmeyi uygula.
- [x] Gerçek zamanlı yayın kesintilerinin tamamen önlenemeyeceği sınırını arayüzde veya README’de açıkla.

## 3. Favoriler
- [x] Kullanıcının favori istasyonlarını kaydetmesine ve yeniden açmasına izin ver.
- [x] Favorileri hesap gerektirmeden cihazda kalıcı sakla.

## 4. Kurulabilir ve çevrimdışı çalışabilen PWA
- [x] PWA manifesti, uygulama ikonları ve servis çalışanı ile ana ekrana kurulabilir uygulama sun.
- [x] Uygulama kabuğunu ve temel arayüzü çevrimdışı kullanım için önbelleğe al.
- [x] Canlı radyo sesinin çevrimdışı dinlenemediğini açıkça belirt; canlı ses akışını önbelleğe alma.

## 5. Görsel kalite ve kullanılabilirlik
- [x] Mobil öncelikli, koyu temalı, Spotify benzeri cilalı uygulama görünümü oluştur.
- [x] Özgün kategori görselleri, okunaklı istasyon kartları ve belirgin oynatıcı kontrolleri kullan.
- [x] Masaüstü ve mobil ekranlarda içerik taşması olmadan çalış.

## 6. GitHub’a hazır kaynak teslimi
- [x] Kaynak kod, PWA varlıkları, çalıştırma/build yönergeleri ve radyo API’si kaynak bilgisi README’de bulunsun.
- [x] Proje bağımlılıkları sabitlensin; `npm run build` başarılı olsun.
- [x] Kod deposuna özel anahtar veya kullanıcı sırrı eklenmesin.

## 7. iPhone / iOS kullanımı
- [x] Safari → Paylaş → Ana Ekrana Ekle kurulum adımlarını uygulama içinde ve README'de sun.
- [x] Çentik ve ana ekran alt çubuğu güvenli alanlarını koru; dokunmatik kontrolleri en az 44 piksel yap.
- [x] İlk oynatmayı kullanıcı dokunmasıyla başlat; tek kalıcı HTML audio öğesi ve desteklenen Media Session kontrolleri kullan.
- [x] iOS ses yüksekliğinin telefonun fiziksel/Denetim Merkezi kontrolleriyle ayarlandığını bildir.
- [x] iOS arka plan/ekran kilidi sesinin sürüm ve sistem koşullarına bağlı olduğunu; gerçek cihaz testi yapılmadığını dürüstçe belirt.

## Mevcut kanıt ve sınırlar

`npm test`: iki test dosyasında 10 başarılı test. `npm run build`: TypeScript kontrolü ve Vite üretim derlemesi başarılı; manifest, servis çalışanı, ikon ve yerel görseller çıktı içinde doğrulandı. Tür başına bir örnek gerçek yayın 30 Kasım 2026'da HTTP 200 ve `audio/mpeg` verisi döndürdü. 258 gerçek istasyonun tümünün sürekli erişilebilir olduğu iddia edilmiyor.

Kod tabanlı ve HTTP doğrulaması yapıldı; tarayıcı görsel otomasyonu ve gerçek iPhone/ekran kilidi testi yapılmadı. GitHub hesabına aktarım ve internet yayını ayrı kullanıcı işlemleridir; hazır kaynak kod bu işlemlerin tamamlandığı anlamına gelmez.
