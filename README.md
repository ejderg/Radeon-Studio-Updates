# Radeon Studio by EjderG

**v6.13.0 Stable · Windows x64 & Linux x86_64**  
**Copyright © 2025–2026 EjderG (EjderGörkem). Tüm Hakları Saklıdır / All Rights Reserved.**

> **Türkçe** · [English ↓](#english)

---

## Radeon Studio Nedir? / Ne Yapar?

**Radeon Studio**, Windows ve Linux için geliştirilmiş kapsamlı bir **video işleme, yapay zeka büyütme, kare hızı artırma ve ekran kayıt stüdyosudur**:

- **Video Kodlama (Encode & Transcode):**
  - **AMD Radeon Donanım Kodlama:** Windows'ta AMF, Linux'ta VA-API üzerinden **AV1**, **HEVC (H.265 10-bit)** ve **H.264**.
  - **CPU & Mastering Kodlayıcıları:** **SVT-AV1 Essential 4.3.1**, `libsvtav1`, `libx265`, `libx264`, **ProRes 422**, **DNxHR HQX (4:2:2)**, **FFV1 (Kayıpsız)** ve **VP9**.
  - Sabit kare hızı (**CFR**), boyut hedefleme (örn. Discord `< 10 MB`), iki geçişli kodlama, toplu video kuyruğu, klasör izleme (Watch Folder), zamanlama ve VMAF/SSIM kalite kıyaslama laboratuvarı.
- **Yapay Zeka Büyütme (AI Upscale · DirectML ONNX):**
  - RealESRGAN, AnimeVideoV3, Anime4K Restore ve özel `.onnx` süper çözünürlük modelleriyle 2×–4× büyütme, FP16 hızlandırma, çoklu akış ve çift model zincirleme.
- **Kare Hızı Artırma (RIFE AI Frame Interpolation):**
  - RIFE v4.x optik akış ile videoları 60 / 120 / 240 FPS'e çıkarma, sahne algılama ve sabit kare atlama.
- **Renk Yönetimi, Filtreler & Ses/Altyazı:**
  - HDR → SDR ton eşleme, BT.709 / BT.2020 renk uzayı, 3D LUT (`.cube`), canlı ton eğrisi, gürültü/bant/blok/hale giderme, uyarlamalı keskinlik (CAS), bölgesel filtre, LUFS ses normalizasyonu ve SRT/ASS altyazı gömme veya koruma.
- **Ekran Kaydedici (Windows & Linux · Çoklu GPU Donanım Desteği):**
  - **AMD Radeon AMF / VA-API** (AV1, HEVC 10-bit, H.264)
  - **NVIDIA NVENC** (AV1, HEVC 10-bit, H.264)
  - **Intel Quick Sync Video / QSV** (AV1, HEVC 10-bit, H.264)
  - DXGI / GDI / X11 / KMS / Wayland yakalama, **Anlık Tekrar (Instant Replay)** tamponu, oyun içi küresel kısayollar, WASAPI Loopback / PipeWire çift kanal ve çoklu iz (multi-track) ses kaydı.
- **Kişiselleştirme & Entegrasyonlar:**
  - 38 yerleşik tema, 3D yüzey dokuları ve HSL **Tema Stüdyosu**, anında **Türkçe / English** arayüz dili ve **Discord Rich Presence** (`Encoding...` / `Recording...`).

---

## İndirme ve Kurulum (v6.13.0)

### Windows x64 (Tek Tık Kurulum)
1. **`RadeonStudio-Setup-v6.13.0-Win64.exe`** dosyasını indirin:
   - [RadeonStudio-Setup-v6.13.0-Win64.exe (v6.13.0)](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/RadeonStudio-Setup-v6.13.0-Win64.exe)
2. Kurulum dosyasını çalıştırın — FFmpeg, SVT-AV1 Essential, DirectML ve ONNX modelleri tek kurulumda hazır gelir.

### Linux x86_64 (Tek Satır Kurulum)
Sistemde `ffmpeg`, `ffprobe` ve `openssl` kurulu olmalıdır:
```bash
curl -fsSL https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz -o /tmp/rs.tar.gz && mkdir -p ~/RadeonStudio && tar -xzf /tmp/rs.tar.gz -C ~/RadeonStudio --strip-components=1 && ~/RadeonStudio/install-desktop.sh
```
Sistem geneli kurulum (`/opt/radeon-studio`, `udev` DRM ve `systemd --user`):
```bash
sudo ~/RadeonStudio/install-system.sh
```

---

## Sürüm Geçerliliği & Güvenlik
- **Zorunlu Minimum Sürüm:** **`v6.13.0`** (`build 61300`). `v6.13.0` altındaki tüm eski sürümler kullanılamaz; açılışta zorunlu olarak **`v6.13.0`** sürümüne güncelleme ister.
- **İmza Doğrulama:** Tüm güncelleme kanalları RSA-2048 (`SHA-256`) ile imzalanır ve dosya bütünlüğü doğrulanır.
- **Yasal Haklar:** Bu depo yalnızca derlenmiş yayın dosyalarını ve imzalı güncelleme kanallarını barındırır; kaynak kodu içermez. Tüm hakları **EjderG (EjderGörkem)** adına saklıdır ([LICENSE](LICENSE), [COPYRIGHT.txt](COPYRIGHT.txt)).

---

<a id="english"></a>

## English — What is Radeon Studio?

**Radeon Studio** is an all-in-one **video encoding, AI upscaling, frame interpolation, color grading, and multi-GPU hardware screen recording studio** for **Windows x64** and **Linux x86_64**:

- **Video Encoding & Transcoding:**
  - **AMD Radeon Hardware Encoding:** **AV1**, **HEVC (H.265 10-bit)**, and **H.264** via AMF (Windows) and VA-API (Linux).
  - **CPU & Mastering Codecs:** **SVT-AV1 Essential 4.3.1**, `libsvtav1`, `libx265`, `libx264`, **ProRes 422**, **DNxHR HQX (4:2:2)**, **FFV1 (Lossless)**, and **VP9**.
  - Constant Frame Rate (**CFR**), target file size (e.g., Discord `< 10 MB`), two-pass encoding, batch queue, Watch Folder automation, scheduling, and VMAF/SSIM benchmark lab.
- **AI Super-Resolution Upscaling (DirectML ONNX):**
  - 2×–4× upscaling with RealESRGAN, AnimeVideoV3, Anime4K Restore, and custom `.onnx` models, FP16 inference acceleration, multi-stream execution, and dual-model chaining.
- **AI Frame Interpolation (RIFE):**
  - Smooth 60 / 120 / 240 FPS motion interpolation using RIFE v4.x optical flow with scene-cut detection and static frame reuse.
- **Color Management, Filters & Audio/Subtitles:**
  - HDR → SDR tone mapping, BT.709 / BT.2020 color spaces, 3D `.cube` LUTs, live tone curve, denoise/deband/deblock/dehalo, adaptive sharpening (CAS), regional filters, LUFS loudness normalization, and SRT/ASS subtitle passthrough or burn-in.
- **Screen Recorder (Windows & Linux · Multi-GPU Hardware Support):**
  - **AMD Radeon AMF / VA-API** (AV1, HEVC 10-bit, H.264)
  - **NVIDIA NVENC** (AV1, HEVC 10-bit, H.264)
  - **Intel Quick Sync Video / QSV** (AV1, HEVC 10-bit, H.264)
  - DXGI / GDI / X11 / KMS / Wayland capture, **Instant Replay** buffer, global in-game hotkeys, WASAPI Loopback / PipeWire dual-channel and multi-track audio recording.
- **Customization & Integrations:**
  - 38 built-in themes, 3D surface finishes & HSL **Theme Studio**, instant **Turkish / English** language switching, and **Discord Rich Presence** (`Encoding...` / `Recording...`).

### Download & Install (`v6.13.0 Stable`)

- **Windows x64 (One-Click Installer — includes FFmpeg, SVT-AV1 Essential, DirectML & ONNX models):**  
  Download and run [`RadeonStudio-Setup-v6.13.0-Win64.exe`](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/RadeonStudio-Setup-v6.13.0-Win64.exe)
- **Linux x86_64 (One-Line Install — requires `ffmpeg`, `ffprobe`, `openssl`):**
  ```bash
  curl -fsSL https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz -o /tmp/rs.tar.gz && mkdir -p ~/RadeonStudio && tar -xzf /tmp/rs.tar.gz -C ~/RadeonStudio --strip-components=1 && ~/RadeonStudio/install-desktop.sh
  ```

### Version Validity & License
- **Mandatory Minimum Version:** **`v6.13.0`** (`build 61300`). Versions older than `v6.13.0` are locked from running and require updating to **`v6.13.0`** via the built-in updater.
- **Copyright:** Proprietary software. All rights reserved by **EjderG (EjderGörkem)** ([LICENSE](LICENSE), [COPYRIGHT.txt](COPYRIGHT.txt)). This repository hosts compiled release artifacts and RSA-2048 signed update manifests only (no source code).
