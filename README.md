<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.2.0 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.2.0` · Build `70200`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.2.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.2.0/XaraStudio-Setup-v7.2.0-Win64.exe) | 494.9 MB | `890d83f8b5594aaa32e3892d8d8129a9a9b3b43fed4496988dd597cb2f399ffc` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.2.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.2.0/Xara-Studio-v7.2.0-x86_64.AppImage) | 246.5 MB | `2bdb40a96e1c0ce72071990362c14a3572e7acd9e4514db04ffb66f31e6cd059` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.2.0-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.2.0/Xara-Studio-v7.2.0-x86_64.AppImage
chmod +x Xara-Studio-v7.2.0-x86_64.AppImage
./Xara-Studio-v7.2.0-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **21 AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modeli + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir! Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler. Ekran kaydı ve kodlama için sisteminizde `ffmpeg` kurulu olması yeterlidir (`sudo apt install ffmpeg`).

---

## Xara Studio Ne Yapar? / What Does Xara Studio Do?

- **Yüksek FPS, Sıfır-Darboğaz Video Kodlama (`Xara Engine+ EG` — Windows & Linux Tam Eşitlik):**
  - Donanım kodlama & Sıfır-Kopya GPU VRAM hattı: **AMD AMF / VA-API (`scale_vaapi`)**, **NVIDIA NVENC (`scale_cuda`)**, **Intel QSV** (AV1, HEVC 10-bit, H.264).
  - Optimize CPU & Mastering kodlama: **SVT-AV1 Essential + AV1 Essential Pro**, **SVT-AV1**, **x265**, **x264**, **ProRes 422**, **DNxHR**, **FFV1**, **VP9** + **6 iş parçacıklı Paralel GOP** + HandBrake tarzı MP4 Web Optimizasyonu (`+faststart`).
- **Akıllı Video Kuyruğu (Smart Queue Intelligence — Win + Linux):**
  - Canlı kuyruk öngörü şeridi (toplam süre, girdi MB → tahmini çıktı MB, boş disk güvenlik uyarısı), tek tıkla **En Hızlı Önce (SJF)** / **4K Önce** / **En Büyük** sıralama, yinelenen dosya koruması, tek tıkla **Hatalıları Yenile** ve her işte `4K` / `HDR` / `10-bit` / `VFR→CFR` kaynak etiketleri.
- **31 Dahili AI Büyütme & RIFE Ara Kare Modeli (Win + Linux):**
  - **21 AI Upscale/Restore** + **10 RIFE (`v4.0–v4.10`)** + **FP16** + **RIFE Ensemble** hem Windows (**DirectML GPU**) hem Linux'ta (dahili **`libonnxruntime.so` 16 çekirdekli SIMD + 4 MB Kernel Pipe**) kutudan çıkar çıkmaz hazır; Quality Guardian 2.0 renk & luma doğrulaması.
- **Ekstrem Stüdyo Ekran Kaydedici Pro (Win + Linux):**
  - **DXGI / PipeWire / X11** yakalama, **Canlı Düşen Kare & Yakalama Hızı Sağlık Ölçeri**, **Broadcast Ses Mastering (Dengeli Normalize / Yayın Punch)**, **1/2/4 sn Anahtar Kare (GOP)**, **Stüdyo BT.709 Renk Profili**, **Çökme Korumalı Otomatik VOD Bölme (15/30/60 dk)**, **Stüdyo Kanal Etiketi Filigranı**, **Broadcast Mikrofon DSP + RNNoise + Auto-Ducking**, **Anlık Tekrar**, **YouTube `chapters.txt`**, küresel kısayollar ve 512 MB sıfır-kayıp CFR kayıt.
- **Geometrik 3B Sıvı Cam (0 Outline) & 38 Lüks Tema:**
  - Windows'ta **~0.64 ms Build / ~1.70 ms Raster**, Linux harici GPU'larda tam 3D Sıvı Cam ve Linux iGPU/APU'larda **5–12 ms** kare süresi (`MESA_GLTHREAD`, `MESA_NO_ERROR=1`, `TimerSlack 1 µs`, `IOPRIO BE-0`, `FD 64K`); **Discord Rich Presence** ve tam **Türkçe / English** desteği.

---

## v7.2.0 Yenilikleri & Düzeltmeleri / Changelog

- **Akıllı Video Kuyruğu (Win + Linux):** Canlı kuyruk öngörü şeridi (toplam süre, girdi MB → tahmini çıktı MB, boş disk güvenlik uyarısı), tek tıkla akıllı sıralama (**En Hızlı Önce SJF**, **4K Önce**, **En Büyük**), yinelenen dosya koruması, tek tıkla **Hatalıları Yenile** ve her işte `4K` / `1440p` / `HDR` / `10-bit` / `VFR→CFR` akıllı kaynak etiketleri eklendi.
- **Tüm Kodekler + Linux Çekirdek & Sıfır-Kopya VRAM Motor Hızlandırması (+10 FPS+):** Linux VA-API & NVIDIA CUDA tam GPU VRAM çözme+ölçekleme+kodlama hattı, Linux AI hattında **4 MB çekirdek borusu (`F_SETPIPE_SZ`)** + **`TimerSlack 1 µs`** + **`FD 64K`** + 16 çekirdekli ONNX SIMD (`set_denormal_as_zero`, `allow_spinning`), 6 iş parçacığına genişletilmiş Paralel GOP ve `SVT-AV1 Essential` / `x265` / `x264` / `VP9` / `ProRes` / `AMF` / `NVENC` / `QSV` / `VA-API` derin optimizasyonları eklendi.
- **Ekstrem Stüdyo Ekran Kaydedici (Webcam Kaldırıldı · Win + Linux):** Webcam/Facecam tamamen kaldırılıp yerine canlı düşen kare & yakalama hızı sağlık ölçeri, **Broadcast Ses Mastering (Dengeli Normalize / Yayın Punch)**, özel **Anahtar Kare (1/2/4 sn GOP)**, **Stüdyo BT.709 Renk Profili (Doğal / Canlı Oyun / Sinema)**, çökme korumalı otomatik VOD bölme (`15/30/60 dk`), isteğe bağlı kanal etiketi filigranı, 512 MB sıfır-kayıp tampon ve YouTube hazır `chapters.txt` eklendi.
- **Cam Kapsül & 3B Sıvı Cam Geometrik Tasarım Hatası Düzeltildi + Düşük ms:** Cam kapsüllerdeki köşe yarıçapı taşması (`domeRect`) ve 2 satırlı yazıyla çakışan alt tutamaç çizgisi giderildi; tüm 3B cam kartlar ve kapsüller tek-geçişli tam uyumlu RRect degrade çizimine geçirilerek hem görsel kusursuzlaştı hem GPU çizim çağrısı yarıya indi. Linux Mesa için `MESA_NO_ERROR=1` + shader önbellek aktif edildi.
- **Kök Hata Düzeltmeleri:** Linux'ta çıktı klasörü açma (`explorer` → `xdg-open`), Linux çoklu GPU donanım kodlayıcı testi/önerisi ve 31 dahili AI/RIFE modeli AppImage bütünlüğü güncellendi.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
