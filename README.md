<p align="center">
  <img src="xara-studio.png" alt="Xara Studio by EjderG" width="104" />
</p>

<h1 align="center">Xara Studio by EjderG</h1>

<p align="center">
  <strong>Xaragoth's Studio · Xara Engine+ EG · v9.5.0 (Build 90500)</strong><br />
  Saf Rust + Yerel Flutter AOT · Çoklu GPU Video Kodlama, Intel P+E Hibrit Motor, Sıfır Gecikmeli Kayıt & Xara Cut Pro NLE<br />
  <em>Pure Rust + Native Flutter AOT · Multi-GPU Video Encoding, Intel P+E Hybrid Engine, Zero-Latency Capture & Xara Cut Pro NLE</em>
</p>

<p align="center">
  <a href="https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v9.5.0">Sürüm Notları / Release Notes (v9.5.0)</a> ·
  <a href="#kurulum--installation">Kurulum / Installation</a> ·
  <a href="#xara-cut-pro-nle">Xara Cut Pro</a> ·
  <a href="#english">English Overview</a>
</p>

---

## Xara Studio Nedir?

**Xara Studio** (*"Xara"*, **Xaragoth's Studio**'nun kısaltmasıdır), donanım hızlandırmalı çoklu GPU video dönüştürme, tam kare AI çözünürlük artırma ve ara kare üretimi, sıfır gecikmeli çökme korumalı ekran kaydı, canlı RTMP yayın ve stüdyo sınıfı çok katmanlı video kurgusu (**Xara Cut Pro**) için **Saf Rust** (`Xara Engine+ EG`) ve **yerel Flutter AOT** ile geliştirilmiş tek parçalık masaüstü prodüksiyon stüdyosudur.

- **~1 ms Endüstriyel Tactile Arayüz** — Tek üstten ışık kaynaklı yükseltilmiş tuşlar, oyulmuş göstergeler, %2–4 mat yüzey dokusu, `JetBrains Mono` telemetri, mekanik basma tepkisi ve donanım LED ışıkları (`0.20–0.63 ms` kararlı kare süresi).
- **Intel P+E Hibrit Çekirdek & 0-Tiling Motoru** — Ağır kodlama ve NLE dışa aktarımı P-çekirdeklere; GOP indeksleme, All-Intra Proxy üretimi, atomik WAL kaydı, çökme tanı paketi ve LAN render dinleyicisi E-çekirdeklere yönlendirilir (AMD Ryzen zamanlayıcısı doğal korunur).
- **40 Özgün Tactile Tema & Tema Stüdyosu** — Saf siyah/beyaz olmadan anodize metal, seramik taş, yayın konsolu ve arduvaz paletleri; canlı donanım önizleme, WCAG kontrast ölçer, kumlanma, bevel ve LED rengi kontrolleri.
- **Windows x64 & Linux x86_64 Eşitliği** — Aynı Tactile arayüz, aynı `Xara Cut Pro` kurgu motoru, aynı LAN Render Düğümü / MIDI Kontrol Yüzeyi ve uygulama içi RSA-SHA256 imzalı güncelleme kanalı.

---

## Kurulum / Installation

| Platform | İndirme / Download | Doğrulama / Checksum | Notlar |
| :--- | :--- | :--- | :--- |
| **Windows x64** | [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe.sha256) | Kurulum sonrası uygulama içinden **v9.5.0**'a tek tıkla imzalı güncelleme |
| **Linux x86_64** | [Xara-Studio-v9.5.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.5.0/Xara-Studio-v9.5.0-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.5.0/Xara-Studio-v9.5.0-x86_64.AppImage.sha256) | Doğrudan çalıştırılabilir; ONNX & RIFE modelleri gömülüdür |

### Windows x64
1. Mevcut bir Xara Studio kurulumunuz varsa uygulamayı açıp **Hakkında → Güncelle** ile doğrudan **v9.5.0** sürümüne geçebilirsiniz (RSA-SHA256 imzalı delta güncelleme; hesap gerekmez).
2. Yeni kurulum için kurulum dosyasını indirip özet değerini doğrulayın:
```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.5.0-Win64.exe
```

### Linux x86_64 (AppImage)
`AppImage` ve `.sha256` dosyasını aynı klasöre indirip doğrulayın ve çalıştırın (`ffmpeg` ve `ffprobe` sistemde kurulu olmalıdır):
```bash
sha256sum -c Xara-Studio-v9.5.0-x86_64.AppImage.sha256 && \
chmod +x Xara-Studio-v9.5.0-x86_64.AppImage && \
./Xara-Studio-v9.5.0-x86_64.AppImage
```

---

## Temel Yetenekler

