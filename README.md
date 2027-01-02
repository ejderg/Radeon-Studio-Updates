<p align="center">
  <img src="xara-studio.png" alt="Xara Studio by EjderG" width="104" />
</p>

<h1 align="center">Xara Studio by EjderG</h1>

<p align="center">
  <strong>Xaragoth's Studio · Xara Engine+ EG · v9.8.1 (Build 90801)</strong><br />
  Saf Rust + Yerel Flutter AOT · Çoklu GPU Video Kodlama, Hibrit Çekirdek Motoru, Sıfır Gecikmeli Kayıt & Xara Cut Pro Çoklu-Sekans NLE<br />
  <em>Pure Rust + Native Flutter AOT · Multi-GPU Video Encoding, Hybrid Core Engine, Zero-Latency Capture & Xara Cut Pro Multi-Sequence NLE</em>
</p>

<p align="center">
  <a href="https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v9.8.1">Sürüm Notları / Release Notes (v9.8.1)</a> ·
  <a href="#kurulum--installation">Kurulum / Installation</a> ·
  <a href="#xara-cut-pro-nle">Xara Cut Pro</a> ·
  <a href="#english">English Overview</a>
</p>

---

## Xara Studio Nedir?

**Xara Studio** (*"Xara"*, **Xaragoth's Studio**'nun kısaltmasıdır), donanım hızlandırmalı çoklu GPU video dönüştürme, tam kare AI çözünürlük artırma ve ara kare üretimi, sıfır gecikmeli çökme korumalı ekran kaydı, canlı RTMP yayın ve stüdyo sınıfı çoklu-sekans video kurgusu (**Xara Cut Pro**) için **Saf Rust** (`Xara Engine+ EG`) ve **yerel Flutter AOT** ile geliştirilmiş tek parçalık masaüstü prodüksiyon stüdyosudur.

- **~1 ms Endüstriyel Tactile Arayüz** — Tek üstten ışık kaynaklı yükseltilmiş tuşlar, oyulmuş göstergeler, %2–4 mat yüzey dokusu, `JetBrains Mono` telemetri, mekanik basma tepkisi ve donanım LED ışıkları.
- **Xara Cut Pro v9.8 Çoklu-Sekans & Akıllı Senkronizasyon** — Aynı medya havuzundan bağımsız 16:9 ve 9:16 sekanslar, döngü korumalı iç içe kompozisyonlar, süre değişiminde sekans bazlı onay (ör. 90→60 / 180→120 kare), rasyonel kare hassasiyeti (1–4 karelik 60 FPS kesimler, `24000/1001`–`60000/1001`), sınırsız (`>32 / 300+` kaynak) pencereli render ve 8 ortak zaman çizelgeli stüdyo çalışma alanı.
- **Hibrit P+E Çekirdek & 0-Tiling Motoru** — Ağır kodlama ve NLE dışa aktarımı P-çekirdeklere; GOP indeksleme, All-Intra Proxy, atomik WAL, tanı paketi ve LAN render dinleyicisi E-çekirdeklere yönlendirilir.
- **Tam Çift Dilli Deneyim (TR + EN) & Platform Eşitliği** — Windows x64 ve Linux x86_64 üzerinde birebir aynı Tactile arayüz, %100 Türkçe/İngilizce dil desteği, 199 maddelik Teknik Rehber ve RSA-SHA256 imzalı uygulama içi güncelleme kanalı.

---

## Kurulum / Installation

| Platform | İndirme / Download | Doğrulama / Checksum | Notlar |
| :--- | :--- | :--- | :--- |
| **Windows x64** | [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe.sha256) | Kurulum sonrası uygulama içinden **v9.8.1**'a tek tıkla imzalı güncelleme |
| **Linux x86_64** | [Xara-Studio-v9.8.1-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.8.1/Xara-Studio-v9.8.1-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.8.1/Xara-Studio-v9.8.1-x86_64.AppImage.sha256) | Doğrudan çalıştırılabilir; ONNX & RIFE modelleri gömülüdür |

### Windows x64
1. Mevcut bir Xara Studio kurulumunuz varsa uygulamayı açıp **Hakkında → Güncelle** ile doğrudan **v9.8.1** sürümüne geçebilirsiniz (RSA-SHA256 imzalı delta güncelleme; hesap gerekmez).
2. Yeni kurulum için kurulum dosyasını indirip özet değerini doğrulayın:
```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.5.0-Win64.exe
```

