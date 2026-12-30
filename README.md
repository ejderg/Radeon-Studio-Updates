# Xara Studio by EjderG

**v7.0.0 Stable · Xara Engine+ EG · Windows x64 & Linux x86_64**
**"Xara", EjderG ve arkadaşları tarafından kurulan Xaragoth's Studio'nun kısaltmasıdır ("Xara" = *Xaragoth's Studio*).**
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**

> **Türkçe** · [English ↓](#english)

---

## Xara Studio Nedir? / Ne Yapar?

**Xara Studio**, Windows ve Linux için geliştirilmiş yüksek performanslı bir **video kodlama, yapay zeka büyütme, kare hızı artırma ve ekran kayıt stüdyosudur** (**Xara Engine+ EG** · Saf Rust + Yerel Flutter AOT):

- **Video Kodlama (Encode & Transcode):**
  - **AMD GPU Donanım Kodlama:** Windows'ta AMF, Linux'ta VA-API üzerinden **AV1**, **HEVC (H.265 10-bit)** ve **H.264**.
  - **CPU & Mastering Kodlayıcıları:** **SVT-AV1 Essential 4.3.1**, `libsvtav1`, `libx265`, `libx264`, **ProRes 422**, **DNxHR HQX (4:2:2)**, **FFV1 (Kayıpsız)** ve **VP9**.
  - HandBrake tarzı **MP4 Web Optimizasyonu (`-movflags +faststart`)**, sabit kare hızı (**CFR**), boyut hedefleme (örn. Discord `< 10 MB`), iki geçişli kodlama, toplu video kuyruğu, klasör izleme (Watch Folder), zamanlama ve VMAF/SSIM kalite kıyaslama laboratuvarı.
- **Yapay Zeka Büyütme (AI Upscale · DirectML ONNX):**
  - RealESRGAN, AnimeVideoV3, Anime4K Restore ve özel `.onnx` süper çözünürlük modelleriyle 2×–4× büyütme, FP16 hızlandırma, çoklu akış ve çift model zincirleme.
- **Kare Hızı Artırma (RIFE AI Frame Interpolation):**
  - RIFE v4.x optik akış ile videoları 60 / 120 / 240 FPS'e çıkarma, sahne algılama ve sabit kare atlama.
- **Renk Yönetimi, Filtreler & Ses/Altyazı:**
  - HDR → SDR ton eşleme, BT.709 / BT.2020 renk uzayı, 3D LUT (`.cube`), canlı ton eğrisi, gürültü/bant/blok/hale giderme, uyarlamalı keskinlik (CAS), bölgesel filtre, LUFS ses normalizasyonu ve SRT/ASS altyazı gömme veya koruma.
- **Ekran Kaydedici Pro (Windows & Linux · Çoklu GPU + Broadcast Mikrofon DSP):**
  - **AMD GPU AMF / VA-API** (AV1, HEVC 10-bit, H.264)
  - **NVIDIA NVENC** (AV1, HEVC 10-bit, H.264)
  - **Intel Quick Sync Video / QSV** (AV1, HEVC 10-bit, H.264)
  - 5 modlu **Broadcast Stüdyo Mikrofon DSP** (`anlmdn` + yumuşak dizli gürültü kapısı + 4-bant vokal EQ + `deesser` + `alimiter` + isteğe bağlı RNNoise `.rnnn`), konuşurken oyun/masaüstü sesini pürüzsüz kısan **Auto-Ducking (`sidechaincompress`)**, **Anlık Tekrar (Instant Replay)** tamponu, küresel kısayollar ve çoklu ses izi (multi-track) kaydı.
- **Kişiselleştirme & Entegrasyonlar:**
  - 38 yerleşik tema, 3D yüzey dokuları ve HSL **Tema Stüdyosu**, anında **Türkçe / English** arayüz dili ve **Discord Rich Presence** (`Encoding...` / `Recording...`).

---

## İndirme ve kurulum · v7.0.0

### Windows x64

[XaraStudio-Setup-v7.0.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/XaraStudio-Setup-v7.0.0-Win64.exe) · [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/XaraStudio-Setup-v7.0.0-Win64.exe.sha256)

Mevcut v6.13.0 kullanıcıları uygulama içindeki **Güncellemeler** penceresinden tek tıkla otomatik olarak **Xara Studio v7.0.0** sürümüne geçebilir. Temiz kurulum için yukarıdaki kurulum dosyasını indirip çalıştırın.

### Linux x86_64

[Linux paketi](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/Xara-Studio-Linux-x86_64-v7.0.0.tar.gz) · [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/Xara-Studio-Linux-x86_64-v7.0.0.tar.gz.sha256)

**Gereksinimler** — glibc 2.34 veya üzeri, GTK 3, EGL, OpenGL ES, FFmpeg, FFprobe ve OpenSSL. Linux Mint 21/22 ve Ubuntu 22.04/24.04 için eksik paketleri şu komutla kurabilirsiniz:

`ash
sudo apt update && sudo apt install -y curl ffmpeg openssl libgtk-3-0 libegl1 libgles2 libgl1 libgl1-mesa-dri
`

Aşağıdaki iki yöntemden birini seçin. Bloklar bağımsızdır ve indirilen arşivin SHA-256 özetini doğrular.

<a id="linux-system"></a>

#### Sistem geneli kurulum veya onarım

Bloğun tamamını normal kullanıcı terminaline yapıştırın. Betik, sistem dosyaları için sudo izni ister. Kullanıcı hizmeti oturum sahibine kurulur.

`ash
(
  set -eu
  tmp="$(mktemp -d)"
  trap 'rm -rf -- "${tmp:?}"' EXIT
  curl -fL --retry 3 "https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/Xara-Studio-Linux-x86_64-v7.0.0.tar.gz" -o "$tmp/studio.tar.gz"
  printf '%s  %s\n' "d0f401258b27d7aae92b1b7f3d2721bfd91b2e2dd1314d0f16f19560fe5932c4" "$tmp/studio.tar.gz" | sha256sum -c -
  tar -xzf "$tmp/studio.tar.gz" -C "$tmp"
  "$tmp/xara-studio-linux/install-system.sh"
  if [ -f "${XDG_DATA_HOME:-$HOME/.local/share}/applications/xara-studio.desktop" ]; then
    /opt/xara-studio/install-desktop.sh
  fi
)
`

Yeni bir terminalde `xara-studio` komutunu çalıştırın. Hedefi kontrol etmek için `readlink -f /usr/local/bin/xara-studio` komutu `/opt/xara-studio/xara-studio` döndürmelidir.

<a id="linux-user"></a>

#### Yalnızca mevcut kullanıcı için kurulum

`ash
(
  set -eu
  tmp="$(mktemp -d)"
  trap 'rm -f -- "$tmp/studio.tar.gz" && rmdir -- "$tmp"' EXIT
  curl -fL --retry 3 "https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/Xara-Studio-Linux-x86_64-v7.0.0.tar.gz" -o "$tmp/studio.tar.gz"
  printf '%s  %s\n' "d0f401258b27d7aae92b1b7f3d2721bfd91b2e2dd1314d0f16f19560fe5932c4" "$tmp/studio.tar.gz" | sha256sum -c -
  mkdir -p "$HOME/XaraStudio"
  tar -xzf "$tmp/studio.tar.gz" -C "$HOME/XaraStudio" --strip-components=1
  "$HOME/XaraStudio/install-desktop.sh"
)
`

Uygulamalar menüsünden veya `"$HOME/XaraStudio/xara-studio"` komutuyla başlatın.

---

## Sürüm ve imza doğrulaması

- **v7.0.0 · Build 70000** — Güncelleme kanalları RSA-3072 ve SHA-256 ile doğrulanır.
- **Yasal Haklar:** Bu depo yalnızca derlenmiş yayın dosyalarını ve imzalı güncelleme kanallarını barındırır; kaynak kodu içermez. "Xara", EjderG ve arkadaşları tarafından kurulan **Xaragoth's Studio**'nun kısaltmasıdır. Tüm hakları **EjderG (EjderGörkem) / Xaragoth's Studio** adına saklıdır ([LICENSE](LICENSE), [COPYRIGHT.txt](COPYRIGHT.txt)).

---

<a id="english"></a>

## English — What is Xara Studio?

**Xara Studio** (**Xara Engine+ EG** · Pure Rust + Native Flutter AOT) is an all-in-one **video encoding, AI upscaling, frame interpolation, color grading, and multi-GPU hardware screen recording studio** for **Windows x64** and **Linux x86_64**:

- **Video Encoding & Transcoding:**
  - **AMD GPU Hardware Encoding:** **AV1**, **HEVC (H.265 10-bit)**, and **H.264** via AMF (Windows) and VA-API (Linux).
  - **CPU & Mastering Codecs:** **SVT-AV1 Essential 4.3.1**, `libsvtav1`, `libx265`, `libx264`, **ProRes 422**, **DNxHR HQX (4:2:2)**, **FFV1 (Lossless)**, and **VP9**.
  - HandBrake-style **MP4 Web Optimization (`-movflags +faststart`)**, Constant Frame Rate (**CFR**), target file size (e.g., Discord `< 10 MB`), two-pass encoding, batch queue, Watch Folder automation, scheduling, and VMAF/SSIM benchmark lab.
- **AI Super-Resolution Upscaling (DirectML ONNX):**
  - 2×–4× upscaling with RealESRGAN, AnimeVideoV3, Anime4K Restore, and custom `.onnx` models, FP16 inference acceleration, multi-stream execution, and dual-model chaining.
- **AI Frame Interpolation (RIFE):**
  - Smooth 60 / 120 / 240 FPS motion interpolation using RIFE v4.x optical flow with scene-cut detection and static frame reuse.
- **Color Management, Filters & Audio/Subtitles:**
  - HDR → SDR tone mapping, BT.709 / BT.2020 color spaces, 3D `.cube` LUTs, live tone curve, denoise/deband/deblock/dehalo, adaptive sharpening (CAS), regional filters, LUFS loudness normalization, and SRT/ASS subtitle passthrough or burn-in.
- **Screen Recorder Pro (Windows & Linux · Multi-GPU + Broadcast Mic DSP):**
  - **AMD GPU AMF / VA-API**, **NVIDIA NVENC**, and **Intel Quick Sync Video / QSV** (AV1, HEVC 10-bit, H.264).
  - 5-mode **Broadcast Studio Mic DSP** (`anlmdn` + smooth-knee noise gate + 4-band vocal EQ + `deesser` + `alimiter` + optional RNNoise `.rnnn`), **Auto-Ducking (`sidechaincompress`)**, **Instant Replay** buffer, global hotkeys, and multi-track audio recording.
- **Customization & Integrations:**
  - 38 built-in themes, 3D surface finishes & HSL **Theme Studio**, instant **Turkish / English** language switching, and **Discord Rich Presence** (`Encoding...` / `Recording...`).

### Download and install · v7.0.0

- **Windows x64** — [XaraStudio-Setup-v7.0.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/XaraStudio-Setup-v7.0.0-Win64.exe) · [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/XaraStudio-Setup-v7.0.0-Win64.exe.sha256)
- **Linux x86_64** — [Xara-Studio-Linux-x86_64-v7.0.0.tar.gz](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/Xara-Studio-Linux-x86_64-v7.0.0.tar.gz) · [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.0.0/Xara-Studio-Linux-x86_64-v7.0.0.tar.gz.sha256) (targets glibc 2.34+, GTK 3, EGL, GLES, FFmpeg, FFprobe, and OpenSSL).
- **System installation** — Run the [system block](#linux-system) as your regular user, then run `xara-studio`.
- **Per-user installation** — Run the [user block](#linux-user) and launch from the application menu or with `"$HOME/XaraStudio/xara-studio"`.

### License

- **Copyright:** Proprietary software. "Xara" is the abbreviation of **Xaragoth's Studio** (founded by EjderG and friends). All rights reserved by **EjderG (EjderGörkem) / Xaragoth's Studio** ([LICENSE](LICENSE), [COPYRIGHT.txt](COPYRIGHT.txt)). This repository hosts compiled release artifacts and RSA-3072 signed update manifests only (no source code).