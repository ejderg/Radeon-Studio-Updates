<p align="center">
  <img src="xara-studio.png" alt="Xara Studio by EjderG" width="104" />
</p>

<h1 align="center">Xara Studio by EjderG</h1>

<p align="center">
  <strong>Xaragoth's Studio · Xara Engine+ EG · v9.0.0 (Build 90000)</strong><br />
  Saf Rust + Yerel Flutter AOT · Çoklu GPU Video Kodlama, AI Büyütme, Sıfır Gecikmeli Ekran Kaydı ve Xara Cut Pro NLE<br />
  <em>Pure Rust + Native Flutter AOT · Multi-GPU Video Encoding, AI Upscaling, Zero-Latency Capture & Xara Cut Pro NLE</em>
</p>

<p align="center">
  <a href="https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v9.0.0">Sürüm Notları / Release Notes (v9.0.0)</a> ·
  <a href="#kurulum--installation">Kurulum / Installation</a> ·
  <a href="#xara-cut-pro-nle">Xara Cut Pro</a> ·
  <a href="#english">English Overview</a>
</p>

---

## Xara Studio Nedir?

**Xara Studio** (*"Xara"*, **Xaragoth's Studio**'nun kısaltmasıdır), video dönüştürme, yapay zeka destekli çözünürlük artırma ve ara kare üretimi, sıfır gecikmeli ekran kaydı, canlı RTMP yayın ve çok katmanlı profesyonel video kurgusu (**Xara Cut Pro**) için **Saf Rust** (`Xara Engine+ EG`) ve **yerel Flutter AOT** ile geliştirilmiş tek parçalık masaüstü prodüksiyon stüdyosudur.

- **~1 ms Endüstriyel Tactile Arayüz** — Tek üstten ışık kaynaklı yükseltilmiş tuşlar, oyulmuş göstergeler, %2–4 mat yüzey dokusu, `JetBrains Mono` telemetri, mekanik basma tepkisi ve donanım durum LED'leri; 60–240 Hz monitörlerde sıfır takılma.
- **40 Özgün Tactile Tema & Tema Stüdyosu** — Saf siyah ve saf beyaz olmadan anodize metal, seramik taş, yayın konsolu ve arduvaz paletleri; canlı donanım önizleme, WCAG kontrast ölçer, kumlanma, bevel ve LED rengi kontrolleri.
- **Saf Rust Medya & AI Motoru** — Harici betik katmanı olmadan donanım hızlandırmalı çoklu GPU kodlama, tam kare ONNX büyütme ve RIFE optik akış ara kare üretimi.
- **Windows x64 & Linux x86_64 Eşitliği** — Aynı Tactile arayüz, aynı `Xara Cut Pro` kurgu motoru, aynı akıllı kuyruk ve uygulama içi kriptografik imzalı güncelleme kanalı.

---

## Kurulum / Installation

| Platform | İndirme / Download | Doğrulama / Checksum | Notlar |
| :--- | :--- | :--- | :--- |
| **Windows x64** | [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe.sha256) | Kurulum sonrası uygulama içinden **v9.0.0**'a tek tıkla imzalı güncelleme |
| **Linux x86_64** | [Xara-Studio-v9.0.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.0.0/Xara-Studio-v9.0.0-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.0.0/Xara-Studio-v9.0.0-x86_64.AppImage.sha256) | Doğrudan çalıştırılabilir; ONNX & RIFE modelleri gömülüdür |

### Windows x64
1. Mevcut bir Xara Studio kurulumunuz varsa uygulamayı açıp **Hakkında → Güncelle** ile doğrudan **v9.0.0** sürümüne geçebilirsiniz (RSA-SHA256 imzalı delta güncelleme; hesap gerekmez).
2. Yeni kurulum için kurulum dosyasını indirip özet değerini doğrulayın:
```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.5.0-Win64.exe
```

### Linux x86_64 (AppImage)
`AppImage` ve `.sha256` dosyasını aynı klasöre indirip doğrulayın ve çalıştırın (`ffmpeg` ve `ffprobe` sistemde kurulu olmalıdır):
```bash
sha256sum -c Xara-Studio-v9.0.0-x86_64.AppImage.sha256 && \
chmod +x Xara-Studio-v9.0.0-x86_64.AppImage && \
./Xara-Studio-v9.0.0-x86_64.AppImage
```

