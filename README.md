# DEPO

%100 çevrimdışı (offline) çalışan, hiçbir sunucuya veya dış servise veri göndermeyen çalışma planı, odak zamanlayıcısı ve hedef-gerçekleşme takip uygulaması. Android APK olarak paketlenmeye uygun modüler web yapısıyla hazırlanmıştır.

## Özellikler
- **%100 Offline:** Harici API, CDN veya telemetri yoktur; veriler cihaz içi `localStorage` alanında saklanır.
- **1g / 7g / 30g Hedef & Gerçekleşme:** Günlük, haftalık ve aylık hedeflerle gerçekleşen süreleri ve yüzde oranlarını gösterir.
- **Ders Bazlı Özet:** Seçili dönemlerde derslerin gerçekleşen ve planlanan süre dağılımını sunar.
- **Odak Zamanlayıcı:** 45, 25, 15 dakika ve özel süre seçenekleriyle çalışır; bittiğinde oturumu kaydeder.
- **Geçmiş / Bugün / Gelecek:** Kayıtları tarihe göre filtreleme, tamamlama ve silme.
- **JSON Yedekleme:** Tüm verileri yerel JSON dosyası olarak dışa aktarma ve içe yükleme.

## Yapı
- `index.html`: Sayfa ve arayüz yapısı
- `style.css`: Koyu tema ve yerleşim stilleri
- `app.js`: Zamanlayıcı, hesaplama ve `localStorage` / JSON mantığı
