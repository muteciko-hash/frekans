# Uygulama kaynak notları

Radio Browser, internet radyolarını topluluk katkısıyla kataloglayan açık bir API sağlar. Katalogdaki isim, etiket ve yayın adresi verisinin kullanımına izin verir; ses yayınları ayrıca istasyonların kontrolündedir. Resmi kaynak: https://www.radio-browser.info/ . Araştırma tarihi: 30 Kasım 2026.

İstemci birden çok API aynası keşfetmeli, sıralamayı karıştırmalı ve hata aldığında başka aynaya geçmelidir. Tarayıcıda DNS sorgusu mümkün olmadığından `/json/servers` kullanılabilir. İstasyonlar `stationuuid` ve ülkeler standart ülke kodlarıyla saklanmalıdır. Kaynaklar: https://api.radio-browser.info/ ve https://docs.radio-browser.info/ .

Apple’ın yönergesi, Safari’de Paylaş → Ana Ekrana Ekle → varsa Web Uygulaması Olarak Aç → Ekle akışını tarif eder. Kaynak: https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios .

Standalone iOS web uygulamalarında HTML audio arka plan sorunu WebKit tarafından iOS 15.4’te düzeltilmiş olarak işaretlenmiştir. Bu, bütün sürüm/cihaz/ağ şartları altında garanti anlamına gelmez. WebAudio yerine HTML audio tercih edilir. Kaynak: https://bugs.webkit.org/show_bug.cgi?id=198277 .

Media Session API, destekleyen sistemlerde kilit ekranı/medya kontrolü meta bilgisi ve oynat/duraklat eylemleri sağlar; tarayıcı ve cihaz desteği değişebilir. Kaynak: https://developer.mozilla.org/en-US/docs/Web/API/MediaSession .

Uygulama geliştirmesinde iPhone gerçek cihaz veya kilit ekranı testi yapılmadı. Kesintisiz canlı yayın veya App Store uygulaması davranışı garanti edilmiyor.
