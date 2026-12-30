<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.3.0 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.3.0` · Build `70300`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.3.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.3.0/XaraStudio-Setup-v7.3.0-Win64.exe) | 495.0 MB | `f2f6786775d4077e6e7d70a73a0a46a371fd17b63c8189b2718489ba57b624da` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.3.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.3.0/Xara-Studio-v7.3.0-x86_64.AppImage) | 246.6 MB | `1fa4da1cdb191b10a8e3aceb5868503ee9c34db959274cf5eca1deeed69c7ffc` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.3.0-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.3.0/Xara-Studio-v7.3.0-x86_64.AppImage
chmod +x Xara-Studio-v7.3.0-x86_64.AppImage
./Xara-Studio-v7.3.0-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **21 AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modeli + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir! Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler. Ekran kaydı, Xara Cut Pro ve kodlama için sisteminizde `ffmpeg` kurulu olması yeterlidir (`sudo apt install ffmpeg`).

---

## Xara Studio Ne Yapar? / What Does Xara Studio Do?

- **Xara Cut Pro · Stüdyo Video Düzenleyici (NLE — Windows & Linux):**
  - Ekran kayıtları ve tüm videolar için **12 karelik görsel film şeridi zaman çizelgesi**, **Razor Bölme & Silme**, tek tıkla **AI Sessizlik Kesici (`silencedetect`)**, sahne geçiş efektleri (`xfade` + `acrossfade`), ses perdesi korumalı **Hız Rampası (`0.25×–4×`) + Ters Oynat**, **8 Sinema Renk Görünümü** + canlı Pozlama/Kontrast/Doygunluk/Gama/Keskinlik/Vinyet, CapCut tarzı **Bulanık Arka Planlı `9:16` Shorts/Reels Çerçeveleme**, çok katmanlı zamanlı metin/başlık ve otomatik kısılmalı (**Auto-Ducking**) arka plan müziği.
- **Akıllı Video Kuyruğu & Gerçek Anlık Duraklat / Sürdür (Win + Linux):**
  - Çalışan FFmpeg, Paralel GOP ve AI/RIFE süreçlerini işletim sistemi düzeyinde (**Windows `NtSuspendProcess` / Linux `SIGSTOP`**) %0 CPU/GPU ile anında askıya alıp kaldığı kareden sıfır kayıpla sürdürür; canlı toplam tahmini süre (ETA), girdi → tahmini çıktı MB, boş disk güvenlik uyarısı, satır içi **Öncelik Yıldızı (`★`)**, **En Hızlı Önce (SJF)** / **4K Önce** / **En Büyük** sıralama, ters çevirme, çift temizleme ve tek tıkla **Hatalıları Yenile**.
- **Sıfır-Darboğaz Ekran Kaydedici Pro (Win + Linux):**
  - Çok çekirdekli renk dönüşümü & ölçekleme (`-filter_threads`), 120–240 FPS ultra düşük gecikmeli donanım kodlama (**AMD AMF / VA-API, NVIDIA NVENC, Intel QSV**, `async_depth 8`), 20 ms ses tamponu, Linux `nice -10` + `IOPRIO BE-0`, canlı düşen kare sağlık ölçeri, **Broadcast Ses Mastering**, **1/2/4 sn GOP**, **Stüdyo BT.709 Renk Profili**, çökme korumalı otomatik VOD bölme, **Anlık Tekrar** ve **RNNoise + Auto-Ducking**.
- **Yüksek FPS Video Kodlama & 31 Dahili AI/RIFE Modeli (`Xara Engine+ EG`):**
  - **SVT-AV1 Essential + AV1 Essential Pro**, **SVT-AV1**, **x265**, **x264**, **ProRes 422**, **DNxHR**, **FFV1**, **VP9**, **AMD AMF/VA-API**, **NVIDIA NVENC**, **Intel QSV**; **21 AI Upscale + 10 RIFE (`v4.0–v4.10`)** + Quality Guardian 2.0.
- **40 Sade, Şık & Lüks Tema + Öneri & Uzman Önerisi Katmanı:**
  - Windows'ta **`0.26 ms` Build / `0.81 ms` Raster / `1.49 ms` Frame P95**, Linux'ta **`5–12 ms`** akıcılık; her ayarın altında teknik açıklama + pratik **`Öneri:`** + donanıma duyarlı **`Uzman Önerisi:`**; **Discord Rich Presence** ve tam **Türkçe / English** desteği.

---

## v7.3.0 Yenilikleri & Düzeltmeleri / Changelog

- **Xara Cut Pro · Stüdyo Video Düzenleyici (Win + Linux):** Film şeridi zaman çizelgesi, Razor Bölme/Silme, otomatik **AI Sessizlik Kesici**, `xfade`/`acrossfade` geçişler, `0.25×–4×` hız rampası + Reverse, 8 sinema renk görünümü + canlı derecelendirme, CapCut tarzı **Bulanık Arka Planlı `9:16`**, çok katmanlı zamanlı metin/başlık ve otomatik kısılmalı arka plan müziği eklendi.
- **Gerçek Anlık Duraklat / Sürdür & Akıllı Video Kuyruğu:** `Duraklat` düğmesi artık çalışan tüm FFmpeg, Paralel GOP ve AI/RIFE süreçlerini anında askıya alıp (`NtSuspendProcess` / `SIGSTOP`) sıfır kayıpla sürdürür; kuyruğa canlı toplam ETA, satır içi Öncelik Yıldızı (`★`), ters çevirme, çift temizleme ve her işten tek tıkla Xara Cut Pro açma eklendi.
- **Sıfır-Darboğaz Ekran Kaydedici Motoru:** `-filter_threads` / `-filter_complex_threads`, 120+ FPS hızlı ölçekleme + AMF `ultralowlatency` + `-preencode false` + `async_depth 8`, 20 ms Windows ses tamponu, `-fflags +nobuffer`, `-max_interleave_delta 500000` ve Linux kaydedici `nice -10` + `IOPRIO BE-0` eklendi (ana kodlama ve AI motorları birebir korundu).
- **Yenilenmiş Açıklama + Öneri + Uzman Önerisi:** Tüm uygulama genelindeki her kontrolün altında ve F1 Teknik Rehberde artık hem net açıklama, hem pratik **`Öneri:`** hem de donanıma duyarlı **`Uzman Önerisi:`** yer alır.
- **40 Sade, Şık, Lüks & Modern Tema:** Tüm yerleşik temalar sessiz-lüks mimari paletlerle yenilendi; **Monolith Brushed Silver** ve **Champagne Ivory Silk** amiral gemisi temaları eklendi.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
