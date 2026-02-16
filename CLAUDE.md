# CLAUDE.md - Galvo Projesi Geliştirici Rehberi

## Proje Genel Bakış

Bu proje, **ESP32 mikrodenetleyici** tabanlı bir **WiFi kontrollü servo motor sistemidir**. ESP32, bir erişim noktası (Access Point) olarak çalışır ve bağlanan istemcilere web arayüzü üzerinden servo motor kontrolü sağlar.

**Proje Adı:** Galvo
**Donanım Platformu:** ESP32
**Programlama Dili:** Arduino C++ (gömülü yazılım)
**Arayüz:** HTML/CSS/JavaScript (jQuery) tabanlı web kontrol paneli

---

## Dizin Yapısı

```
galvo/
├── .git/            # Git versiyon kontrol deposu
├── CLAUDE.md        # Bu dosya - AI asistan rehberi
├── plank.txt        # Ana Arduino sketch dosyası (servo kontrol firmware'i)
└── plank1.txt       # plank.txt'nin kopyası (yedek)
```

> **Not:** `plank.txt` ve `plank1.txt` dosyaları birebir aynıdır. Ana kaynak dosya `plank.txt`'dir.

---

## Donanım Yapılandırması

| Parametre | Değer |
|-----------|-------|
| Mikrodenetleyici | ESP32 |
| Servo GPIO Pini | 13 |
| Servo Hareket Aralığı | 0° - 180° |
| WiFi Modu | Erişim Noktası (AP) |
| WiFi SSID | `ESP_EGE` |
| WiFi Şifresi | `123456789` |
| HTTP Sunucu Portu | 80 |
| Seri Port Hızı | 115200 baud |
| HTTP Zaman Aşımı | 2000 ms |

---

## Kod Mimarisi

### Genel Yapı

Proje, standart Arduino sketch yapısını takip eder:

1. **Kütüphane dahil etme** - `WiFi.h` ve `ESP32Servo.h`
2. **Global değişkenler** - Servo nesnesi, ağ kimlik bilgileri, HTTP sunucusu
3. **`setup()`** - Seri port başlatma, servo bağlama, WiFi AP yapılandırması
4. **`loop()`** - İstemci bağlantı yönetimi, HTTP ayrıştırma, HTML yanıt üretimi, servo kontrolü

### HTTP API

- **Endpoint:** `GET /?value=<0-180>&`
- **Yöntem:** GET
- **Parametre:** `value` - Servo pozisyonu (0-180 arası tam sayı)
- **Yanıt:** Servo kontrol kaydırıcısı içeren HTML5 sayfası
- **Keep-Alive:** Desteklenir (`Connection: keep-alive` başlığı ile)

### Web Arayüzü

- **Başlık:** "EGE SELAM"
- **Kontrol:** Range slider (kaydırıcı, 0-180)
- **Geri bildirim:** Anlık pozisyon gösterimi
- **Stil:** Trebuchet MS yazı tipi, ortalanmış düzen
- **AJAX:** jQuery v3.3.1 ile asenkron servo güncellemesi

### Akış Diyagramı

```
ESP32 Başlatılır
    ↓
WiFi AP Oluşturulur (ESP_EGE)
    ↓
HTTP Sunucusu Dinlemeye Başlar (Port 80)
    ↓
İstemci Bağlanır → HTTP İsteği Ayrıştırılır
    ↓
/?value=X parametresi var mı?
    ├─ Evet → Servo X dereceye döner
    └─ Hayır → Varsayılan sayfa döndürülür
    ↓
HTML Yanıtı Gönderilir (Slider arayüzü)
```

---

## Bağımlılıklar

### Donanım Kütüphaneleri (Arduino IDE)

| Kütüphane | Açıklama |
|-----------|----------|
| `WiFi.h` | ESP32 dahili WiFi desteği |
| `ESP32Servo.h` | ESP32 için servo motor kontrol kütüphanesi |

### Ön Yüz (Frontend) Bağımlılıkları

