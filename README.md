# AK Barber

Berber salonları için taktil, görsel ağırlıklı ve erişilebilir statik web sitesi şablonu.

**Canlı demo:** https://ak-hosting.github.io/ak-barber/<br>
**Lisans:** MIT

> AK Barber kurgusal bir demo markasıdır. Gerçek salon, fiyat veya randevu sistemi değildir.

## Özellikler

- Ceviz, krem ve pirinç tonlarında bağımsız atölye estetiği
- Mevcut Unsplash berber görselleri korunmuştur
- Kişisel bilgi istemeyen yerel ziyaret planlayıcısı
- Harici UI kütüphanesi, font, analiz veya form gönderimi yok
- Mobil menü ve GitHub Pages uyumu

## Yerel kullanım

    python3 -m http.server 8000

Kontroller:

    npm test
    npm run lint
    npm run build

Görsel kaynakları ASSETS.md dosyasında belgelenmiştir. Üretime uyarlarken hizmet, ücret, süre, adres ve çalışma saatlerini doğrulanmış bilgilerle değiştirin. Gerçek randevu sistemi eklenecekse veri koruma, onay, güvenlik ve açık gönderim durumu ayrıca uygulanmalıdır.
