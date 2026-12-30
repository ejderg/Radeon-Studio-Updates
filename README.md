<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.1.2 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.1.2` · Build `70102`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.1.2-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.2/XaraStudio-Setup-v7.1.2-Win64.exe) | 494.9 MB | `ec5136a359b3b5c786ca1b9f994b418d56fb919688b0c373eeaaa3ebf8d3ac91` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.1.2-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.2/Xara-Studio-v7.1.2-x86_64.AppImage) | 246.5 MB | `b90994815b87d053d3d6c8d0d53b8bc613cb5cc8954fb2e4e4665892c27deafb` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.1.2-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.2/Xara-Studio-v7.1.2-x86_64.AppImage
chmod +x Xara-Studio-v7.1.2-x86_64.AppImage
./Xara-Studio-v7.1.2-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **21 AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modeli + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir! Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler. Ekran kaydı ve kodlama için sisteminizde `ffmpeg` kurulu olması yeterlidir (`sudo apt install ffmpeg`).

---

## Xara Studio Ne Yapar? / What Does Xara Studio Do?

- **Yüksek FPS Video Kodlama (`Xara Engine+ EG` — Windows & Linux Tam Eşitlik):**
  - Donanım kodlama (hem ana kodlayıcı hem ekran kaydedici): **AMD AMF / VA-API**, **NVIDIA NVENC**, **Intel QSV** (AV1, HEVC 10-bit, H.264).
  - CPU & Mastering kodlama: **SVT-AV1 Essential + AV1 Essential Pro** (hem Windows hem Linux!), **SVT-AV1**, **x265**, **x264**, **ProRes 422**, **DNxHR**, **FFV1**, **VP9** + HandBrake tarzı MP4 Web Optimizasyonu (`+faststart`).
- **31 Dahili AI Büyütme & RIFE Ara Kare Modeli (Win + Linux):**
  - **21 AI Upscale/Restore** + **10 RIFE (`v4.0–v4.10`)** + **FP16** + **RIFE Ensemble** hem Windows (**DirectML GPU**) hem Linux'ta (dahili **`libonnxruntime.so` Çok Çekirdekli SIMD**) kutudan çıkar çıkmaz hazır; eski klasör kurulumları için uygulama içi tek tıkla **"31 Modeli İndir"** desteği; Quality Guardian 2.0 renk & luma doğrulaması.
- **YouTuber Stüdyo Ekran Kaydedici Pro (Win + Linux):**
  - **DXGI / PipeWire / X11** yakalama, **Webcam / Facecam PiP** katmanı, **Broadcast Mikrofon DSP + dahili RNNoise** + **Auto-Ducking**, **Anlık Tekrar (Instant Replay)** tamponu, tek tıkla **Akıllı Donanım Ayarı**, canlı disk süresi & CLIP uyarılı VU metre, küresel kısayollar ve sıfır kare düşümlü CFR kayıt.
- **Adaptif Donanım/UI Zekâsı, Gerçek Çoklu GPU Telemetrisi & 38 Lüks Tema:**
  - Windows'ta **1–2 ms**, Linux harici GPU'larda tam 3D Sıvı Cam ve Linux iGPU/APU'larda **5–12 ms** kare süresi; gerçek AMD APU GTT VRAM + VCN / NVIDIA `nvidia-smi` / Intel GPU telemetrisi, canlı RAM ölçümü + **Belleği Temizle**, **10 gerçek Laboratuvar/Kuyruk motoru**, **Discord Rich Presence** ve tam **Türkçe / English** desteği.

---

## v7.1.2 Yenilikleri & Düzeltmeleri / Changelog

- **Linux Tam Windows Eşitliği:** `SVT-AV1 Essential` + `AV1 Essential Pro` kontrolleri, `FP16`, `RIFE Ensemble`, ana video kodlamada otomatik `AMD VA-API / NVIDIA NVENC / Intel QSV` donanım kodlama, donanım hızlandırmalı VA-API video önizleme ve `yad`/`qarma`/`xsel` masaüstü yedekleri Linux'a eksiksiz eklendi.
- **Linux `.AppImage` Artık 31 AI + RIFE + RNNoise Modeliyle Kurulu Gelir (+ Tek Tık İndirme):** 21 ONNX Süper Çözünürlük, 10 RIFE (`v4.0–v4.10`), `bd.rnnn` RNNoise ve `libonnxruntime.so` v1.23.2 doğrudan `.AppImage` içine gömüldü; eski klasör kurulumlarındaki kullanıcılar için de AI sekmesi ve Model Yöneticisine tek tıkla **"31 Modeli İndir (227 MB)"** düğmesi eklendi.
- **Gerçek Çoklu GPU Linux Telemetrisi & Tek İndirmeli AppImage Güncelleyici:** AMD APU paylaşımlı GTT VRAM + VCN Video Codec aktivitesi, NVIDIA `nvidia-smi` (GPU % / NVENC % / VRAM) ve Intel GPU % ölçümü eklendi; AppImage güncellemeleri artık çift indirme yapmadan canlı MB/sn ilerleme çubuğuyla tek seferde inip anında yenilenir.
- **10 Eksik Laboratuvar & Kuyruk Motoru Tamamlandı:** Kare Sürekliliği (`VFR/CFR`), Kodek / Preset / RIFE Backend Karşılaştırmaları, Akış Kalibrasyonu, Bekleyenlere Toplu Ayar Uygulama, Klasör İzleme, Zamanlanmış Kuyruk Otomatik Başlatıcı, Kayıpsız Klip Birleştirici (`-c copy`) ve Önceki Kuyruğu Geri Alma (`Undo`).
- **Adaptif Donanım, GPU & Kayıt Zekâsı:** İlk açılışta GPU/VRAM/RAM/CPU'ya göre otomatik profil, canlı P95 raster süresine duyarlı adaptif GPU çizim yolu (`Ultra / Dengeli / Lean`), Ekran Kaydedici Pro **Akıllı Ayar**, Performans Analizinde canlı **Uygulama Belleği (RAM)** + **Belleği Temizle** ve FFmpeg 4.4.2 tam uyumluluğu.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
