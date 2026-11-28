# ALPEREN – Android uygulama projesi

Alperen Şengün'ün Houston Rockets maçlarını, son maç istatistiklerini ve sıradaki maçını gösteren sade Android uygulaması. Kırmızı-siyah tasarım ve orta boy ana ekran widget'ı içerir.

## Derleme
1. Android Studio (Giraffe veya daha yeni) kurun.
2. Bu klasörü Android Studio ile **Open** seçeneğinden açın.
3. Gradle senkronizasyonunu tamamlayın (Android Gradle Plugin 8.7.3, SDK 35 gerekir).
4. **Build > Build Bundle(s) / APK(s) > Build APK(s)** seçin.
5. APK dosyası `app/build/outputs/apk/debug/app-debug.apk` altında oluşur.

## Veri ve notlar
- Maç fikstürü ESPN'in herkese açık NBA skor servisi üzerinden alınır.
- Alperen'in son maç kutu skoru, ESPN maç özeti içinden okunur.
- Türkiye için yayın alanında Prime Video / NBA League Pass gösterilir. Yayın hakları maçtan maça ve ülkeye göre değişebileceğinden yayın bilgisi maç günü tekrar doğrulanmalıdır.
- Ana ekran widget'ı Android'in 30 dakikalık minimum periyodik güncelleme sınırına göre yenilenir. Uygulamadaki **YENİLE** düğmesi anlık yenileme yapar.
- ESPN'in herkese açık uç noktaları resmi, garantili bir üçüncü taraf geliştirici API'si değildir; yanıt formatı değişirse uygulama güncellemesi gerekebilir.

## Proje
- Java / Android SDK
- Harici kütüphane veya veritabanı yok
- Ana ekran widget'ı: `AppWidgetProvider` + `RemoteViews`