---

## Temel Yetenekler

### 1. Video Dönüştürme, AI Büyütme & RIFE
- **Çoklu GPU & CPU Kodlayıcılar:** AMD AMF (`AV1 / HEVC / H.264`), NVIDIA NVENC (`AV1 / HEVC / H.264`), Intel QSV (`AV1 / HEVC / H.264`), `SVT-AV1 Essential`, `SVT-AV1`, `x265`, `x264`, `ProRes 422`, `DNxHR HQX` ve `FFV1`.
- **8-bit SDR / 10-bit SDR / 10-bit HDR10:** Bantlaşma önleyici 10-bit renk boru hattı, 3D `.cube` LUT desteği, renk eğrileri, gürültü azaltma ve CAS keskinleştirme.
- **Tam Kare AI Süper Çözünürlük & RIFE:** Sıfır döşeme (tiling olmadan tam kare) ONNX büyütme, statik kare atlama, sahne algılama ve 60 / 120 / 240 FPS akıcı ara kare üretimi.
- **Akıllı Kuyruk & QoL:** `Ctrl+K` Hızlı Komut Paleti, `Ctrl+/` Klavye Kısayolları tablosu, tam bitiş saati (`HH:MM`) tahmini, duraklat/sürdür, değiştirilen ayar sayacı ve tek tıkla varsayılana sıfırlama.

### 2. Sıfır Gecikmeli Ekran Kaydedici & Canlı Yayın
- **Ultra Düşük Gecikmeli Mikrofon & Gürültü Önleme:** Windows'ta donanım DMA dönemine kilitli event-driven WASAPI + 16 KB boru + sıfır lookahead DC-engelli Rust DSP; Linux'ta 5 ms düşük gecikmeli PulseAudio/PipeWire boru hattı.
- **3-İzli Stüdyo Ses Mikseri:** Miks Master + Oyun/Masaüstü + Temiz Mikrofon ayrı izler, gerçek zamanlı ses kısma (Auto-Duck) ve canlı yayın mastering limiteri.
- **Anlık Tekrar (Instant Replay) & Canlı RTMP:** 15–180 sn döngü tamponu (açılışta otomatik başlatma destekli), eşzamanlı yerel kayıt + YouTube / Kick canlı yayın ve PNG logo/zaman damgası katmanı.

### 3. Xara Cut Pro NLE
- **Profesyonel Renk Düzenleme:** 3-yönlü RGB Renk Tekerlekleri (Lift / Gamma / Gain), **6 kanallı HSL Seçici Renk Mikseri**, **Split-Toning**, yoğunluk ayarlı **3D `.CUBE` LUT**, 12 sinema görünümü ve canlı Rust **Histogram / Luma Waveform / RGB Parade** kapsamları.
- **Hız, Hareket & Kompozisyon:** 6 hazır **Hız Rampası** profili (`Montaj`, `Kahraman Anı`, `Mermi Düşüşü`, `Hızlı Giriş/Çıkış`, `Atlama`), tek tuşla **Kare Dondur (`F`)** ve **Ters Çevir (`R`)**, etkileşimli Kübik-Bezier 6-eksenli anahtar kareler, kenar yumuşatmalı **Geometrik Şekil Maskesi** (`Daire`, `Dikdörtgen`, `Bölünmüş`), **Despill'li Chroma Key** ve 7 V2 karışım modu.
- **Yayın Seviyesi Ses & Akıllı Kurgu:** `-14 / -16 / -23 LUFS` yayın ses seviyesi (`loudnorm`), 5-bant EQ ön ayarları, ses izolasyonu, 12 prosedürel SFX, Rust BPM ritim kesici, AI sessizlik/sahne kesici ve canlı dışa aktarım dosya boyutu tahmincisi.

---

## v9.0.0 Yenilikleri

