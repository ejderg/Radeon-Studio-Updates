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

## İndirme ve kurulum · 6.13.0

**Kurulum düzeltmesi · Derleme 61300**
Sürüm numarası değişmedi. Uygulama güncel görünse bile eski kurulum paketinde kalan hatalar için aşağıdaki adımları kullanın. Önce açık işleri bitirin ve uygulamayı kapatın.

### Windows x64

[RadeonStudio-Setup-v6.13.0-Win64.exe](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/RadeonStudio-Setup-v6.13.0-Win64.exe) · [SHA-256](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/RadeonStudio-Setup-v6.13.0-Win64.exe.sha256)

Kurulum paketi, imzalı 6.13.0 kanalındaki dosyalarla eşitlendi. Artık boş kuyruk dosyası kurmuyor. Windows'ta uygulama zaten çalışıyor ve güncelse yeniden kurulum gerekmez. Eski paketi kullandıysanız düzeltilmiş dosyayı indirip Radeon Studio için ayrılmış kurulum klasörünü seçin.

### Linux x86_64

[Linux paketi](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz) · [SHA-256](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz.sha256)

**`/usr/local/bin/radeon_studio: Böyle bir dosya ya da dizin yok`** hatası için [sistem geneli kurulum](#linux-system) bloğunu çalıştırın. Artık başlatıcı sembolik bağlantıyı izleyerek uygulamayı /opt/radeon-studio içinde bulur. Eski arşivi tekrar kullanmayın.

**Gereksinimler** — glibc 2.34 veya üzeri, GTK 3, EGL, OpenGL ES, FFmpeg, FFprobe ve OpenSSL. Linux Mint 21/22 ve Ubuntu 22.04/24.04 için eksik paketleri şu komutla kurabilirsiniz.

```bash
sudo apt update && sudo apt install -y curl ffmpeg openssl libgtk-3-0 libegl1 libgles2 libgl1 libgl1-mesa-dri
```

Aşağıdaki iki yöntemden birini seçin. Bloklar bağımsızdır ve indirilen arşivin SHA-256 özetini doğrular.

<a id="linux-system"></a>

#### Sistem geneli kurulum veya onarım

Bloğun tamamını normal kullanıcı terminaline yapıştırın. Betik, sistem dosyaları için sudo izni ister. Kullanıcı hizmeti oturum sahibine kurulur. Önceden kullanıcı kurulumu yapmanız gerekmez.

```bash
(
  set -eu
  tmp="$(mktemp -d)"
  trap 'rm -rf -- "${tmp:?}"' EXIT
  curl -fL --retry 3 "https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz" -o "$tmp/studio.tar.gz"
  printf '%s  %s\n' "2fff16e7fcf7feec03eeacbb68d8f2df6fa69617711eb027556b87eeb9ff68a8" "$tmp/studio.tar.gz" | sha256sum -c -
  tar -xzf "$tmp/studio.tar.gz" -C "$tmp"
  "$tmp/radeon-studio-linux/install-system.sh"
  if [ -f "${XDG_DATA_HOME:-$HOME/.local/share}/applications/radeon-studio.desktop" ]; then
    /opt/radeon-studio/install-desktop.sh
  fi
)
```

Yeni bir terminalde `radeon-studio` komutunu çalıştırın. Hedefi kontrol etmek için `readlink -f /usr/local/bin/radeon-studio` komutu `/opt/radeon-studio/radeon-studio` döndürmelidir. Sistem genelinde kurulu dosyaları değiştirmek için aynı bloğu tekrar çalıştırın.

<a id="linux-user"></a>

#### Yalnızca mevcut kullanıcı için kurulum

```bash
(
  set -eu
  tmp="$(mktemp -d)"
  trap 'rm -f -- "$tmp/studio.tar.gz" && rmdir -- "$tmp"' EXIT
  curl -fL --retry 3 "https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz" -o "$tmp/studio.tar.gz"
  printf '%s  %s\n' "2fff16e7fcf7feec03eeacbb68d8f2df6fa69617711eb027556b87eeb9ff68a8" "$tmp/studio.tar.gz" | sha256sum -c -
  mkdir -p "$HOME/RadeonStudio"
  tar -xzf "$tmp/studio.tar.gz" -C "$HOME/RadeonStudio" --strip-components=1
  "$HOME/RadeonStudio/install-desktop.sh"
)
```

Uygulamalar menüsünden veya `"$HOME/RadeonStudio/radeon-studio"` komutuyla başlatın. Bu yöntem /usr/local/bin altında komut oluşturmaz.

---

## Sürüm ve imza doğrulaması

- **6.13.0 · 61300** — Güncelleme kanalları RSA-3072 ve SHA-256 ile doğrulanır.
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

### Download and install · 6.13.0

**Installer fix · Build 61300.** The version is unchanged. Close the application before reinstalling.

- **Windows x64** — [Download the installer](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/RadeonStudio-Setup-v6.13.0-Win64.exe) · [SHA-256](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/RadeonStudio-Setup-v6.13.0-Win64.exe.sha256). The installer now matches the signed channel and no longer includes an empty queue. Select a dedicated Radeon Studio folder.
- **Linux x86_64** — [Download the archive](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz) · [SHA-256](https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz.sha256). The launcher resolves symbolic links. The package targets glibc 2.34 or later and requires GTK 3, EGL, GLES, FFmpeg, FFprobe and OpenSSL.
- **System installation or repair** — Run the entire [system block](#linux-system) as your regular user, then run `radeon-studio`. It downloads and verifies the archive without requiring a user installation. The service belongs to your desktop account.
- **Per-user installation** — Run the [user block](#linux-user) and launch from the application menu or with `"$HOME/RadeonStudio/radeon-studio"`. Choose one installation method.

### License

- **Copyright:** Proprietary software. All rights reserved by **EjderG (EjderGörkem)** ([LICENSE](LICENSE), [COPYRIGHT.txt](COPYRIGHT.txt)). This repository hosts compiled release artifacts and RSA-3072 signed update manifests only (no source code).
