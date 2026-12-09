<div align="center">

# Gümüş Ekran

### Fujifilm X Serisi USB-C Harici Kamera Monitörü • iOS & Android
### USB-C External Camera Monitor for Fujifilm X-Series • iOS & Android

<p>
  <a href="#türkçe"><strong>🇹🇷 Türkçe</strong></a>
  &nbsp;•&nbsp;
  <a href="#english"><strong>🇬🇧 English</strong></a>
</p>

![Platform](https://img.shields.io/badge/Platform-iOS%2016%2B%20%7C%20Android%208%2B-black?style=flat-square)
![Version](https://img.shields.io/badge/Version-3.3.0-FF6B1A?style=flat-square)
![Protocol](https://img.shields.io/badge/Protocol-USB--C%20PTP-1f6feb?style=flat-square)
![Privacy](https://img.shields.io/badge/Privacy-Zero%20Data%20Collection-2ea043?style=flat-square)

**Yapımcı / Author:** Ali Rıza Gümüş

</div>

---

<a id="türkçe"></a>
## 🇹🇷 Türkçe

### Gümüş Ekran Nedir?
**Gümüş Ekran**, Fujifilm X Serisi fotoğraf makinelerinizin ekranını tek bir **USB-C kablosu** üzerinden iPhone veya Android telefonunuza aktararak daha büyük, net ve canlı şekilde izlemenizi sağlayan bağımsız bir harici monitör uygulamasıdır.

Uygulama bir uzaktan kumanda değildir: **tüm çekim kontrolleri ve menü yönetimi kameranızda kalır.** Gümüş Ekran yalnızca canlı önizleme görüntüsünü, kameradaki birebir pozlama bilgilerini, codec/yayın standardını, aktif mod simgesini ve gerçek zamanlı ışık analizlerini (Histogram ve Pozometre) ekranda gösterir.

### Temel Özellikler
- **Canlı USB-C Görüntü Aktarımı:** Ekstra capture card veya Wi-Fi gerektirmeden doğrudan USB-C PTP bağlantısı ile canlı kamera akışı.
- **Birebir Canlı Pozlama Değerleri:** Kameradan anlık okunan **Diyafram (F)**, yuvarlamasız tam **Enstantane (SS)** (ör. `1/90`), **ISO**, **EV** ve **Film Simülasyonu** bilgileri.
- **Codec & Yayın Standardı:** Pozlama şeridinin hemen üstünde seçili video codec ve **PAL / NTSC** bilgisi (ör. `H.265 4:2:2 • PAL`).
- **Sade Üst Durum Kutusu & Aktif Mod Simgesi:** Sol üstte yalnızca kamera model adı, canlı FPS ve önizleme çözünürlüğü; yanında aktif çekim modu simgesi.
- **Fiziksel Pozometre & RGB/Luma Histogram:** Gerçek `sRGB → Linear (gamma 2.2)` merkez ağırlıklı pozometre (`-3.0 .. 0 .. +3.0 EV`) ve parlaklık + RGB histogram grafiği.
- **Kadraj Araçları:** 3×3 hizalama ızgarası, merkez hedef artısı (`+`), sinema çerçeve oranları (`16:9`, `2.39:1`, `4:3`, `9:16`), yatay aynalama (vlog/selfie) ve sığdır/doldur görünümü.
- **Tamamen Özelleştirilebilir Menü:** Ekranda hangi araçların ve göstergelerin görüneceğini tek tek açıp kapatabileceğiniz yumuşak gradyanlı ayar menüsü.
- **Çapraz Platform:** Hem **iOS (iPhone 15/16/17 serisi USB-C)** hem de **Android (Samsung, OPPO, Xiaomi, Google Pixel vb. USB-C OTG)** cihazlar için yerel (SwiftUI & Jetpack Compose) mimari.

### Desteklenen 15 Fujifilm X Serisi Modeli

| Model | Model | Model |
| :--- | :--- | :--- |
| Fujifilm X-T4 | Fujifilm X-H2 | Fujifilm X-M5 |
| Fujifilm X-S10 | Fujifilm X-T5 | Fujifilm X half |
| Fujifilm X-E4 | Fujifilm X-S20 | Fujifilm X-E5 |
| Fujifilm X-T30 II | Fujifilm X100VI | Fujifilm X-T30 III |
| Fujifilm X-H2S | Fujifilm X-T50 | Fujifilm X-T6 |

### Kamera USB-C Kurulumu
1. Kameranızda **Menü → Ağ / USB Ayarları → Bağlantı Modu** bölümüne girin.
2. **USB Otomatik (USB Tether Shooting Auto)** seçeneğini aktif edin.
3. Kamerayı **veri aktarımı destekleyen bir USB-C kablosu** ile telefonunuza bağlayın.
4. **Gümüş Ekran** uygulamasını açın; canlı görüntü ve telemetri otomatik olarak başlar.

> **Not:** USB PTP protokolü gereği kamera içindeki `MENU` arayüzü USB üzerinden aktarılmaz. Kamerada menü açtığınızda uygulama bunu algılar ve menüyü kapattığınızda canlı görüntü kesintisiz devam eder.

### Kurulum ve Derleme
- **iOS (`.ipa`):** GitHub Actions (`macos-15`) üzerinden otomatik olarak imzasız `.ipa` üretilir. Test için Sideloadly / AltStore ile yüklenebilir veya Xcode üzerinden kendi geliştirici hesabınızla imzalanarak App Store'a gönderilebilir.
- **Android (`.apk` & `.aab`):** GitHub Actions (`ubuntu-latest`) üzerinden doğrudan kurulabilir `.apk` ve Google Play için `.aab` paketleri otomatik derlenir.

### Gizlilik ve Yasal Bildirim
- **Sıfır Veri Toplama:** Uygulama internet bağlantısı kullanmaz; hiçbir kişisel veri, fotoğraf, video veya kullanım analitiği toplamaz ve paylaşmaz.
- **Bağımsızlık Bildirimi:** Gümüş Ekran bağımsız bir üçüncü parti harici monitör uygulamasıdır. **FUJIFILM Corporation** ile herhangi bir resmi ortaklığı, sponsorluğu veya bağlantısı bulunmamaktadır.

---

<a id="english"></a>
## 🇬🇧 English

### What is Gümüş Ekran?
**Gümüş Ekran** is an independent external camera monitor app for **iOS and Android** that lets you view your Fujifilm X-Series camera's live screen on your phone over a single **USB-C cable**.

The app is strictly a read-only external monitor — **not** a remote controller. All camera buttons, dials, and menus stay fully in your hands on the camera body while Gümüş Ekran displays the live preview, exact exposure values, codec & PAL/NTSC standard, active mode badge, and real-time light analysis (Histogram & Light Meter).

### Key Features
- **Direct USB-C Live View:** Stream live preview directly via USB-C PTP without external HDMI capture cards or Wi-Fi lag.
- **Exact Real-Time Exposure Readout:** Live camera telemetry showing **Aperture (F)**, exact unrounded **Shutter Speed (SS)** (e.g. `1/90`), **ISO**, **EV**, and **Film Simulation** straight from the camera.
- **Codec & Broadcast Standard:** Displays the active video codec and **PAL / NTSC** standard right above the exposure bar (e.g. `H.265 4:2:2 • PAL`).
- **Clean HUD & Mode Symbol:** Minimal top-left status pill showing only the camera model name, live FPS, and preview resolution, paired with a compact active mode icon.
- **Physical Light Meter & RGB/Luma Histogram:** Real `sRGB → Linear (gamma 2.2)` center-weighted EV light meter (`-3.0 .. 0 .. +3.0 EV`) and peak-normalized RGB + luminance histogram.
- **Framing Guides:** 3×3 rule-of-thirds grid, center crosshair (`+`), cinema aspect ratio frames (`16:9`, `2.39:1`, `4:3`, `9:16`), horizontal mirror for vlogging, and Fit/Fill toggle.
- **Fully Customizable Menu:** Soft-gradient settings sheet where every on-screen HUD item can be individually toggled on or off.
- **Native Cross-Platform Architecture:** Built natively with **SwiftUI + ImageCaptureCore** for iOS and **Jetpack Compose + Android USB Host API** for Android (Samsung, OPPO, Xiaomi, Google Pixel, etc.).

### Supported Fujifilm X-Series Cameras (15 Models)

| Model | Model | Model |
| :--- | :--- | :--- |
| Fujifilm X-T4 | Fujifilm X-H2 | Fujifilm X-M5 |
| Fujifilm X-S10 | Fujifilm X-T5 | Fujifilm X half |
| Fujifilm X-E4 | Fujifilm X-S20 | Fujifilm X-E5 |
| Fujifilm X-T30 II | Fujifilm X100VI | Fujifilm X-T30 III |
| Fujifilm X-H2S | Fujifilm X-T50 | Fujifilm X-T6 |

### Camera USB-C Setup
1. On your camera, open **Menu → Network / USB Settings → Connection Mode**.
2. Select **USB Tether Shooting Auto**.
3. Connect your camera to your phone using a **data-capable USB-C cable**.
4. Launch **Gümüş Ekran** — live view and telemetry start automatically.

> **Note:** Fujifilm's USB PTP protocol does not transmit the camera's internal `MENU` OSD. When you open the camera menu, the app notifies you and resumes live preview automatically once the menu is closed.

### Build & Installation
- **iOS (`.ipa`):** Built automatically via GitHub Actions (`macos-15`). Install with Sideloadly / AltStore for personal testing, or sign with your Apple Developer account in Xcode for App Store distribution.
- **Android (`.apk` & `.aab`):** Built automatically via GitHub Actions (`ubuntu-latest`), producing both a direct-install `.apk` and a Google Play `.aab` bundle.

### Privacy & Disclaimer
- **Zero Data Collection:** Gümüş Ekran operates 100% offline over USB-C and never collects, stores, or transmits any personal data, photos, videos, or analytics.
- **Legal Notice:** Gümüş Ekran is an independent third-party external monitor application and is not affiliated with, endorsed by, or sponsored by **FUJIFILM Corporation**.

---

<div align="center">
  <sub>Gümüş Ekran v3.3.0 • Developed by <strong>Ali Rıza Gümüş</strong></sub>
</div>
