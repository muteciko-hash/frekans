# Frekans Radio

**Dünyanın radyoları. Senin frekansın.** iPhone’da ana ekrana eklenebilen, Türkçe arayüzlü bir internet radyo PWA’sı. React, TypeScript ve Vite ile geliştirilmiştir. Spotify benzeri koyu, müzik odaklı arayüz özgün tür kapaklarıyla tamamlanır; Spotify hesabı veya API’si kullanmaz.

## Neler yapar?

80s, 90s, Country, Synthwave ve Darkwave radyolarını Radio Browser’ın gerçek dünya kataloğundan bulur. İstasyon adına ve ülkeye göre filtreleyebilirsin. Favoriler ve son dinlenenler bu cihazdaki tarayıcı depolamasında saklanır; hesap veya sunucu veritabanı gerekmez. Tarayıcı verilerini temizlemek bu kayıtları siler, cihazlar arasında otomatik eşitleme yoktur.

Tek kalıcı ses öğesi sayesinde kategoriler/favoriler arasında geçiş yapmak yayını yeniden başlatmaz. Oynatıcı MP3/AAC ve Safari’de yerel HLS yayınlarını destekler. Yerel HLS desteği olmayan uygun tarayıcılarda `hls.js` gerektiğinde yüklenir.

258 gerçek istasyon içeren başlangıç kataloğu 30 Kasım 2026’da resmi dizinden alınmıştır. API erişilebilirken canlı katalog sorgulanır; yakın sorgular sınırlı süre önbellekten gelebilir. API erişilemezse kayıtlı katalog veya başlangıç kataloğu kullanılır ve bu durum arayüzde belirtilir. Genel keşif görünümü her türden en çok 100 eşleşmeyi birleştirir; bir türe girerek o türün API sayfaları arasında ilerleyebilirsin. İstasyonlar ve yayın adresleri zamanla değişebilir.

## iPhone’a kurulum

PWA’yı HTTPS üzerinden yayımla ve asıl site bağlantısını **Safari’de** aç. Manus içindeki gömülü önizleme yerine Safari’de siteyi açman gerekir.

1. Safari’de **Paylaş** menüsünü aç.
2. **Ana Ekrana Ekle** seçeneğine dokun.
3. Görünüyorsa **Web Uygulaması Olarak Aç** seçeneğini etkinleştir ve **Ekle**’ye dokun.
4. Ana ekrandaki Frekans ikonunu açıp bir istasyonun oynat düğmesine dokun.

İlk ses oynatımı iOS’un kullanıcı etkileşimi şartı nedeniyle otomatik başlatılmaz. Ses yüksekliğini iPhone’un fiziksel ses tuşlarından veya Denetim Merkezi’nden ayarla. iOS’ta bir web kaydırıcısının ses çıkışını kontrol ettiği varsayılmaz. Masaüstünde uygulama içi ses kaydırıcısı vardır.

Uygulama `viewport-fit=cover` ve güvenli alan dolguları ile çentik ve alt ana ekran çubuğunu dikkate alır. Küçük ekranlarda mini oynatıcı ve dokunmatik alt gezinme kalıcıdır. Media Session destekleniyorsa istasyon bilgisi ve oynat/duraklat eylemleri sistemin medya kontrollerine aktarılır.

**Gerçek iPhone/ekran kilidi testi henüz yapılmadı.** Arka plan sesi iOS sürümü, sistem kesintileri, pil/ağ koşulları ve yayın sunucusuna bağlıdır. Bir PWA’ya yerel App Store uygulaması seviyesinde arka plan yürütme garantisi verilemez. Arka planda ağ koparsa JavaScript yeniden bağlanma zamanlayıcıları askıya alınabilir; uygulamaya dönünce kurtarma denenir.

## Kesintiye karşı davranış

Oynatıcı bekleme/durma olaylarını ve gerçek oynatma ilerlemesini izler. Yaklaşık 15 saniyelik bekleme sonrası sınırlı üstel gecikmeyle yeniden bağlanır. Bir yayın adresi tükenirse **aynı istasyonun** diğer HTTPS yayın adresini dener; sonra istasyon UUID’siyle güncel adresi bir kez sorgular. Başka bir radyo istasyonuna sessizce geçmez. Her istasyonun alternatif adresi olmayabilir.

Kullanıcı duraklatmışsa bağlantı geldiğinde otomatik ses başlatılmaz. `NotAllowedError` alınırsa yeniden deneme döngüsü yerine kullanıcıya oynata dokunması söylenir. Yeniden bağlanma, akışlar arasındaki sessizliği veya internet/radyo sunucusu kesintilerini tamamen ortadan kaldırmaz. Bu uygulama **kesintisiz yayın garantisi vermez**.

