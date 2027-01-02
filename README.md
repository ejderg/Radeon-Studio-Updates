<p align="center">
  <img src="xara-studio.png" alt="Xara Studio by EjderG" width="104" />
</p>

<h1 align="center">Xara Studio by EjderG</h1>

<p align="center">
  <strong>Xaragoth's Studio · Xara Engine+ EG · v9.5.1 (Build 90501)</strong><br />
  Saf Rust + Yerel Flutter AOT · Çoklu GPU Video Kodlama, Hibrit Çekirdek Motoru, Sıfır Gecikmeli Kayıt & Xara Cut Pro NLE<br />
  <em>Pure Rust + Native Flutter AOT · Multi-GPU Video Encoding, Hybrid Core Engine, Zero-Latency Capture & Xara Cut Pro NLE</em>
</p>

<p align="center">
  <a href="https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v9.5.1">Sürüm Notları / Release Notes (v9.5.1)</a> ·
  <a href="#kurulum--installation">Kurulum / Installation</a> ·
  <a href="#xara-cut-pro-nle">Xara Cut Pro</a> ·
  <a href="#english">English Overview</a>
</p>

---

## Xara Studio Nedir?

**Xara Studio** (*"Xara"*, **Xaragoth's Studio**'nun kısaltmasıdır), donanım hızlandırmalı çoklu GPU video dönüştürme, tam kare AI çözünürlük artırma ve ara kare üretimi, sıfır gecikmeli çökme korumalı ekran kaydı, canlı RTMP yayın ve stüdyo sınıfı çok katmanlı video kurgusu (**Xara Cut Pro**) için **Saf Rust** (`Xara Engine+ EG`) ve **yerel Flutter AOT** ile geliştirilmiş tek parçalık masaüstü prodüksiyon stüdyosudur.

- **~1 ms Endüstriyel Tactile Arayüz** — Tek üstten ışık kaynaklı yükseltilmiş tuşlar, oyulmuş göstergeler, %2–4 mat yüzey dokusu, `JetBrains Mono` telemetri, mekanik basma tepkisi ve donanım LED ışıkları (`0.20–0.63 ms` kararlı kare süresi).
- **Hibrit P+E Çekirdek & 0-Tiling Motoru** — Ağır kodlama ve NLE dışa aktarımı yüksek performanslı P-çekirdeklere; GOP indeksleme, All-Intra Proxy üretimi, atomik WAL kaydı, çökme tanı paketi ve LAN render dinleyicisi verimlilik E-çekirdeklerine yönlendirilir (tek tip çok çekirdekli işlemcilerde paralel zamanlayıcı doğal korunur).
- **40 Özgün Tactile Tema & Tema Stüdyosu** — Saf siyah/beyaz olmadan anodize metal, seramik taş, yayın konsolu ve arduvaz paletleri; canlı donanım önizleme, WCAG kontrast ölçer, kumlanma, bevel ve LED rengi kontrolleri.
- **Tam Çift Dilli Deneyim (TR + EN) & Platform Eşitliği** — Windows x64 ve Linux x86_64 üzerinde birebir aynı Tactile arayüz, %100 Türkçe/İngilizce dil desteği, 199 maddelik Teknik Rehber ve uygulama içi RSA-SHA256 imzalı güncelleme kanalı.

---

## Kurulum / Installation

| Platform | İndirme / Download | Doğrulama / Checksum | Notlar |
| :--- | :--- | :--- | :--- |
| **Windows x64** | [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe.sha256) | Kurulum sonrası uygulama içinden **v9.5.1**'e tek tıkla imzalı güncelleme |
| **Linux x86_64** | [Xara-Studio-v9.5.1-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.5.1/Xara-Studio-v9.5.1-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.5.1/Xara-Studio-v9.5.1-x86_64.AppImage.sha256) | Doğrudan çalıştırılabilir; ONNX & RIFE modelleri gömülüdür |

### Windows x64
1. Mevcut bir Xara Studio kurulumunuz varsa uygulamayı açıp **Hakkında → Güncelle** ile doğrudan **v9.5.1** sürümüne geçebilirsiniz (RSA-SHA256 imzalı delta güncelleme; hesap gerekmez).
2. Yeni kurulum için kurulum dosyasını indirip özet değerini doğrulayın:
```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.5.0-Win64.exe
```

### Linux x86_64 (AppImage)
`AppImage` ve `.sha256` dosyasını aynı klasöre indirip doğrulayın ve çalıştırın (`ffmpeg` ve `ffprobe` sistemde kurulu olmalıdır):
```bash
sha256sum -c Xara-Studio-v9.5.1-x86_64.AppImage.sha256 && \
chmod +x Xara-Studio-v9.5.1-x86_64.AppImage && \
./Xara-Studio-v9.5.1-x86_64.AppImage
```