| Kütüphane | Sürüm | Kaynak |
|-----------|-------|--------|
| jQuery | 3.3.1 | Google CDN (`ajax.googleapis.com`) |

---

## Geliştirme Ortamı

### Gereksinimler

- **Arduino IDE** veya **PlatformIO** (derleme ve yükleme için)
- **ESP32 Board Paketi** (Arduino IDE'ye kurulmalı)
- **ESP32Servo Kütüphanesi** (Arduino Kütüphane Yöneticisi'nden kurulabilir)
- **USB Kablosu** (ESP32'ye firmware yüklemek için)

### Derleme ve Yükleme

1. Arduino IDE'yi açın
2. `plank.txt` dosyasının içeriğini yeni bir sketch'e kopyalayın (veya `.ino` uzantısıyla kaydedin)
3. **Araçlar → Kart** menüsünden ESP32 kartınızı seçin
4. **Araçlar → Port** menüsünden doğru seri portu seçin
5. **Yükle** butonuna tıklayın
6. Seri Monitör'ü 115200 baud hızında açarak IP adresini görüntüleyin

### Test Etme

- Projeye ait otomatik test altyapısı **bulunmamaktadır**
- Test, doğrudan donanım üzerinde manuel olarak yapılır:
  1. ESP32'ye firmware yükleyin
  2. Telefonunuz veya bilgisayarınızla `ESP_EGE` WiFi ağına bağlanın
  3. Tarayıcıda `192.168.4.1` adresine gidin
  4. Kaydırıcıyı hareket ettirerek servo motorun tepkisini gözlemleyin

---

## Kod Kuralları ve Konvansiyonlar

- **Değişken isimlendirme:** camelCase (`valueString`, `currentTime`, `servoPin`)
- **Sabitler:** `const` veya `static const` ile tanımlanır
- **String işleme:** Arduino `String` sınıfı kullanılır
- **HTML üretimi:** `client.println()` ile satır satır string birleştirme
- **Yorum dili:** İngilizce
- **Girinti:** 2 boşluk

---

## Git İş Akışı

- **Ana dal:** `master`
- **Uzak depo (remote):** `origin`
- **Commit mesajları:** Kısa ve açıklayıcı (İngilizce)
- **Dal stratejisi:** `claude/` önekli dallar AI asistan geliştirmeleri için kullanılır

---

## Bilinen Sınırlamalar ve Dikkat Edilecekler

1. **WiFi kimlik bilgileri sabit kodlanmıştır** - SSID ve şifre doğrudan kaynak kodda yer alır
2. **Güvenlik:** HTTP üzerinden çalışır (HTTPS yok), kimlik doğrulama yoktur
3. **Dosya uzantısı:** Kaynak dosyalar `.txt` uzantılıdır, `.ino` olması daha uygundur
4. **Yinelenen dosya:** `plank.txt` ve `plank1.txt` aynı içeriğe sahiptir
5. **Giriş doğrulaması:** Servo değeri için sunucu tarafında sınır kontrolü yapılmamaktadır
6. **jQuery CDN bağımlılığı:** Web arayüzü jQuery'yi internet üzerinden yükler, ancak ESP32 AP modunda çalıştığında internet bağlantısı olmayabilir

---

## AI Asistanlar İçin Önemli Notlar

- Bu bir **gömülü sistem projesidir**, geleneksel bir yazılım projesi değildir
- `package.json`, `tsconfig.json` gibi yapılandırma dosyaları **yoktur**
- Derleme, Arduino IDE veya PlatformIO aracılığıyla yapılır (repo dışında)
- Değişiklik yaparken ESP32 donanım kısıtlamalarını göz önünde bulundurun (bellek, işlem gücü)
- HTML çıktısı `client.println()` çağrıları ile üretilir; şablon motoru kullanılmaz
- WiFi şifresi (`123456789`) ve SSID (`ESP_EGE`) kaynak kodda açık olarak yer alır
