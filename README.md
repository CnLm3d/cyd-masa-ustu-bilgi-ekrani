# CYD Masaüstü Bilgi Ekranı v5.7.0 (`ESP32-2432S028R` 2.8" Tek Micro-USB)

<p align="center">
  <img src="https://img.shields.io/badge/Hardware-CYD%20ESP32--2432S028R%202.8%22-00979D?style=for-the-badge&logo=espressif" alt="CYD ESP32-2432S028R">
  <img src="https://img.shields.io/badge/Display-ILI9341%20320x240%20Touch-3893FF?style=for-the-badge" alt="Display">
  <img src="https://img.shields.io/badge/Radio-CYD%20DAC%20GPIO%2026%20MP3-1DB954?style=for-the-badge" alt="Radio">
  <img src="https://img.shields.io/badge/LDR-GPIO%2034%20Oto%20Parlaklik-FFC107?style=for-the-badge" alt="LDR">
  <img src="https://img.shields.io/badge/LED-RGB%20%2B%20WS2812B%20(16%20WLED)-FFA400?style=for-the-badge" alt="LED">
  <img src="https://img.shields.io/badge/OTA-GitHub%20HTTPS%20%26%20Web%20v5.7.0-2DD264?style=for-the-badge" alt="OTA">
</p>

**CYD (`ESP32-2432S028R` 2.8" Tek Micro-USB · Cheap Yellow Display)** donanımı için özel olarak geliştirilmiş; **3B uzayda birleşen CnLm3D açılış animasyonu**, **7 saat teması**, **dahili LDR (`GPIO 34`) otomatik parlaklık & karanlıkta gece modu**, **dahili DAC (`GPIO 26`) MP3 internet radyosu**, **dahili RGB + harici WS2812B 16 WLED efekti**, **Wi-Fi tarama portalı**, **81 Türkiye ili**, **Web UI** ve **cihaz içi doğrudan GitHub HTTPS OTA güncelleme** özelliklerine sahip masaüstü bilgi istasyonu.

> 🌐 **[CYD Tek Tıkla USB Web Flasher & Wiki → `cnlm3d.github.io/cyd-masa-ustu-bilgi-ekrani`](https://cnlm3d.github.io/cyd-masa-ustu-bilgi-ekrani/)**
> Tarayıcıdan (Chrome/Edge) derleme yapmadan tek USB kablosuyla doğrudan CYD'nize yazılım yükleyebilirsiniz.

---

## Canlı Animasyonlar (GIF)

| 3B CnLm3D Açılış | Yaprak Saat (3D Dönüş) | Mario Saat (Dakika Vuruşu) | Tetris Saat (Düşen Bloklar) |
|:---:|:---:|:---:|:---:|
| ![CnLm3D 3B Açılış Animasyonu](docs/media/anim_cnlm3d_splash.gif) | ![Yaprak Saat Animasyonu](docs/media/anim_flip_clock.gif) | ![Mario Saat Animasyonu](docs/media/anim_mario_clock.gif) | ![Tetris Saat Animasyonu](docs/media/anim_tetris_clock.gif) |

---

## Sürüm Geçmişi & Yenilikler (`v5.1.0` → `v5.7.0`)

### `v5.7.0` — 15 Dakikada Bir 45+45 sn Otomatik Döngü & Özel CYD Deposu
- **Akıllı Döngü Zamanlaması:** `45sn Döngü` açıkken cihaz **15 dakika** boyunca `Saat` ekranında bekler, ardından **1 kez `Hava` (45 sn) → `Piyasa` (45 sn)** turu atıp `Saat` ekranına döner ve yeni 15 dakikalık sayacı başlatır. Menü düğmesi yerinde korunmuştur.
- **Bağımsız CYD GitHub OTA Hedefi:** `GITHUB_REPO` adresi `CnLm3d/cyd-masa-ustu-bilgi-ekrani` olarak güncellendi; sonraki güncellemeler doğrudan bu depodan alınır.

### `v5.6.0` — Dahili LDR (`GPIO 34`) Otomatik Parlaklık & Karanlıkta Gece Modu
- **Otomatik Ekran Parlaklığı (`GPIO 34` → `GPIO 21` PWM):** CYD üzerindeki dahili LDR ışık sensörünü `250 ms` aralıkla EMA filtreleyip `30 ms` yumuşak rampa ile ekran arka ışığını oda ışığına göre ayarlar.
- **Karanlıkta Otomatik Gece Modu:** Oda ışığı `15 sn` boyunca `%10` altına indiğinde otomatik Gece Modu'na geçer, ışık geri geldiğinde normal ekrana döner.
- **Ayarlar & Web UI:** Ayarlar'a **`Işık: Oto / Sabit`** tuşu ve canlı **`Işık:% • Ekran:%`** satırı; Web UI'a **Min/Max %** limitleri ve canlı ortam ışığı göstergesi eklendi.

### `v5.5.0` — Dünya Saatleri Yerleşim İyileştirmesi
- **Dünya Saatleri Taşma Düzeltmesi:** Şehir adları (`fitUtf8Width`), `42pt` saat rakamları ve alttaki `Bugün/Yarın • UTC+...` satırı şeffaf `L_BASELINE` hizalama ve `84 px` kart yüksekliğiyle çerçeve içine temizce sığdırıldı.

### `v5.4.0` — Cihaz İçi GitHub Güncelleme Kontrolü & Doğrudan HTTPS OTA
- **Otomatik & Manuel Güncelleme Kontrolü:** Wi-Fi bağlantısından sonra ve **Ayarlar → Yazılım Güncelleme Kontrolü** üzerinden GitHub `releases/latest` kontrol edilir.
- **Onay / Atla Ekranı & Kısmi OTA Çizimi:** Yeni sürüm bulunduğunda **`[Güncelle]`** doğrudan HTTPS `*_OTA.bin` dosyasını indirip yükler, **`[Atla]`** ise NVS'e kaydeder. OTA ilerleme ekranı titreşimsiz kısmi çizimle hızlandırılmıştır.

### `v5.3.0` — 3B Uzayda Birleşen CnLm3D Açılış Ekranı
- **Gerçek Zamanlı 3B Uzay Açılışı:** 9 bağımsız 3B parça (`438` köşe, `844` üçgen) yıldız alanı içinde dönerek uçuşur, ortada birleşip camgöbeği şok dalgası ve dinamik **`ESP32 DeskHub`** versiyon yazısıyla açılır.

### `v5.2.0` — 3 Animasyonlu Hava Stili, 24 Saatlik Tahmin & Piyasa Düzeltmesi
- **3 Canlı Animasyonlu Hava Durumu Stili:** `0: Gökyüzü Atmosferi`, `1: Neon İstasyon` ve `2: Canlı Manzara` (`TFT_eSprite` ile güneş, yıldız, bulut, yağmur, kar ve şimşek animasyonları).
- **24 Saatlik Tahmin Alt Sayfası:** Bugün veya gün kutularına dokununca açılan saatlik sıcaklık/yağış grafiği, 8×3 saatlik kart ve `< Geri` / `< Önceki` / `Sonraki >` navigasyonu.
- **Döngüde Üst Bar Saat Rozeti & Piyasa Hizalama:** Otomatik döngüde Hava/Piyasa ekranlarında canlı `SS:DD` rozeti; `"TCMB Satış"` taşma düzeltmesi (`34 px` satır yüksekliği).

### `v5.1.0` — İlk CYD 2.8" Desteği, Wi-Fi Tarama Portalı, 81 İl & 16 WLED
- **CYD (`ESP32-2432S028R`) Donanım Entegrasyonu:** Ayrı `VSPI` XPT2046 dokunmatik, `HSPI` `ILI9341_2_DRIVER` ekran, `GPIO 21` PWM arka ışık, active-LOW dahili RGB (`4/16/17`), `GPIO 26` dahili DAC radyo ve `GPIO 35` batarya takibi.
- **Wi-Fi Ağ Tarama Portalı (`/api/scan`) & 81 İl (`/api/cities`):** Kurulum portalında sinyal sıralı Wi-Fi listesi ve koordinatsız şehir seçimi.
- **16 WLED Efekti & `1–60` LED Desteği:** Dahili RGB veya harici WS2812B (`GPIO 27 CN1` / `GPIO 22 P3` / `GPIO 4`) seçimi.

---

## Temel Özellikler & Ekranlar

- **7 Saat Teması:** Yaprak Saat (Flip Clock), Nixie Tüp (IN-18), Dijital 7-Segment, Analog Rolex (Submariner), Analog Patek Philippe (Nautilus), Mario Saat, Tetris Saat.
- **Altta 9 Sayfalık İnteraktif Sürgü:** `Saat • Hava • Piyasa • Dünya • Alarm • Haber • Odak • Radyo • Menü`.
- **İnternet Radyosu:** HTTP/HTTPS MP3 yayın (`libhelix`), ICY `StreamTitle` parça bilgisi, 16 segment VU metre, 8 varsayılan kanal ve Web UI üzerinden 16 kanala kadar özel radyo ekleme.
- **Bilgi & Üretkenlik:** Open-Meteo 3 günlük + 24 saatlik hava, TCMB döviz & altın kurları, 4 dünya şehri, 3 bağımsız alarm (`Her Gün / Hafta İçi / Hafta Sonu` + `5 dk Ertele`), Google Haberler TR RSS, Pomodoro (`25/5` – `50/10`) ve Aydınlık/Karanlık tema.

![7 Saat Teması](docs/media/clock_themes_all.png)

<details>
<summary>2× Yakın Detay, Radyo Ekranları, Tüm Menüler ve Web UI Görselleri</summary>

![Yenilenen Saat Temaları Detay](docs/media/refined_themes_detail.png)

![Radyo Ekranları](docs/media/v5_tft_radio_screens.png)

![Tüm Menüler ve Bilgi Sayfaları](docs/media/menus_all.png)

![Web UI Radyo ve LED Paneli](docs/media/v5_webui_radio_led.png)

</details>

---

## CYD (`ESP32-2432S028R`) Donanım Pin Haritası

| CYD Birimi | ESP32 Pinleri | Açıklama |
|---|---|---|
| `ILI9341 TFT (HSPI)` | `MOSI=13, MISO=12, SCK=14, CS=15, DC=2, RST=-1` | Dahili 2.8" `320×240` SPI ekran (`ILI9341_2_DRIVER`) |
| `Arka Işık (PWM)` | `GPIO 21` | LDR ve Ayarlar üzerinden parlaklık kontrolü (`HIGH` aktif) |
| `XPT2046 Touch (VSPI)` | `CLK=25, MISO=39, MOSI=32, CS=33, IRQ=36` | Ayrı VSPI dokunmatik hattı |
| `Dahili LDR Işık Sensörü` | `GPIO 34` (ADC) | Ortam ışığı ölçümü + otomatik parlaklık / gece modu |
| `Dahili RGB LED` | `R=4, G=16, B=17` (active-LOW) | Varsayılan `pin=0` seçili iken aktif |
| `Harici WS2812B LED` | `GPIO 27` (`CN1`) / `GPIO 22` (`P3`) / `GPIO 4` | Web UI → LED Çıkışı menüsünden seçilebilir (`1–60` LED) |
| `Dahili Hoparlör (DAC)` | `GPIO 26` (`dac_continuous`) | Dahili 8-bit ses çıkışı + alarm melodisi |
| `Opsiyonel Batarya ADC` | `GPIO 35` (`P3`, `100kΩ + 100kΩ` bölücü) | Pil yoksa üst barda `USB` gösterir |

---

## Web Kontrol Paneli & REST API (`http://deskhub.local`)

| Uç Nokta | Metot | Açıklama |
|---|---|---|
| `/` | `GET` | Tek sayfalık Aydınlık/Karanlık uyumlu Web UI |
| `/api/state` | `GET` | Tema, radyo, LED, LDR/parlaklık, alarmlar, piyasa ve sürüm JSON'u |
| `/api/radio?act=...` | `POST` | `play&idx=`, `stop`, `toggle`, `next`, `prev`, `vol&v=`, `add`, `del&idx=`, `reset` |
| `/api/led` | `POST` | `?test=1` testi veya `{pin, cnt, en, mode, bri, spd, col}` kaydı |
| `/api/theme?id=0..6` | `POST` | Saat temasını değiştirir |
| `/api/page?id=0..10` | `POST` | Ekrandaki aktif sayfayı değiştirir |
| `/api/ui?light=0\|1&cyc=0\|1` | `POST` | Aydınlık/Karanlık tema ve otomatik döngüyü değiştirir |
| `/api/ota` | `POST` | Tarayıcıdan multipart `.bin` firmware yükleyerek Wi-Fi OTA günceller |
| `/api/config` | `POST` | Şehir, LDR oto parlaklık, gece modu, alarmlar, dünya saatleri ve yön kaydı |
| `/api/action?cmd=...` | `POST` | `refresh`, `calibrate`, `portal`, `restart`, `checkupd` |

---

## Hazır Firmware & PlatformIO Derleme

Hazır `.bin` dosyalarını [**GitHub Releases**](https://github.com/CnLm3d/cyd-masa-ustu-bilgi-ekrani/releases) sayfasından indirebilir veya [**Web Flasher**](https://cnlm3d.github.io/cyd-masa-ustu-bilgi-ekrani/) ile tarayıcıdan yükleyebilirsiniz:

- **`*_FULL_USB_0x0.bin`:** İlk kurulum veya önceki depodan tek seferlik USB (`0x0`) geçişi için (`ota_nofs_4MB.csv`).
- **`*_OTA.bin`:** Mevcut cihazda `http://deskhub.local` → **Wi-Fi OTA** veya cihaz içi **Yazılım Güncelleme Kontrolü** için.

```powershell
# PlatformIO derleme & USB yükleme (CYD 2.8"):
pio run -e cyd_2432s028r
pio run -e cyd_2432s028r -t upload
```