### 1. Video Dönüştürme, AI Büyütme & Hibrit Donanım Motoru
- **Çoklu GPU & CPU Kodlayıcılar (0-Tiling Kilitli):** AMD AMF (`AV1 / HEVC / H.264`), NVIDIA NVENC (`AV1 / HEVC / H.264`), Intel QSV (`AV1 / HEVC / H.264`), `SVT-AV1 Essential`, `SVT-AV1`, `x265`, `x264`, `ProRes 422`, `DNxHR HQX` ve `FFV1`.
- **Lineer HDR → SDR Ton Eşleme & 10-Bit Renk:** 32-bit lineer ışık uzayında `BT.2390 / Hable / Mobius / Reinhard` ton eşleme, 3D `.cube` LUT desteği, renk eğrileri, gürültü azaltma ve CAS keskinleştirme.
- **Intel P+E Hibrit Zamanlayıcı & Akıllı Donanım Sihirbazı:** Windows `GetSystemCpuSetInformation` ve Linux `sysfs` üzerinden P-çekirdek / E-çekirdek ayrımı, tek tıkla donanım kalibrasyonu ve dahili 1080p/4K **Xara Skoru + SSIM Benchmark**.
- **Dağıtık LAN Render Düğümü:** Yerel ağdaki ikinci bilgisayarı paylaşımlı güvenlik belirteci (`X-Xara-Token`) ile render düğümü olarak çalıştırın.

### 2. Sıfır Gecikmeli & Çökme Korumalı Ekran Kaydedici
- **Çökme Korumalı fMP4 Kayıt & Anlık `+faststart` Remux:** `.mp4` ekran kayıtları parça parça (`frag_keyframe+empty_moov+default_base_moof`) yazılır; elektrik kesintisinde bile dosya bozulmaz, temiz durdurmada anında kayıpsız `+faststart` optimize edilir.
- **Ultra Düşük Gecikmeli Mikrofon & 3-İzli Mikser:** Event-driven WASAPI donanım DMA + 16 KB boru + sıfır lookahead DC-engelli Rust DSP (Windows) ve 5 ms düşük gecikmeli PulseAudio/PipeWire (Linux); Miks Master + Masaüstü + Temiz Mikrofon ayrı izler ve Auto-Duck.
- **Anlık Tekrar (Instant Replay) & Canlı RTMP:** 15–180 sn döngü tamponu, eşzamanlı yerel kayıt + YouTube / Kick canlı yayın ve PNG logo/zaman damgası katmanı.

### 3. Xara Cut Pro NLE
- **Profesyonel Tek Çubuklu İş İstasyonu:** 40 px birleşik üst çubuk, esnek panel yerleşimi (`Standart / Geniş Önizleme / Sol Müfettiş`), `F11` Clean Feed saf monitör, akordeon müfettiş ve sürüklenebilir hassas sayısal girişler (`Shift` 0.01 hassasiyet · çift tık yaz · sağ tık sıfırla).
- **4-Modlu Yayın Kapsamları & Renk:** 3-yönlü RGB Renk Tekerlekleri, 6 kanallı HSL Seçici Renk Mikseri, Split-Toning, yoğunluklu 3D `.CUBE` LUT, Ayar Katmanı (`ADJ`) ve canlı Rust **Histogram / Luma Waveform / RGB Parade / Vectorscope** kapsamları.
- **NLE Hız, AI & Kurgu Motoru:** GOP Anahtar Kare İndeksleyici, E-Çekirdek 720p All-Intra Proxy, 64-yuvalı ±30 kare tahmini scrub önbelleği, Atomik WAL, Zaman Çizelgesi Anlık Kopyaları (Snapshots), Çevrimdışı Konuşma Dökümü / Metin Tabanlı Kurgu, Optik Akış (`minterpolate`), 9:16 Otomatik Kadraj, AI Arka Plan Matlama, Ses İzolasyonu (`0–100%`) ve Nesne Takip Maskesi.
- **Stüdyo Değişim & Ekosistem:** OpenTimelineIO (`.otio`), FCPXML (`.fcpxml`), CMX 3600 EDL, 1 tıkla YouTube Bölümleri (`00:00`), Kayıp Medya Yeniden Bağlama (Relink), Proje Paketleme (Consolidate), `.xarafx` Önayar Paketleri, Korumalı Özel FX Eklenti Kum Havuzu, bağlama duyarlı `Ctrl+K` komutları, 3 marka-bağımsız kısayol profili ve USB MIDI / Jog-Wheel Kontrol Yüzeyi desteği.

---

## v9.5.0 Yenilikleri