---

## Temel Yetenekler

### 1. Video Dönüştürme, AI Büyütme & Hibrit Donanım Motoru
- **Çoklu GPU & CPU Kodlayıcılar (0-Tiling Kilitli):** Donanım AMF (`AV1 / HEVC / H.264`), NVENC (`AV1 / HEVC / H.264`), QSV (`AV1 / HEVC / H.264`) ve yazılım `SVT-AV1 Essential`, `SVT-AV1`, `x265`, `x264`, `ProRes 422`, `DNxHR HQX`, `FFV1`.
- **Lineer HDR → SDR Ton Eşleme & 10-Bit Renk:** 32-bit lineer ışık uzayında `BT.2390 / Hable / Mobius / Reinhard` ton eşleme, 3D `.cube` LUT desteği, renk eğrileri, gürültü azaltma ve uyarlamalı keskinleştirme.
- **Hibrit P+E Çekirdek Zamanlayıcı & Akıllı Donanım Sihirbazı:** Windows `GetSystemCpuSetInformation` ve Linux `sysfs` üzerinden P-çekirdek / E-çekirdek ayrımı, tek tıkla donanım kalibrasyonu ve dahili 1080p/4K **Xara Skoru + SSIM Benchmark**.
- **Dağıtık LAN Render Düğümü:** Yerel ağdaki ikinci bilgisayarı paylaşımlı güvenlik belirteci (`X-Xara-Token`) ile render düğümü olarak çalıştırın.

### 2. Sıfır Gecikmeli & Çökme Korumalı Ekran Kaydedici
- **Çökme Korumalı fMP4 Kayıt & Anlık `+faststart` Remux:** `.mp4` ekran kayıtları parça parça (`frag_keyframe+empty_moov+default_base_moof`) yazılır; elektrik kesintisinde bile dosya bozulmaz, temiz durdurmada anında kayıpsız `+faststart` optimize edilir.
- **Ultra Düşük Gecikmeli Mikrofon & 3-İzli Mikser:** Event-driven WASAPI donanım DMA + 16 KB boru + sıfır lookahead DC-engelli Rust DSP (Windows) ve 5 ms düşük gecikmeli PulseAudio/PipeWire (Linux); Miks Master + Masaüstü + Temiz Mikrofon ayrı izler ve Auto-Duck.
- **Anlık Tekrar (Instant Replay) & Canlı RTMP/RTMPS Yayın:** 15–180 sn döngü tamponu, eşzamanlı yerel kayıt + çoklu RTMP/RTMPS canlı yayın kanalları, canlı bağlantı testi ve PNG logo/zaman damgası katmanı.

### 3. Xara Cut Pro NLE
- **Profesyonel Tek Çubuklu İş İstasyonu:** 40 px birleşik üst çubuk, esnek panel yerleşimi (`Standart / Geniş Önizleme / Sol Müfettiş`), `F11` Clean Feed saf monitör, akordeon müfettiş ve sürüklenebilir hassas sayısal girişler (`Shift` 0.01 hassasiyet · çift tık yaz · sağ tık sıfırla).
- **4-Modlu Yayın Kapsamları & Renk:** 3-yönlü RGB Renk Tekerlekleri, 6 kanallı HSL Seçici Renk Mikseri, Split-Toning, yoğunluklu 3D `.CUBE` LUT, Ayar Katmanı (`ADJ`) ve canlı Rust **Histogram / Luma Waveform / RGB Parade / Vectorscope** kapsamları.
- **NLE Hız, AI & Kurgu Motoru:** 28 görsel efekt + 12 prosedürel SFX, GOP Anahtar Kare İndeksleyici, E-Çekirdek 720p All-Intra Proxy, 64-yuvalı ±30 kare tahmini scrub önbelleği, Atomik WAL, Zaman Çizelgesi Anlık Kopyaları (Snapshots), Çevrimdışı Konuşma Dökümü / Metin Tabanlı Kurgu, Optik Akış (`minterpolate`), 9:16 Otomatik Kadraj, AI Arka Plan Matlama, Ses İzolasyonu (`0–100%`) ve Nesne Takip Maskesi.
- **Stüdyo Değişim & Ekosistem:** OpenTimelineIO (`.otio`), FCPXML (`.fcpxml`), CMX 3600 EDL, 1 tıkla Zaman Damgalı Bölümler (`00:00`), Kayıp Medya Yeniden Bağlama (Relink), Proje Paketleme (Consolidate), `.xarafx` Önayar Paketleri, Korumalı Özel FX Eklenti Kum Havuzu, bağlama duyarlı `Ctrl+K` komutları, 3 marka-bağımsız kısayol profili ve USB MIDI / Jog-Wheel Kontrol Yüzeyi desteği.

