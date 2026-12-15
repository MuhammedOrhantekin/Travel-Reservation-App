# Travel Reservation App

Otobüs ve uçak seferlerini arayıp koltuk seçerek rezervasyon yapmayı sağlayan Android uygulamasıdır.

## 🧭 Genel bakış
- Uygulama yolcular ve sefer yöneticileri içindir; tüm veri cihazda saklanır, sunucu gerekmez.
- Kullanıcı sefer arar, koltuğunu seçer, yolcu ve kart bilgisini girip rezervasyonunu tamamlar.
- Kullanıcı rezervasyonlarını listeler ve iptal eder; kişisel bilgilerini ve kayıtlı kartlarını yönetir.
- Yönetici hesabı sefer ekler, düzenler ve siler.
- İlk açılışta örnek bir yönetici, bir kullanıcı ve örnek seferler yüklenir.

## 📑 İçindekiler
- [Gereksinimler](#-gereksinimler)
- [Kurulum](#-kurulum)
- [Çalıştırma](#-çalıştırma)
- [Test](#-test)
- [Proje yapısı](#-proje-yapısı)

## 📋 Gereksinimler
- Android Studio ile gelen JDK 21 (proje bu JDK ile ayarlıdır)
- Android Studio ile çalıştırmak için: Android Studio ve Android SDK 36
- Komut satırıyla çalıştırmak için: Android SDK 36, USB ile bağlı cihaz ya da emülatör (en düşük Android sürümü 24)
- Testler için: komut satırı yolu ile aynı araçlar; cihaz testleri bağlı cihaz ya da emülatör ister

## 📦 Kurulum
```sh
git clone https://github.com/MuhammedOrhantekin/Travel-Reservation-App.git
cd Travel-Reservation-App
```

## 🚀 Çalıştırma
### Android Studio ile
1. Android Studio'da proje klasörünü açın.
2. Gradle eşitlemesinin bitmesini bekleyin.
3. Bir emülatör ya da cihaz seçip uygulamayı çalıştırın.

### Komut satırıyla
```sh
./gradlew installDebug  # uygulamayı bağlı cihaza kurar
```
- Windows'ta `gradlew.bat installDebug` komutunu kullanın.
- Örnek hesaplar: `admin@test.com` (yönetici) ve `user@test.com` (kullanıcı); ikisinin şifresi `123456`'dır.

## 🧪 Test
```sh
./gradlew testDebugUnitTest       # cihazsız birim testleri
./gradlew connectedDebugAndroidTest  # cihazda çalışan testler
```

## 🗂️ Proje yapısı
- `app/`: Android uygulama modülü (kaynak kod, kaynak dosyaları, testler).
- `gradle/`: Gradle sürümü ve bağımlılık sürümleri.
