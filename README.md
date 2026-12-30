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
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.1.2-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.2/XaraStudio-Setup-v7.1.2-Win64.exe) | 494.9 MB | `3ddb15a0ca488120f4f8b863635387759e89f35452e563b24759bffa46e01f9d` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.1.2-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.2/Xara-Studio-v7.1.2-x86_64.AppImage) | 246.3 MB | `3f996f1e18b312cc610417c3b1b07fa48873adb27461c79a18c671ce1bba0264` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.1.2-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.1.2/Xara-Studio-v7.1.2-x86_64.AppImage
chmod +x Xara-Studio-v7.1.2-x86_64.AppImage
./Xara-Studio-v7.1.2-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **21 AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modeli + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir! Uygulama içinden RSA-3072 imzalı otomatik güncelleme destekler. Ekran kaydı ve kodlama için sisteminizde `ffmpeg` kurulu olması yeterlidir (`sudo apt install ffmpeg`).

---

## Xara Studio Ne Yapar? / What Does Xara Studio Do?

- **Yüksek FPS Video Kodlama (`Xara Engine+ EG`):**
  - Donanım kodlama: **AMD AMF / VA-API**, **NVIDIA NVENC**, **Intel QSV** (AV1, HEVC 10-bit, H.264).
  - CPU & Mastering kodlama: **SVT-AV1 Essential** (Paralel GOP iş paylaşımı), **SVT-AV1**, **x265**, **x264**, **ProRes 422**, **DNxHR**, **FFV1**, **VP9** + HandBrake tarzı MP4 Web Optimizasyonu (`+faststart`).
- **31 Dahili AI Büyütme & RIFE Ara Kare Modeli (Win + Linux):**
  - Windows'ta **DirectML GPU** (Auto-FP16), Linux'ta dahili **`libonnxruntime.so` Çok Çekirdekli SIMD** ile **21 AI Upscale/Restore** ve **10 RIFE (`v4.0–v4.10`)** modeli kutudan çıkar çıkmaz hazır; Quality Guardian 2.0 renk & luma doğrulaması.
- **YouTuber Stüdyo Ekran Kaydedici Pro (Win + Linux):**
  - **DXGI / PipeWire / X11** yakalama, **Webcam / Facecam PiP** katmanı, **Broadcast Mikrofon DSP + dahili RNNoise** + **Auto-Ducking**, **Anlık Tekrar (Instant Replay)** tamponu, tek tıkla **Akıllı Donanım Ayarı**, canlı disk süresi & CLIP uyarılı VU metre, küresel kısayollar ve sıfır kare düşümlü CFR kayıt.
- **Adaptif Donanım/UI Zekâsı, 0-Outline 3D Sıvı Cam Arayüz & 38 Lüks Tema:**
  - Windows'ta **1–2 ms**, Linux Mesa OpenGL & düşük VRAM iGPU'larda **5–12 ms** kare süresi; canlı RAM ölçümü + tek tıkla **Belleği Temizle**, donanıma göre otomatik ilk açılış profili, **10 gerçek Laboratuvar/Kuyruk motoru**, **Discord Rich Presence** ve tam **Türkçe / English** desteği.

---

## v7.1.2 Yenilikleri & Düzeltmeleri / Changelog

- **Linux `.AppImage` Artık 31 AI + RIFE + RNNoise Modeliyle Kurulu Gelir:** 21 ONNX Süper Çözünürlük/Onarım modeli, 10 RIFE ara kare modeli (`v4.0–v4.10`), RNNoise nöral mikrofon gürültü engelleme modeli (`bd.rnnn`) ve resmi `libonnxruntime.so` v1.23.2 doğrudan Linux `.AppImage` paketine gömüldü; çift katmanlı salt-okunur dahili + yazılabilir kullanıcı dizini mimarisiyle sıfır kopyalama gecikmesiyle anında çalışır.
- **10 Eksik Laboratuvar & Kuyruk Motoru Gerçek Olarak Tamamlandı:** Kare Sürekliliği (`VFR/CFR`), Kodek Karşılaştırması, Preset Karşılaştırması, RIFE Backend Karşılaştırması, Akış Kalibrasyonu, Bekleyenlere Toplu Ayar Uygulama, Klasör İzleme, Zamanlanmış Kuyruk Otomatik Başlatıcı, Kayıpsız Klip Birleştirici (`-c copy`) ve Önceki Kuyruğu Geri Alma (`Undo`).
- **Kritik Kök Hata Düzeltmeleri (Win + Linux):** Sahne algılamada FFmpeg 4.4.2 (`-vsync cfr`) uyumluluğu, `libvmaf` olmayan sistemlerde otomatik `SSIM + PSNR` kalite karşılaştırma yedeği, Linux ekran kaydedicide `AV1/HEVC VA-API → H.264 VA-API` akıllı donanım yedeği, taze Linux kurulumunda ONNX içe aktarma dizin oluşturma düzeltmesi ve panik korumaları.
- **Adaptif Donanım, GPU & Kayıt Zekâsı:** İlk açılışta GPU/VRAM/RAM/CPU çekirdek sayısına göre otomatik profil (`Amiral Gemisi / Yüksek Performans / Dengeli / Hafif`), canlı P95 raster süresine duyarlı adaptif GPU çizim yolu (`Ultra / Dengeli / Lean`), Ekran Kaydedici Pro **Akıllı Ayar**, Performans Analizinde canlı **Uygulama Belleği (RAM)** + **Belleği Temizle** ve AI Model Yöneticisinde tek tıkla model indirme + **Dahili** rozetleri.
- **Güncelleme Arayüzü İyileştirmeleri:** Canlı indirme ilerleme çubuğu (`MB / Toplam`) ve sürüm notları önizlemesi, 0 analiz uyarısı, tam Türkçe/İngilizce çeviri.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