## Çevrimdışı kullanım

Üretim derlemesi servis çalışanı ve web manifesti üretir. Uygulama kabuğu, JavaScript/CSS, ikonlar, tür görselleri ve başlangıç kataloğu önbelleğe alınır. Böylece ilk başarılı çevrimiçi açılış ve önbellekleme sonrası arayüz/favoriler çevrimdışı açılabilir. **Canlı radyo sesleri önbelleğe alınmaz ve internet olmadan dinlenemez.** Güncelleme hazır olduğunda uygulama yenileme teklif eder; kabul edildiğinde mevcut ses durdurulur.

Servis çalışanı geliştirme modunda devre dışıdır. PWA kurulumu/çevrimdışı davranışını `npm run build` çıktısı üzerinden HTTPS’te veya localhost’ta dene. `file://` ile index.html açmak veya ZIP’i telefonda açmak uygulamayı kurmaz.

## Çalıştırma

Node.js 22 ve npm 10 önerilir. Projeyi klonladıktan sonra:

```bash
npm ci
npm run dev
```

Geliştirme sunucusu 3000 numaralı portta açılır. Kontrol ve üretim derlemesi:

```bash
npm run check
npm test
npm run build
npm run preview
```

Yayımlanacak statik dosyalar `dist/` klasörüne çıkar. API anahtarı gerekmez. Dış radyo akışları doğrudan istasyonlara bağlanır; proxy sunucusu veya Manus altyapısı zorunlu değildir. Üçüncü taraf yayınların TLS, codec, coğrafi kısıt ve sunucu erişim problemleri olabilir. Yalnızca HTTPS yayın adresleri katalogda tutulur.

## GitHub ve yayınlama

Kaynak proje standart bir Git deposuna yüklenebilir. `node_modules`, `dist` ve `.env` dosyaları depodan hariçtir. `package-lock.json` ve `public/` içindeki özgün görseller/ikonlar dahil edilmelidir. Projeyi GitHub’a bağlamak, uygulamayı internette yayımlamakla aynı şey değildir.

Alan adı kökünde çalışan bir statik host için normal `npm run build` kullan. Manus’un Publish işlemi veya `dist/` içeriğini HTTPS sunan bir statik host bu PWA’yı çalıştırabilir.

GitHub Pages projesi `/repo-adi/` gibi bir alt yolda çalışacaksa:

```bash
VITE_BASE_PATH=/repo-adi/ npm run build
```

Manifest, servis çalışanı, görsel ve seed adresleri bu alt yola uyarlanır. Üretilen `dist/` içeriğinin tamamını GitHub Pages yayın dalına aktar ve Pages ayarlarında o dalı seç. Bu projeye otomatik Pages yayını yapan GitHub Actions iş akışı eklenmemiştir; gerekirse GitHub tarafında ayrı yapılandırılır. Özel bir GitHub deposunda Pages kullanılabilirliği GitHub hesabının planına bağlıdır.

## Yapı

`src/App.tsx` gezinme, keşif, filtreler ve oynatıcı arayüzünü bağlar. `src/hooks/useRadioPlayer.ts` ses motorunu, iOS kurallarını ve kurtarmayı yönetir. `src/hooks/useLibrary.ts` cihazdaki favorileri ve geçmişi saklar. `src/lib/radio-api.ts` aynaları, aramayı ve katalog önbelleğini yönetir. `src/lib/artwork.ts` yerel tür görsellerini tanımlar. `public/` ikonları, görselleri ve gerçek başlangıç kataloğunu taşır. `vite.config.ts` kurulabilir üretim PWA’sını oluşturur.

Başlangıç kataloğunu yenilemek için:

```bash
node scripts/refresh-catalog.mjs
```

## Kaynaklar ve haklar

İstasyon verisi [Radio Browser](https://www.radio-browser.info/) topluluk kataloğundan gelir. [Resmi API dokümantasyonu](https://docs.radio-browser.info/) ve [ayna kullanım yönergeleri](https://api.radio-browser.info/) izlenir. Katalog verisi kamuya açık kullanım için sunulur; istasyonların ses yayınları ve içerikleri ilgili yayıncıların sorumluluğundadır. Bu uygulama yayın kaydı/indirmesi yapmaz. Tür görselleri uygulama için üretilmiştir; resmi radyo logoları değildir.

[iPhone ana ekran web uygulaması kurulumu — Apple](https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios), [iOS arka plan HTML audio sorunu — WebKit](https://bugs.webkit.org/show_bug.cgi?id=198277) ve [Media Session — MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaSession) teknik bağlamı sağlar. Kullanılan açık kaynak paketlerin kendi lisansları geçerlidir.
