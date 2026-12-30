# Xara Studio by EjderG · v7.1.0 (Stable)

<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="96" />
</p>

> **Resmî Yayın & İmzalı Otomatik Güncelleme Deposu / Official Release & Signed Auto-Update Channel**
> **Xara** = **Xaragoth's Studio** · **Motor / Engine:** `Xara Engine+ EG` (Saf Rust + Yerel Flutter AOT)
> **Telif Hakkı / Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio — Tüm Hakları Saklıdır / All Rights Reserved.**

---

## 🇹🇷 Türkçe

### Xara Studio Nedir?
**Xara Studio**, EjderG (Xaragoth's Studio) tarafından sıfırdan geliştirilen **Saf Rust (`Xara Engine+ EG`) + Yerel Flutter AOT** tabanlı, Windows x64 ve Linux x86_64 için yüksek performanslı video işleme, yapay zeka büyütme ve ekran kayıt stüdyosudur.

- **Çoklu Donanım & Yazılım Video Kodlama:** AV1 (`SVT-AV1 Essential`, `libsvtav1`, `av1_amf`, `av1_vaapi`), HEVC / H.265 (`libx265`, `hevc_amf`, `hevc_vaapi`), H.264 (`libx264`, `h264_amf`, `h264_vaapi`), VP9, ProRes, FFV1, DNxHR, 10-bit HDR, Dinamik İş Paylaşımlı Paralel GOP ve HandBrake tarzı MP4 Web Faststart.
- **Yapay Zeka (AI) Video Büyütme & RIFE Ara Kare Üretimi:** DirectML ONNX (Auto-FP16) ile 2×/4× süper çözünürlük büyütme, RIFE v4 optik akış 60/120+ FPS kare üretimi, birleşik DirectML → P010LE / YUV420 sıfır-ara-bellek hattı ve Quality Guardian 2.0 renk aralığı doğrulaması.
- **YouTuber Stüdyo Ekran Kaydedici Pro (Windows & Linux):** AMD AMF/VA-API, NVIDIA NVENC ve Intel QSV donanım kaydı, Facecam/Webcam PiP katmanı (konum, boyut, ayna modu), YouTube 4K60 / Oyun 60 Pro / E-Spor 120–240 / Shorts 9:16 / Eğitim+Podcast / Kurgu Master profilleri, 5 kademeli Broadcast Mikrofon DSP + Auto-Ducking, Çoklu Ses İzi, Anlık Tekrar tamponu, YouTube Bölüm İşaretleri (`.chapters.txt`) ve Hızlı Klip Kesici.
- **Evrensel Gerçek GPU Algılama & Discord Rich Presence:** Windows (DXGI) ve Linux (DRM / `lspci` / `nvidia-smi`) üzerinde AMD Radeon, NVIDIA GeForce RTX ve Intel Arc ekran kartlarını otomatik algılar; üst çubukta, Performans Analizinde, Ekran Kaydedici Pro'da ve Discord durumunda gösterir.
- **Sıfır Outline 3D Sıvı Cam Arayüz:** 38 özel tema, 3D Sıvı Cam kapsüller, profesyonel CRF/QVBR kalite kademesi çubuğu, Türkçe & İngilizce anında dil değişimi ve RSA-3072 imzalı otomatik güncelleme.

### İndirme & Kurulum (v7.1.0)

#### Windows (x64)
1. [Releases sayfasından](https://github.com/ejderg/Xara-Studio-Updates/releases/latest) **`XaraStudio-Setup-v7.1.0-Win64.exe`** dosyasını indirin.
2. Çift tıklayarak kurulumu tamamlayın (FFmpeg, DirectML/ONNX ve tüm gerekli bileşenler dahildir).

#### Linux (x86_64 · Tek Dosya `.AppImage`)
> **Gereksinim:** `ffmpeg` ve `libgtk-3-0` (Ubuntu 22.04/24.04, Linux Mint 21/22, Arch, Fedora, Pop!_OS uyumlu · `GLIBC <= 2.34`).

```bash
# 1) Tek dosya AppImage paketini indirin ve çalıştırma izni verin
curl -fL "https://github.com/ejderg/Xara-Studio-Updates/releases/latest/download/Xara-Studio-v7.1.0-x86_64.AppImage" -o Xara-Studio-v7.1.0-x86_64.AppImage
chmod +x Xara-Studio-v7.1.0-x86_64.AppImage

# 2) Doğrudan başlatın (FUSE yoksa --appimage-extract-and-run ekleyin)
./Xara-Studio-v7.1.0-x86_64.AppImage
```

> **Not:** FUSE (`libfuse2`) kurulu olmayan sistemlerde:
> ```bash
> ./Xara-Studio-v7.1.0-x86_64.AppImage --appimage-extract-and-run
> ```

---

## 🇬🇧 English

### What is Xara Studio?
**Xara Studio** (`Xara` = **Xaragoth's Studio**, created by **EjderG**) is a native **Pure Rust (`Xara Engine+ EG`) + Flutter AOT** desktop workstation for **Windows x64** and **Linux x86_64**, engineered for ultra-fast video encoding, AI upscaling & frame interpolation, and pro-grade screen recording.

- **Multi-Codec Hardware & CPU Encoding:** AV1 (`SVT-AV1 Essential`, `libsvtav1`, `av1_amf`, `av1_vaapi`), HEVC (`libx265`, `hevc_amf`, `hevc_vaapi`), H.264 (`libx264`, `h264_amf`, `h264_vaapi`), VP9, ProRes, FFV1, DNxHR, 10-bit HDR, Dynamic Work-Stealing Parallel GOP, and MP4 Web Faststart.
- **AI Super-Resolution & RIFE Frame Interpolation:** DirectML ONNX (Auto-FP16) 2×/4× upscaling, RIFE v4 optical-flow interpolation (60/120+ FPS), fused DirectML → P010LE / YUV420 zero-intermediate pipeline, and Quality Guardian 2.0 broadcast range verification.
- **YouTuber Studio Screen Recorder Pro (Windows & Linux):** Hardware AMD AMF/VA-API, NVIDIA NVENC, and Intel QSV capture, Webcam/Facecam PiP overlay, YouTube 4K60 / Gaming 60 Pro / Esports 120–240 / Shorts 9:16 / Tutorial+Podcast / Editing Master presets, 5-mode Studio Microphone DSP + Auto-Ducking, Multi-Track Audio, Instant Replay buffer, YouTube Chapter Markers (`.chapters.txt`), and Lossless/Discord Clip Cutter.
- **Universal Real GPU Detection & Discord Rich Presence:** Automatically detects your real discrete AMD Radeon, NVIDIA GeForce RTX, or Intel Arc GPU across the top bar, Performance Profiler, Screen Recorder, and Discord Rich Presence.
- **Zero-Outline 3D Liquid Glass UI:** 38 curated themes, 3D Liquid Glass capsules, codec-aware Pro CRF/QVBR quality tiers, instant Turkish & English switching, and RSA-3072 signed auto-updates.

### Download & Install (v7.1.0)

#### Windows (x64)
Download and run **`XaraStudio-Setup-v7.1.0-Win64.exe`** from [GitHub Releases](https://github.com/ejderg/Xara-Studio-Updates/releases/latest).

#### Linux (x86_64 · Single-File `.AppImage`)

```bash
curl -fL "https://github.com/ejderg/Xara-Studio-Updates/releases/latest/download/Xara-Studio-v7.1.0-x86_64.AppImage" -o Xara-Studio-v7.1.0-x86_64.AppImage
chmod +x Xara-Studio-v7.1.0-x86_64.AppImage
./Xara-Studio-v7.1.0-x86_64.AppImage
```

---

## SHA-256 Doğrulama / Verification (`v7.1.0`)

| Dosya / File | SHA-256 |
|---|---|
| `XaraStudio-Setup-v7.1.0-Win64.exe` | `9322254ef0349010006d7fde993b850d1d251fca5df207daedb51459006f61aa` |
| `Xara-Studio-v7.1.0-x86_64.AppImage` | `698f5f55b67e180142f4bbefc4dc4bb623a8dce4e47c94bbfd6fa6285a6e6516` |

---

## Lisans & Güvenlik / License & Security
- Bu depo yalnızca imzalı güncelleme kanallarını (`channels/`), içerik adresli ikili nesneleri (`objects/`) ve resmî yayın paketlerini barındırır; kaynak kodu içermez.
- **Zorunlu Sürüm Politikası:** `v6.10.1` öncesi eski sürümler engellidir; önceki `v6.13.0` / `v7.0.0` kurulumları doğrudan `v7.1.0` sürümüne yükseltilir.
- **Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.**