### Linux x86_64 (AppImage)
`AppImage` ve `.sha256` dosyasını aynı klasöre indirip doğrulayın ve çalıştırın (`ffmpeg` ve `ffprobe` sistemde kurulu olmalıdır):
```bash
sha256sum -c Xara-Studio-v9.8.1-x86_64.AppImage.sha256 && \
chmod +x Xara-Studio-v9.8.1-x86_64.AppImage && \
./Xara-Studio-v9.8.1-x86_64.AppImage
```

---

## Temel Yetenekler

### 1. Video Dönüştürme, AI Büyütme & Hibrit Donanım Motoru
- **Çoklu GPU & CPU Kodlayıcılar (0-Tiling Kilitli):** Donanım AMF (`AV1 / HEVC / H.264`), NVENC (`AV1 / HEVC / H.264`), QSV (`AV1 / HEVC / H.264`) ve yazılım `SVT-AV1 Essential`, `SVT-AV1`, `x265`, `x264`, `ProRes 422`, `DNxHR HQX`, `FFV1`.
- **Lineer HDR → SDR Ton Eşleme & 10-Bit Renk:** 32-bit lineer ışık uzayında `BT.2390 / Hable / Mobius / Reinhard` ton eşleme, 3D `.cube` LUT desteği, renk eğrileri, gürültü azaltma ve uyarlamalı keskinleştirme.
- **Hibrit P+E Çekirdek Zamanlayıcı & Dahili Benchmark:** P-çekirdek / E-çekirdek yönlendirmesi, Akıllı Donanım Sihirbazı, dahili 1080p/4K **Xara Skoru + SSIM Benchmark** ve **Dağıtık LAN Render Düğümü**.

### 2. Sıfır Gecikmeli & Çökme Korumalı Ekran Kaydedici
- **Çökme Korumalı fMP4 Kayıt & Anlık `+faststart` Remux:** `.mp4` ekran kayıtları parça parça (`frag_keyframe+empty_moov+default_base_moof`) yazılır; temiz durdurmada anında kayıpsız `+faststart` optimize edilir.
- **Ultra Düşük Gecikmeli Mikrofon & 3-İzli Mikser:** Event-driven WASAPI donanım DMA + 16 KB boru + sıfır lookahead Rust DSP (Windows) ve 5 ms PulseAudio/PipeWire (Linux); Miks Master + Masaüstü + Temiz Mikrofon ayrı izler ve Auto-Duck.
- **Anlık Tekrar (Instant Replay) & Canlı RTMP/RTMPS Yayın:** 15–180 sn döngü tamponu, eşzamanlı yerel kayıt + çoklu RTMP/RTMPS canlı yayın kanalları ve canlı bağlantı testi.

### 3. Xara Cut Pro NLE (v9.8)
- **Tek Kare Hassasiyeti & Rasyonel Zaman Tabanı:** 80 ms alt klip sınırı kaldırıldı; 60 FPS ve kesirli yayın hızlarında (`24000/1001`, `30000/1001`, `60000/1001`) 1–4 karelik kesimler, tam kaynak kareli önizleme önbelleği ve tek eğride ileri/tut/ters **Time Remapping**.
- **Çoklu Sekans, Akıllı Senkronizasyon & Sınırsız (>32 / 300+) Çok-Kaynaklı Render:** Ortak Medya Havuzu, 1 tıkla bağımsız `9:16` dikey kopya, döngü korumalı iç içe kompozisyonlar, süre değişiminde sekans bazlı onay, parmak izi doğrulamalı (`size + head SHA-256`) Relink ve pencere başına en fazla 20 açık çözücülü sınırsız pencereli render motoru.
- **8 Ortak Çalışma Alanı & Pro Motorlar:** Medya, Kurgu, Hareket, VFX, Renk, Ses, Altyazılar ve Dışa Aktarma; `Ripple/Roll/Slip/Slide/J-Cut/L-Cut`, Makro Düzenleyici, Çoklu Kamera Ses Hizalama, İmleç Auto-Zoom, bağımsız konuşma dili + doğrulanmış STT/VAD ayrımı, güvenli İfade Değerlendirici, Katman Bağlama/Null Object, sıfır taşmalı tek karelik Impact Frame, deterministik tohumlu parçacıklar, Renk Düğüm Grafiği + denetimli `.cube` LUT, 10-bit `yuv420p10le` bütünlüğü, Pro Ses Konsolu + True Peak/LUFS, dondurulmuş revizyonlu çoklu dışa aktarım kuyruğu ve `.xaratpl` / OTIO / FCPXML / EDL paket değişimi.

---

## v9.8.1 Yenilikleri