---

## v9.5.1 Yenilikleri

- **Sıfır 3. Parti Marka & Saf Xara Studio Kimliği:** Uygulama arayüzü, komut paleti, zaman damgalı bölüm aktarımı, canlı durum paylaşımı (Rich Presence IPC), teknik rehber, Rust hata mesajları ve bu README dahil tüm dokümantasyondan üçüncü parti firma ve platform marka adları temizlendi.
- **Eksiksiz & Güncel Teknik Rehber (199 Madde · TR + EN):** Eski döşeme (`Otomatik döşeme` / `512 px`), `VA-API` ve eski efekt sayıları kaldırılarak 0-Tiling tam kare motoru, çökme korumalı fMP4 +faststart kayıt, 28 FX + 12 SFX Xara Cut Pro, HDR→SDR Ton Eşleme, Hibrit P+E Zamanlayıcı, Dahili Benchmark (Xara Skoru), LAN Render Düğümü, MIDI/Jog-Wheel Kontrol Yüzeyi, All-Intra Proxy/WAL, OTIO/FCPXML/EDL ve Yerel Çökme Tanı Paketi için profesyonel açıklamalar ve uzman önerileri eklendi.
- **%100 Uygulama Geneli İngilizce Dil Kapsamı:** Tüm çalışma alanları, Xara Cut Pro pencereleri, dokunsal Scrub sayısal giriş ipuçları, Performans Analizi/Canlı Monitör araç ipuçları, dinamik bildirimler ve Teknik Rehber reçeteleri sıfır Türkçe sızıntısıyla İngilizceye yayıldı ve otomatik testlerle doğrulandı.

---

<a id="english"></a>

## English

**Xara Studio by EjderG** (*"Xara"* is short for **Xaragoth's Studio**) is a unified Pure Rust (`Xara Engine+ EG`) + Native Flutter AOT desktop production suite for **Windows x64** and **Linux x86_64**, combining multi-GPU video encoding, Hybrid P+E core scheduling, full-frame ONNX AI upscaling & RIFE frame interpolation, crash-safe zero-latency screen recording & RTMP streaming, and the multi-track **Xara Cut Pro** NLE.

### What's New in v9.5.1
- **Zero 3rd-Party Brands & Pure Xara Studio Identity:** Purged all third-party company and platform brand names across the entire UI, command palette, timestamped chapter export, live status presence (Rich Presence IPC), technical guide, Rust diagnostics, and repository documentation.
- **Complete & Up-To-Date Technical Guide (199 Entries · TR + EN):** Removed outdated tiling, VA-API, and legacy FX descriptions; added professional explanations and expert advice for 0-Tiling full-frame processing, crash-safe fMP4 +faststart recording, 28 FX + 12 SFX Xara Cut Pro, HDR→SDR Tone Mapping, Hybrid P+E Core Scheduling, Built-In Benchmark (`Xara Score` + SSIM), Distributed LAN Render Node, Hardware MIDI/Jog-Wheel Control Surface, All-Intra Proxy/WAL, OTIO/FCPXML/EDL Interchange, and Local Crash Diagnostics.
- **100% App-Wide English Language Parity:** Completed full English translation coverage across every workspace, Xara Cut Pro modal, tactile scrub numeric tooltip, Performance/Monitor hover tooltip, dynamic toast notification, and Technical Guide playbook—locked in with automated UI & tooltip regression tests.

### Quick Install
- **Windows x64:** Existing installations update directly inside the app via RSA-SHA256 signed delta channels. For fresh installs, run [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) and check for updates in-app.
- **Linux x86_64:** Download [Xara-Studio-v9.5.1-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.5.1/Xara-Studio-v9.5.1-x86_64.AppImage) and its `.sha256`, verify with `sha256sum -c`, `chmod +x`, and launch (requires system `ffmpeg` and `ffprobe`).

---

## Telif Hakkı & Lisans / Copyright & License

**Copyright © 2025–2026 EjderG (EjderGörkem) · Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**

Xara Studio (*Xaragoth's Studio*) ve Xara Engine+ EG özel mülkiyet yazılımdır. Yazılı izin olmadan kopyalanamaz, değiştirilemez, tersine mühendislik yapılamaz veya yeniden dağıtılamaz.
