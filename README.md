<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.1.1 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.1.1` · Build `70101`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.1.1-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.1/XaraStudio-Setup-v7.1.1-Win64.exe) | 494.7 MB | `11475fa16a5c83cecf584232c861fc2ac2cf5ba2f79b06670390c3a910ce55e4` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.1.1-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.1/Xara-Studio-v7.1.1-x86_64.AppImage) | 19.7 MB | `0deb8a59ce97bd63aab67553f9c2601315f79cd1d5961a582b5c84a9160837dd` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.1.1-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.1/Xara-Studio-v7.1.1-x86_64.AppImage
chmod +x Xara-Studio-v7.1.1-x86_64.AppImage
./Xara-Studio-v7.1.1-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır, doğrudan çalışır, resmi `libonnxruntime.so` (v1.23.2) dahildir ve uygulama içinden RSA-3072 imzalı otomatik güncelleme destekler. Ekran kaydı ve kodlama için sisteminizde `ffmpeg` kurulu olması yeterlidir (`sudo apt install ffmpeg`).

---

## Xara Studio Ne Yapar? / What Does Xara Studio Do?

- **Yüksek FPS Video Kodlama (`Xara Engine+ EG`):**
  - Donanım kodlama: **AMD AMF / VA-API**, **NVIDIA NVENC**, **Intel QSV** (AV1, HEVC 10-bit, H.264).
  - CPU & Mastering kodlama: **SVT-AV1 Essential** (Paralel GOP iş paylaşımı), **SVT-AV1**, **x265**, **x264**, **ProRes 422**, **DNxHR**, **FFV1**, **VP9** + HandBrake tarzı MP4 Web Optimizasyonu (`+faststart`).
- **AI Video Büyütme & RIFE Ara Kare Üretimi:**
  - Windows'ta **DirectML GPU** (Auto-FP16), Linux'ta dahili **`libonnxruntime.so` Çok Çekirdekli SIMD** ile 2×/4× AI Upscale ve 60/120 FPS RIFE akıcılık; Quality Guardian 2.0 renk & luma doğrulaması.
- **YouTuber Stüdyo Ekran Kaydedici Pro (Win + Linux):**
  - **DXGI / PipeWire / X11** yakalama, **Webcam / Facecam PiP** katmanı, **Broadcast Mikrofon DSP** + **Auto-Ducking**, **Anlık Tekrar (Instant Replay)** tamponu, canlı disk süresi & CLIP uyarılı VU metre, küresel kısayollar ve sıfır kare düşümlü CFR kayıt.
- **Ultra-Akıcı 0-Outline 3D Sıvı Cam Arayüz & 38 Lüks Tema:**
  - Windows'ta **1–2 ms**, Linux Mesa OpenGL & düşük VRAM iGPU'larda **5–12 ms** kare süresi; minimum boşta RAM/CPU ayak izi (`MALLOC_ARENA_MAX=2` + `malloc_trim(0)`), **Discord Rich Presence** ve tam **Türkçe / English** desteği.

---

## v7.1.1 Yenilikleri & Düzeltmeleri / Changelog

- **Linux 21 ms → 5–12 ms GPU Optimizasyonu:** Tam ekran `FadeTransition` (`saveLayer` FBO) ve pencere başına 40+ gereksiz Mesa OpenGL fragment shader geçişi kaldırıldı; diyalog stencil `ClipRRect` maliyeti temizlendi.
- **Linux Tema Yenilenme/Titreme Hatası Çözüldü:** `_svgMotifCache` taşma döngüsü (`2 → 12`) ve Tema Koleksiyonu kart yenilenmesi düzeltildi, arka plan CPU dalgalanmalarının `eco` modunu tetiklemesi engellendi, `XDG_STATE_HOME` boş değer koruması ve atomik yazma yedeği eklendi.
- **Linux `onnxruntime.dll (DirectML)` Hatası Tamamen Giderildi:** Resmi `libonnxruntime.so` v1.23.2 doğrudan `.AppImage` içine gömüldü; çok çekirdekli Linux ONNX yürütücüsü, yazılabilir AppImage model dizini (`~/.local/state/EjderG/Xara Studio/runtime`), FFmpeg 4.4.2 (`-vsync cfr`) uyumluluğu ve otomatik VA-API donanım doğrulama/yedekleme eklendi.
- **Minimal RAM & Boşta Sıfır Yük:** Linux `MALLOC_ARENA_MAX=2` + `MALLOC_MMAP_THRESHOLD_=131072`, periyodik `malloc_trim(0)` / `SetProcessWorkingSetSize`, 4 MB görsel önbelleği ve pencere simge durumunda GTK3/Windows uyku modu eklendi.
- **Temiz Linux APU/GPU İsimleri & AppImage Servisi:** AMD APU kod adları (`Mendocino` → `AMD Radeon 610M`, `Phoenix` → `780M`, `Rembrandt` → `680M`) temizlendi ve Linux AppImage `systemd --user` başlangıç servisi kalıcı `$APPIMAGE` yoluna bağlandı.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