- **Intel P+E Hibrit Çekirdek Motoru (Win + Linux):** P-çekirdek ağır kodlama / E-çekirdek arka plan proxy, GOP indeks, WAL, tanı ve LAN düğümü yönlendirmesi + Performans Analizinde canlı P/E telemetri.
- **Motor Genelinde %0 Tiling Kilidi, Lineer HDR→SDR Ton Eşleme & Çökme Korumalı fMP4:** SVT-AV1/Essential, NVENC, QSV, AMF, x265 ve x264'te sıfır döşeme; `BT.2390 / Hable / Mobius / Reinhard` lineer ton eşleme; fMP4 canlı kayıt + anlık kayıpsız `+faststart` remux ve otomatik SSIM kalite regresyon testi.
- **Xara Cut Pro Büyük Profesyonel Yenileme:** Tek 40 px birleşik üst çubuk, sürüklenebilir sayısal girişler, 4-modlu Vectorscope, 4 px simge araç çubuğu (`V/B/C/Y/N/M/ADJ`), iz kilit/solo/sessiz başlıkları, `Ctrl+Scroll` imleç odaklı yakınlaştırma, GOP indeks, All-Intra Proxy, 64-yuvalı scrub önbelleği, Atomik WAL, Snapshots, Çevrimdışı Konuşma Dökümü, Optik Akış, 9:16 Otomatik Kadraj, AI Arka Plan Matlama, Ses İzolasyonu ve Nesne Takip Maskesi.
- **Stüdyo Ekosistemi & Değişim:** OTIO / FCPXML / EDL dışa & içe aktarma, YouTube Bölümleri, Relink, Consolidate, `.xarafx` paketleri, Korumalı Özel FX Kum Havuzu, Akıllı Donanım Sihirbazı, Dahili 1080p/4K Benchmark (Xara Skoru), LAN Render Düğümü, MIDI/Jog-Wheel Kontrol Yüzeyi, Yerel Çökme Raporlayıcı, bağlama duyarlı `Ctrl+K` ve 3 kısayol profili.

---

<a id="english"></a>

## English

**Xara Studio by EjderG** (*"Xara"* is short for **Xaragoth's Studio**) is a unified Pure Rust (`Xara Engine+ EG`) + Native Flutter AOT desktop production suite for **Windows x64** and **Linux x86_64**, combining multi-GPU video encoding, Intel P+E Hybrid core scheduling, full-frame ONNX AI upscaling & RIFE frame interpolation, crash-safe zero-latency screen recording & RTMP streaming, and the multi-track **Xara Cut Pro** NLE.

### What's New in v9.5.0
- **Intel P+E Hybrid Core Engine (Windows + Linux):** Automatically routes heavy encoding and NLE exports to Performance cores while offloading GOP indexing, All-Intra Proxy generation, Atomic WAL saves, diagnostics, and LAN render node I/O to Efficiency cores (native AMD Ryzen scheduling preserved; live P/E counters visible in Performance Profiler).
- **Engine-Wide 0-Tiling Lock, Linear HDR→SDR Tone Mapping & Crash-Safe fMP4:** Enforced zero-tiling/slicing across SVT-AV1/Essential, NVENC, QSV, AMF, x265, and x264; 32-bit float linear HDR→SDR tone-mapping (`BT.2390 / Hable / Mobius / Reinhard`); crash-resilient fragmented MP4 live capture with instant lossless `+faststart` remux on clean stop.
- **Xara Cut Pro Major NLE Overhaul:** Unified 40 px slim top bar, tactile scrubbable numeric inputs (`Shift` 0.01 precision, double-click type, right-click reset), 4-mode Vectorscope HUD, collapsible accordion inspector, 4 px icon-only timeline toolbar (`V/B/C/Y/N/M/ADJ`), track lock/mute/solo headers, cursor-centered `Ctrl+Scroll` zoom, Adjustment Layer (`ADJ`), Optical Flow, 9:16 Auto-Reframe, AI Portrait Matte, Voice Isolation (`0–100%`), Object-Tracking Masks, GOP Keyframe Indexer, Auto 720p All-Intra Proxy, 64-slot ±30-frame predictive scrub cache, Atomic WAL, Timeline Snapshots, Offline Transcript / Text-Based Editing, Flexible Panel Docking, and `F11` Clean Feed.
- **Studio Interchange & Ecosystem:** OpenTimelineIO (`.otio`), FCPXML (`.fcpxml`), CMX 3600 EDL export/import, 1-click YouTube Chapters (`00:00`), Smart Relink, Project Consolidation, `.xarafx` Preset Bundles, Sandboxed Custom FX Plugins, Smart Hardware Setup Wizard, Built-In 1080p/4K Benchmark (`Xara Score` + SSIM), Distributed LAN Render Node, Hardware Control Surface (WinMM / ALSA MIDI & Jog-Wheel), Local Crash Dump & Diagnostic Exporter, Context-Aware `Ctrl+K` Editor Commands, and 3 Brand-Neutral Keymap Profiles (`Xara Standard`, `Broadcast / Cinema`, `Quick Clip`).

### Quick Install
- **Windows x64:** Existing installations update directly inside the app via RSA-SHA256 signed delta channels. For fresh installs, run [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) and check for updates in-app.
- **Linux x86_64:** Download [Xara-Studio-v9.5.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.5.0/Xara-Studio-v9.5.0-x86_64.AppImage) and its `.sha256`, verify with `sha256sum -c`, `chmod +x`, and launch (requires system `ffmpeg` and `ffprobe`).

---

## Telif Hakkı & Lisans / Copyright & License

**Copyright © 2025–2026 EjderG (EjderGörkem) · Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**

Xara Studio (*Xaragoth's Studio*) ve Xara Engine+ EG özel mülkiyet yazılımdır. Yazılı izin olmadan kopyalanamaz, değiştirilemez, tersine mühendislik yapılamaz veya yeniden dağıtılamaz.