- **Tek Kare Doğruluğu & Rasyonel Zaman Tabanı:** 80 ms sınırı kaldırıldı (`1–4` kare 60 FPS kesimleri + kesirli `24000/1001`–`60000/1001`), tam kare anahtarlı scrub önbelleği ve sürekli Zaman Yeniden Eşleme eklendi.
- **Çoklu Sekans (v2) & Akıllı Senkronizasyon:** Bağımsız `16:9` / `9:16` sekanslar, iç içe kompozisyon döngü koruması, süre sabitken otomatik yayılım ve süre değiştiğinde sekans bazlı onay + tek adımlı atomik geri alma eklendi.
- **Sınırsız (>32 / 100 / 300+) Pencereli Render & 10-Bit Bütünlüğü:** 32 kaynak sınırı kalktı; 32.→33. kaynak sınırındaki geçiş ve sürekli ses korunur, 10-bit `yuv420p10le` hat korunur ve dondurulmuş revizyonlu çoklu kuyruk + gerçek 2-karelik donanım kodlayıcı doğrulama eklendi.
- **8 Çalışma Alanı, Yaratıcı VFX, Renk Düğümleri & Pro Ses Konsolu:** İfade Değerlendirici, Katman Bağlama/Null Object, tek karelik Impact Frame, deterministik parçacıklar, Renk Düğüm Grafiği + denetimli `.cube` LUT, Pro Ses Konsolu + True Peak/LUFS, Çoklu Kamera Ses Hizalama, İmleç Auto-Zoom, `.xaratpl` şablon paketleri ve 4 zorunlu stüdyo kabul senaryosu (Win + Linux CI) doğrulandı.

---

<a id="english"></a>

## English

**Xara Studio by EjderG** (*"Xara"* is short for **Xaragoth's Studio**) is a unified Pure Rust (`Xara Engine+ EG`) + Native Flutter AOT desktop production suite for **Windows x64** and **Linux x86_64**, combining multi-GPU video encoding, Hybrid P+E core scheduling, full-frame ONNX AI upscaling & RIFE frame interpolation, crash-safe zero-latency screen recording & RTMP streaming, and the multi-sequence **Xara Cut Pro** NLE.

### What's New in v9.8.1
- **Single-Frame Accuracy & Rational Timebase:** Removed the legacy 80 ms clip floor (`1–4` frame 60 FPS cuts + fractional `24000/1001`–`60000/1001`), exact frame-indexed scrub preview cache (`Fast / Final 1:1`), and continuous forward/hold/reverse Time Remapping.
- **Versioned Multi-Sequence Projects (v2) & Smart Sync:** Shared deduplicated Media Pool, 1-click independent `9:16` Vertical Copy, cycle-guarded nested compositions, auto-propagating same-duration edits, per-sequence duration-change approval (`90→60` / `180→120` frames) with 1-step atomic Undo, non-destructive v1 migration, and fingerprint-verified Smart Relink (`size + head SHA-256`).
- **Unlimited (>32 / 100 / 300+) Windowed Multi-Source Render & 10-Bit Integrity:** Removed the 32-source hard cap via bounded `<=20`-decoder windows preserving transitions, music, and captions across boundaries; end-to-end 10-bit `yuv420p10le`, frozen-revision isolated multi-job deliver queue, and real 2-frame hardware encoder capability probing.
- **8 Shared-Timeline Workspaces & Pro Studio Engines:** Media, Edit, Motion, VFX, Color, Audio, Captions, and Deliver; `Ripple/Roll/Slip/Slide/J-Cut/L-Cut` trim modes, Macro Editor, Multi-Cam Audio Sync, Cursor Auto-Zoom, independent speech language + verified STT vs VAD separation, safe Expression Editor, Layer Parenting / Null Object, zero-bleed 1-frame Impact Hits, deterministic seeded particles, Color Node Graph + checked `.cube` LUT export, Pro Audio Console + True Peak/LUFS, `.xaratpl` cross-platform bundles, and automated 4-scenario verification on both Windows and Linux CI.

### Quick Install
- **Windows x64:** Existing installations update directly inside the app via RSA-SHA256 signed delta channels. For fresh installs, run [XaraStudio-Setup-v8.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) and check for updates in-app.
- **Linux x86_64:** Download [Xara-Studio-v9.8.1-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v9.8.1/Xara-Studio-v9.8.1-x86_64.AppImage) and its `.sha256`, verify with `sha256sum -c`, `chmod +x`, and launch (requires system `ffmpeg` and `ffprobe`).

---

## Telif Hakkı & Lisans / Copyright & License

**Copyright © 2025–2026 EjderG (EjderGörkem) · Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**

Xara Studio (*Xaragoth's Studio*) ve Xara Engine+ EG özel mülkiyet yazılımdır. Yazılı izin olmadan kopyalanamaz, değiştirilemez, tersine mühendislik yapılamaz veya yeniden dağıtılamaz.
