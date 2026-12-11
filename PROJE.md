# Travel Reservation App

## İçindekiler
- [1. Özet](#1-özet)
- [2. Problem ve amaç](#2-problem-ve-amaç)
- [3. Kapsam](#3-kapsam)
- [4. Mimari](#4-mimari)
  - [4.1 Genel yapı](#41-genel-yapı)
  - [4.2 İstemci](#42-i̇stemci)
  - [4.3 İstemci yerel veritabanı](#43-i̇stemci-yerel-veritabanı)
  - [4.4 Oturum deposu (SessionManager)](#44-oturum-deposu-sessionmanager)
- [5. Temel akışlar](#5-temel-akışlar)
  - [5.1 Bilet satın alma](#51-bilet-satın-alma)
  - [5.2 Giriş yapma](#52-giriş-yapma)
  - [5.3 Rezervasyon iptali](#53-rezervasyon-iptali)
  - [5.4 Yönetici sefer yönetimi](#54-yönetici-sefer-yönetimi)
- [6. Teknoloji](#6-teknoloji)
- [7. Önemli tasarım kararları](#7-önemli-tasarım-kararları)
- [8. Terimler](#8-terimler)

## 1. Özet
- Bu proje, otobüs ve uçak seferlerini arayıp koltuk seçerek bilet rezervasyonu yapmayı sağlayan bir Android mobil uygulamasıdır.
- Uygulamayı bilet almak isteyen yolcular ve seferleri yöneten yöneticiler kullanır.
- Tüm veri kullanıcının cihazında tutulur; uygulama bir sunucuya bağlanmaz.

## 2. Problem ve amaç
- Yolcular farklı araç türlerindeki seferleri tek yerden arayıp karşılaştırmak ve koltuk seçerek bilet almak ister.
- Amaç, arama, koltuk seçimi, ödeme bilgisi girişi ve rezervasyon takibini tek bir mobil uygulamada toplamaktır.
- Yöneticiler için de sefer ekleme, düzenleme ve silme işlerini aynı uygulamada sunmak amaçlanır.

## 3. Kapsam
- Kullanıcı kaydı: Uygulama ad soyad, e-posta ve şifre alır; e-postanın daha önce kayıtlı olup olmadığını denetler.
- Giriş ve oturum: Uygulama e-posta ve şifreyle giriş yaptırır, oturumu açık tutar ve yöneticiyi doğrudan yönetici paneline yönlendirir.
- Sefer arama: Kullanıcı şehir listesinden kalkış ve varış seçer, tarih ve araç türünü (otobüs ya da uçak) belirler; aynı şehir iki kez seçilemez.
- Sefer listesi: Uygulama aramaya uyan seferleri saate göre sıralar ve kullanıcının günü ileri ya da geri almasına izin verir; geçmiş güne dönülemez.
- Koltuk seçimi: Uygulama otobüs ve uçak için ayrı koltuk düzeni çizer; dolu koltukları yolcunun cinsiyetine göre mavi ya da pembe gösterir ve seçilmesine izin vermez.
- Yolcu bilgisi ve ödeme: Kullanıcı yolcu bilgilerini girer, kayıtlı bir kartı seçer ya da yeni kart bilgisi yazar ve isterse yeni kartı kaydeder.
- Seyahatlerim: Kullanıcı kendi rezervasyonlarını görür ve onay penceresiyle iptal eder.
- Hesap: Kullanıcı kişisel bilgilerini, e-postasını, şifresini ve kayıtlı kartlarını yönetir; uygulamanın hakkında ve yardım ekranlarını açar.
- Yönetici paneli: Yönetici seferleri araç türüne göre süzer, yeni sefer ekler, mevcut seferi düzenler ya da onay alarak siler.
- Başlangıç verisi: Veritabanı ilk kurulduğunda bir yönetici, bir test kullanıcısı, otobüs ve uçak seferleri ile birkaç örnek rezervasyon yüklenir.

## 4. Mimari

### 4.1 Genel yapı
Uygulama tek bir Android uygulamasıdır ve cihaz dışında hiçbir servisle konuşmaz. Ekranlar kullanıcı eylemlerini alır, veriyi cihazdaki iki depodan okur ve yazar. Seferler, kullanıcılar, rezervasyonlar ve kartlar yerel veritabanında, oturum bilgisi ayrı bir küçük depoda durur.

```mermaid
flowchart LR
    A["İstemci"] -->|"kayıt ve sorgu"| B["İstemci yerel veritabanı"]
    A -->|"oturum bilgisi"| C["Oturum deposu"]
```

- **İstemci:** Kullanıcının cihazında çalışan uygulama ekranları, durum yönetimi ve veri erişim kodunu taşır.
- **İstemci yerel veritabanı:** Cihazdaki ilişkisel veritabanı kullanıcıları, seferleri, rezervasyonları ve kartları saklar.
- **Oturum deposu:** Cihazdaki anahtar-değer deposu oturum açmış kullanıcının kimliğini tutar.
- **İletişim:** İstemci veritabanına süreç içinde kayıt yazar ve sorgu gönderir; veritabanı sorgu sonuçlarını sürekli güncellenen listeler olarak geri verir.

### 4.2 İstemci
İstemci tek bir Activity (Android ekran kabı) içinde çalışır; ekranlar bu kabın içinde birbirinin yerine geçer. Kullanıcının dokunuşu bir ekrandan o ekranın ViewModel'ine (ekran durumunu tutan sınıf) gider; ViewModel repository (veri erişimini toplayan sınıf) üzerinden veritabanını sorgular ya da değiştirir ve yeni durumu ekrana geri verir. Aşağıda önce ekran katmanı, sonra onun altındaki durum ve veri katmanı anlatılır.

**Ekran katmanı**

```mermaid
flowchart TB
    A["Giriş noktası"] -->|"ilk ekran"| B["Ana navigasyon"]
    B -->|"giriş ekranları"| C["Kimlik ekranları"]
    B -->|"sekme ekranları"| D["Ana sekmeler"]
    B -->|"satın alma adımları"| E["Rezervasyon ekranları"]
    B -->|"sefer yönetimi"| F["Yönetici ekranları"]
    C -->|"kullanıcı eylemi"| G["Durum ve veri katmanı"]
    D -->|"kullanıcı eylemi"| G
    E -->|"kullanıcı eylemi"| G
    F -->|"kullanıcı eylemi"| G
```

- **Giriş noktası:** Uygulamadaki tek Activity ekranların çizimini başlatır ve navigasyonu kurar.
- **Ana navigasyon:** Uygulama açılırken oturum durumuna bakar; oturum yoksa giriş ekranını, oturum yönetici hesabına aitse yönetici panelini, değilse ana sekmeleri açar.
- **Kimlik ekranları:** Giriş ve kayıt ekranları e-posta ile şifreyi alır ve hata mesajlarını gösterir.
- **Ana sekmeler:** Alt çubuk dört sekme sunar: arama, seyahatlerim, yardım ve hesabım; hesap sekmesinden kişisel bilgi, güvenlik, kayıtlı kartlar ve hakkında ekranları ile yönetici girişi açılır.
- **Rezervasyon ekranları:** Sefer listesi, koltuk seçimi ve ödeme ekranları bu sırayla birbirine bağlanır; sefer ve koltuk numarası ekran adresiyle bir sonraki ekrana taşınır.
- **Yönetici ekranları:** Yönetici paneli seferleri listeler; sefer ekleme ve düzenleme ekranı aynı formu kullanır.

**Durum ve veri katmanı**

Bu katman "Durum ve veri katmanı" kutusunun içini gösterir.

```mermaid
flowchart TB
    A["Ekran katmanı"] -->|"kullanıcı eylemi"| B
    subgraph G["Durum ve veri katmanı"]
        B["ViewModel sınıfları"] -->|"veri isteği"| C["Repository sınıfları"]
        C -->|"sorgu ve kayıt"| D["DAO arayüzleri"]
    end
    D -->|"SQL işlemi"| E["İstemci yerel veritabanı"]
    B -->|"oturum okuma ve yazma"| F["Oturum deposu"]
```

- **ViewModel sınıfları:** Her ekran grubunun kendi ViewModel'i vardır ve ekranın durumunu StateFlow (güncellemeleri yayan durum akışı) olarak tutar; giriş, ana sayfa, sefer listesi, koltuk, ödeme, seyahatlerim, profil ve yönetici ekranlarının ayrı ViewModel'leri vardır.
- **Repository sınıfları:** Kullanıcı, sefer, rezervasyon ve kart için dört repository vardır; yazma işlemlerini arka plan iş parçacığında çalıştırır, listeleri Flow (sürekli güncellenen veri akışı) olarak geçirir.
- **DAO arayüzleri:** DAO (veritabanı sorgularını tanımlayan arayüz) her tablo için sorguları ve ekleme, güncelleme, silme işlemlerini tanımlar.
- **ViewModel fabrikaları:** Her ViewModel kendi içindeki Factory ile oluşturulur; navigasyon kodu repository'leri ve oturum deposunu bu fabrikalara verir.
- **Veri akışı:** Veritabanı bir kayıt değiştiğinde ilgili sorgu akışı yeni listeyi yayar ve ekran kendiliğinden güncellenir.

### 4.3 İstemci yerel veritabanı
Cihazdaki ilişkisel veritabanı dört tablo tutar. Veritabanı ilk oluşturulduğunda arka planda başlangıç verisini yazar. Tek bir örnek olarak uygulama boyunca paylaşılır.

```mermaid
erDiagram
    KULLANICI ||--o{ REZERVASYON : "bilet alır"
    SEFER ||--o{ REZERVASYON : "koltuk satar"
    KULLANICI ||--o{ ODEME_KARTI : "kart kaydeder"
```

- **Kullanıcı:** Veritabanı her kullanıcının e-postasını, şifresini, adını, yönetici olup olmadığını, kimlik numarasını ve telefonunu saklar; şifre düz metin olarak durur ve kayıt cihazdaki veri silinene kadar kalır.
- **Sefer:** Veritabanı her seferin kalkış ve varış şehrini, tarih ve saatini, fiyatını, araç türünü, koltuk sayısını, koltuk düzenini, firmayı, süreyi, özellik listesini ve durak listesini saklar; sefer yönetici silene kadar kalır.
- **Rezervasyon:** Veritabanı her rezervasyonda kullanıcıyı, seferi, koltuk numarasını, yolcunun adını, cinsiyetini, kimlik numarasını, e-postasını ve telefonunu, rezervasyon tarihini ve ödeme yöntemini saklar; kayıt kullanıcı iptal edene kadar kalır.
- **Ödeme kartı:** Veritabanı her kullanıcının kayıtlı kartında kart sahibi adını, kart numarasını, son dört haneyi, son kullanma tarihini ve kart türünü saklar; CVC kodunu saklamaz ve kayıt kullanıcı silene kadar kalır.
- **Bütünlük:** Tablolar arasında yabancı anahtar ya da koltuk için benzersizlik kısıtı tanımlı değildir; seferin silinmesi o seferin rezervasyonlarını silmez ve bir koltuğun dolu olduğu yalnızca ekranda denetlenir.
- **Şema kurulumu:** Şema sürüm 1'dir ve dışarı aktarılmaz; sürüm değişirse veritabanı eski veriyi silip yeniden kurulur.
- **Başlangıç verisi:** İlk kurulumda iki hesap (yönetici ve kullanıcı), otobüs ve uçak seferleri ile üç rezervasyon eklenir.

### 4.4 Oturum deposu (SessionManager)
Oturum deposu cihazdaki SharedPreferences (Android anahtar-değer deposu) üzerindeki küçük bir dosyadır. Giriş başarılı olunca kullanıcı bilgisi buraya yazılır; çıkışta dosya tamamen temizlenir. Alanlar arasında ilişki olmadığı için diyagram çizilmez.

- **Kullanıcı kimliği:** İstemci giriş yapan kullanıcının veritabanı kimliğini saklar; çıkışta silinir.
- **E-posta ve ad:** İstemci kullanıcının e-postasını ve adını saklar; kişisel bilgi ya da e-posta değişince güncellenir.
- **Yönetici bayrağı:** İstemci kullanıcının yönetici olup olmadığını saklar; açılışta hangi ekranın görüneceğini bu değer belirler.
- **Giriş bayrağı:** İstemci kullanıcının giriş yapmış olup olmadığını saklar; çıkışta silinir.

## 5. Temel akışlar

### 5.1 Bilet satın alma
Kullanıcı sefer arar, koltuk seçer, bilgileri girer ve rezervasyonu tamamlar.

```mermaid
sequenceDiagram
    participant K as Kullanıcı
    participant E as Ekran
    participant D as Durum ve veri katmanı
    participant V as İstemci yerel veritabanı
    K->>E: şehir, tarih ve araç türü seçer
    E->>D: seferleri ara
    D->>V: eşleşen seferleri sorgula
    V-->>E: sefer listesi
    K->>E: sefer seçer
    D->>V: dolu koltukları sorgula
    V-->>E: koltuk haritası
    K->>E: boş koltuk, yolcu ve kart bilgisi girer
    E->>D: ödemeyi başlat
    D->>V: rezervasyonu ekle
    D->>V: kartı kaydet (isteğe bağlı)
    E-->>K: başarı penceresi
```

- Arama, kalkış, varış, tarih ve araç türü birebir eşleşen seferleri getirir.
- Koltuk haritası dolu koltuklar değiştikçe canlı güncellenir.
- Ödeme adımı gerçek bir ödeme servisine bağlanmaz; uygulama yaklaşık iki saniye bekler ve rezervasyonu doğrudan veritabanına yazar.
- Ödeme düğmesi için kimlik numarası 11, telefon en az 10 hane olmalı; yeni kart için kart numarası 16, CVC 3 hane olmalıdır.
- Kullanıcı kayıtlı bir kart seçtiyse kart alanları istenmez; kart yalnızca yeni kart girilip kaydetme işaretlendiyse eklenir.

### 5.2 Giriş yapma
Kullanıcı e-posta ve şifresini girer; yönetici hesabı farklı bir ilk ekrana gider.

```mermaid
sequenceDiagram
    participant E as Ekran
    participant D as Durum ve veri katmanı
    participant V as İstemci yerel veritabanı
    participant O as Oturum deposu
    E->>D: e-posta ve şifreyle giriş iste
    D->>V: e-posta ve şifreyi sorgula
    V-->>D: eşleşen kullanıcı
    D->>O: oturum bilgisini yaz
    D-->>E: giriş başarılı
    E->>E: yönetici ise panel, değilse ana sekmeler
```

- Eşleşme yoksa ekran "e-posta veya şifre hatalı" mesajı gösterir.
- Kayıt ekranı e-posta ve şifre kurallarını denetler: şifre en az 6 karakter olmalı ve iki şifre aynı olmalıdır; kayıt oturum açmaz, giriş ekranına döner.

### 5.3 Rezervasyon iptali
Kullanıcı kendi rezervasyonunu iptal eder; ana akıştan farkı veritabanından kayıt silmesidir.

```mermaid
sequenceDiagram
    participant E as Ekran
    participant D as Durum ve veri katmanı
    participant V as İstemci yerel veritabanı
    E->>E: iptal onay penceresini aç
    E->>D: iptali onayla
    D->>V: rezervasyonu sil
    V-->>D: güncel rezervasyon listesi
    D-->>E: liste yenilenir
```

- İptal edilen rezervasyonun koltuğu sefer için yeniden boşalır, çünkü dolu koltuklar rezervasyon kayıtlarından okunur.

### 5.4 Yönetici sefer yönetimi
Yönetici bir seferi ekler, düzenler ya da siler; kullanıcı akışlarından farkı yalnızca sefer tablosuna yazmasıdır.

```mermaid
sequenceDiagram
    participant E as Ekran
    participant D as Durum ve veri katmanı
    participant V as İstemci yerel veritabanı
    E->>D: tüm seferleri yükle
    D->>V: seferleri tarih ve saate göre sorgula
    V-->>E: sefer listesi
    E->>D: sefer ekle, güncelle ya da sil
    D->>V: sefer kaydını yaz
    V-->>E: güncel liste
```

- Silme işlemi onay penceresiyle sorulur; araç türü sekmeleri listeyi otobüs, uçak ya da tümü olarak süzer.
- Sefer formu firma, kalkış, varış, tarih, saat, fiyat ve süre alanlarını zorunlu tutar; özellikler ve durak listesi virgülle ayrılarak yazılır.

## 6. Teknoloji
- **Kotlin:** Uygulamanın tamamı bu dille yazılmıştır.
- **Jetpack Compose (Material 3):** Ekranlar bu bildirimsel arayüz kütüphanesiyle çizilir; simge kütüphanesi de kullanılır.
- **Navigation Compose:** Ekranlar arası geçişi ve ekran adresiyle parametre taşımayı yönetir; alt sekmeler için ayrı bir iç navigasyon kullanılır.
- **Lifecycle ViewModel ve Kotlin Coroutines/Flow:** Ekran durumunu tutar ve veritabanı sonuçlarını sürekli akış olarak ekranlara taşır.
- **Room:** Cihazdaki SQLite veritabanına nesne tabanlı erişim sağlar; kod üretimi için kapt kullanılır.
- **SharedPreferences:** Oturum bilgisini tutar.
- **Gradle (Kotlin DSL):** Derleme aracıdır; hedef Android sürümü 36, en düşük sürüm 24'tür ve yayın sürümünde R8 ile küçültme açıktır.

## 7. Önemli tasarım kararları
- **Tek Activity:** Uygulamada yalnızca bir Activity vardır ve ekranlar onun içinde Composable (Compose'ta ekran parçasını çizen fonksiyon) olarak değişir.
- **Oturum bilgisi ayrı depoda:** Oturum bilgisi veritabanı yerine SharedPreferences'ta tutulur; böylece bu değerlere çok hızlı erişilir.
- **Tek veritabanı örneği:** Veritabanı uygulama boyunca tek örnek olarak oluşturulur; böylece her yerde aynı bağlantı paylaşılır.
- **Yıkıcı geçiş:** Veritabanı sürümü değişirse eski veri silinip veritabanı yeniden kurulur; bedeli, şema değişikliğinde kayıtların kaybolmasıdır.
- **Değişmez veri sınıfları:** Veri sınıfları Immutable (değişmez) olarak işaretlenir; böylece Compose veri değişmedikçe ekranı yeniden çizmez.
- **Gerçek ödeme yok:** Ödeme adımı dış bir ödeme servisine bağlanmaz; rezervasyon yalnızca yerel veritabanına yazılır.
- **Kartın son dört hanesi:** Kart kaydında son dört hane ayrıca tutulur ve kodda bunun güvenlik için yapıldığı yazılıdır; bedeli, veritabanının kart numarasının tamamını da saklamasıdır.
- **Rolün başlangıçta çözülmesi:** Açılış ekranı oturum deposundaki giriş ve yönetici bayraklarına göre seçilir; böylece yönetici ve kullanıcı farklı ekranlarla başlar.

## 8. Terimler
| Bizim ad | Standart ad | Açıklama |
|---|---|---|
| SessionManager | Session store | Oturum bilgisini cihazdaki anahtar-değer deposunda tutan sınıf. |
| Trip | Sefer | Bir otobüs ya da uçak yolculuğunun kaydı. |
| Reservation | Rezervasyon | Bir kullanıcının bir seferde tuttuğu tek koltuğun kaydı. |
| ViewModel | ViewModel | Ekranın durumunu tutan ve ekrandan bağımsız yaşayan sınıf. |
| Repository | Repository | Veri kaynağına erişimi tek yerde toplayan sınıf. |
| DAO | Data Access Object | Veritabanı sorgularını tanımlayan arayüz. |
| Flow | Flow | Veri değiştikçe yeni değer yayan akış. |
| Composable | Composable | Compose'ta bir ekran parçasını çizen fonksiyon. |