- **Endüstriyel Tactile Donanım Arayüzü:** Tek üstten ışık kaynağı, yükseltilmiş tuşlar, oyulmuş göstergeler, mat kumlanma dokusu, `JetBrains Mono` telemetri, mekanik basma hissi, opsiyonel tık sesi ve donanım durum LED'leri (~1 ms kare süresi korundu).
- **40 Özgün Tactile Tema & Tema Stüdyosu:** Her biri ayrı malzeme ve renk kimliğine sahip 40 yenilenmiş tema; canlı donanım önizleme şeridi, WCAG kontrast ölçer, kumlanma/bevel sürgüleri ve LED renk seçici.
- **Uygulama Geneli QoL:** `Ctrl+K` Hızlı Komut Paleti, Tactile tuş kapaklı Kısayollar tablosu (`Ctrl+/`), değiştirilen ayar sayacı + tek tıkla sıfırlama ve tam yerel bitiş saati (`HH:MM`).
- **Sıfır Gecikmeli Mikrofon:** Event-driven WASAPI donanım DMA yakalama, 16 KB boru, sıfır lookahead DC-engelli DSP ve Linux 5 ms düşük gecikmeli Pulse/PipeWire akışı.
- **Xara Cut Pro NLE Yükseltmesi:** 6 kanallı HSL Seçici Renk Mikseri, Split-Toning, 3D LUT yoğunluk karışımı, 6 Hız Rampası profili, Kare Dondur (`F`), Ters Çevir (`R`), Geometrik Şekil Maskesi, Despill Chroma Key, `-14/-16/-23 LUFS` yayın ses mastering ve canlı boyut tahmincisi.
- **Tam Modüler Mimari:** Rust ve Flutter kod tabanı tek sorumluluklu modüllere ayrıldı; Windows ve Linux derlemeleri sıfır kırılma ile doğrulandı.

---

<a id="english"></a>

## English

**Xara Studio by EjderG** (*"Xara"* is short for **Xaragoth's Studio**) is a unified Pure Rust (`Xara Engine+ EG`) + Native Flutter AOT desktop production suite for **Windows x64** and **Linux x86_64**, combining multi-GPU video encoding, full-frame ONNX AI upscaling & RIFE frame interpolation, zero-latency screen recording & RTMP streaming, and the multi-track **Xara Cut Pro** NLE.

### What's New in v9.0.0
- **Industrial Tactile Hardware UI (~1 ms frame budget):** Single overhead light source Z-axis depth (raised 1px beveled keys, recessed display wells), subtle matte micro-grain texture, `JetBrains Mono` telemetry, snappy mechanical press travel, optional click feedback, and glowing hardware status LEDs.
- **40 Distinct Tactile Themes & Custom Theme Studio:** All 40 built-in themes rebuilt around distinct matte hardware palettes (zero pure `#000000` / `#FFFFFF`), plus a live hardware preview strip, real-time WCAG contrast meter, surface grain/bevel sliders, and customizable LED diode colors.
- **App-Wide Quality of Life:** Global `Ctrl+K` Quick Command Palette, tactile keycap Keyboard Shortcuts sheet (`Ctrl+/`), non-default setting counter with one-click factory reset, and exact local finish clock (`HH:MM`) on active jobs and queues.
- **Zero-Latency Microphone & Noise Suppression:** Event-driven Windows WASAPI capture locked to native hardware DMA periods with a 16 KB pipe and zero-lookahead DC-blocked Rust DSP, paired with a 5 ms low-delay PulseAudio/PipeWire capture path on Linux.
- **Xara Cut Pro Major NLE Upgrade:** 6-channel HSL Selective Color Mixer, Split-Toning, 3D `.CUBE` LUT intensity blending, 6 Speed Ramp presets, one-key Freeze Frame (`F`) & Reverse (`R`), feathered Geometric Shape Masks, Chroma Key with green/blue Despill, `-14 / -16 / -23 LUFS` broadcast loudness normalization + 5-band EQ presets, and live export file-size estimation.

### Quick Install
- **Windows x64:** Existing installations update directly inside the app via RSA-SHA256 signed delta channels. For fresh installs, run [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) and check for updates in-app.
- **Linux x86_64:** Download [Xara-Studio-v9.0.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.0.0/Xara-Studio-v9.0.0-x86_64.AppImage) and its `.sha256`, verify with `sha256sum -c`, `chmod +x`, and launch (requires system `ffmpeg` and `ffprobe`).

---

## Telif Hakkı & Lisans / Copyright & License

**Copyright © 2025–2026 EjderG (EjderGörkem) · Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**

Xara Studio (*Xaragoth's Studio*) ve Xara Engine+ EG özel mülkiyet yazılımdır. Yazılı izin olmadan kopyalanamaz, değiştirilemez, tersine mühendislik yapılamaz veya yeniden dağıtılamaz.
