<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.6.0 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.6.0` · Build `70600`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.6.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.6.0/XaraStudio-Setup-v7.6.0-Win64.exe) | 495.3 MB | `4fa3a55e32f59c983e48a11e023db324a665c90f4380935a82a0b85273e47f42` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.6.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.6.0/Xara-Studio-v7.6.0-x86_64.AppImage) | 246.8 MB | `12c0bfcec17de1f467ef63323c995ff9e69b19b80ec1601f9a939522c43db2b2` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.6.0-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.6.0/Xara-Studio-v7.6.0-x86_64.AppImage
chmod +x Xara-Studio-v7.6.0-x86_64.AppImage
./Xara-Studio-v7.6.0-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **21 AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modeli + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir! Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler.

---

## v7.6.0 Yenilikleri / What's New

- **Evrensel 1–4 ms Arayüz Motoru (AMD · Intel Arc B580 · NVIDIA · Linux iGPU):**
  - Intel Arc B580 (ANGLE D3D11) ve Linux 0.5 GB iGPU (Mesa GL) üzerinde blur-atlas tıkanmasına yol açan kapsül `MaskFilter.blur` ve iç kart Gaussian `BoxShadow` geçişleri kaldırıldı; sade, sıfır-outline, gerçek 3B görünüm korunurken Windows'ta **1–4 ms**, Linux dahili GPU'larda **≤ 11 ms** akıcılık hedeflendi.
  - Uyarlamalı GPU hız eşiği sıkılaştırıldı (Windows `5.5 ms`, Linux `9.0 ms`).
- **Tam Intel 12.–15. Nesil Hibrit CPU & Intel Arc QSV / NVIDIA NVENC Motor Optimizasyonları (Sıfır Arayüz Karmaşası):**
  - SVT-AV1 & SVT-AV1 Essential'da Paralel GOP `lp=6/8` aşırı iş parçacığı tıkanıklığı kökünden çözüldü (`lp=2..3` + daima `pin=0` + açık `asm=avx2`/`asm=avx512`).
  - Windows 11 Intel Thread Director'ın arka plan `ffmpeg.exe` işlemlerini E-Core'lara (EcoQoS) hapsetmesi engellendi (`ProcessPowerThrottling=0` + `ABOVE_NORMAL_PRIORITY` + P-Core hizalı Paralel GOP işçi bütçesi).
  - Windows'ta Intel Arc (`av1_qsv` / `hevc_qsv` / `h264_qsv`) ve NVIDIA (`*_nvenc`) donanım kodlayıcıları tek birleşik donanım yuvasında otomatik tanınır; AMD AMF & Zen 4/5 hızı %100 korunur.
- **%100 Eksiksiz İngilizce Dil Desteği (Win + Linux):**
  - Tüm 191 teknik rehber maddesi, tüm ayar açıklamaları ve uzman önerileri, Xara Cut Pro v4, Ekran Kaydedici Pro, Tema Stüdyosu, Laboratuvar ve Performans analiz ekranları sıfır Türkçe sızıntısıyla tam İngilizce'ye çevrildi.
- **Üst Çubukta "Kaydet" (`Ctrl+S`) Düğmesi Geri Getirildi:**
  - Seçimleri ve aktif ayarları tek tıkla varsayılan olarak kaydetmek için **Kaydet / Save** düğmesi yeniden üst çubuğa eklendi.

---

## Temel Özellikler / Core Features

- **Çerçevesiz Modern 3D Arayüz (0 Outline · Win & Linux):** Özel sürüklenebilir başlık çubuğu, Windows 11 yuvarlatılmış köşeler ve 3 ana çalışma alanı (**Video Dönüştür · Xara Cut Pro · Ekran Kaydet**).
- **Xara Cut Pro v4 (CapCut + Premiere + Alight Motion):** 8 hız eğrisi grafiği, 6-eksenli keyframe (+Döndürme), Kamera Sarsıntısı, 3D `.CUBE` LUT, 3-Yönlü renk dengesi, 15 FX, özel shader geçişleri, AI Sessizlik & Sahne Kesici, `.SRT` altyazı, 7 SFX, ProRes 422 HQ & GIF dışa aktarma.
- **OBS Studio Seviyesi Ekran Kaydedici & Canlı Yayın Pro:** 3-izli ses mikseri, RNNoise/FFT+NLM mikrofon DSP, PNG logo & canlı saat, YouTube/Twitch/Kick RTMP canlı yayın + eşzamanlı MKV kayıt ve Anlık Tekrar.
- **Saf Rust Motor (`Xara Engine+ EG`) & 31 Dahili AI/RIFE Modeli:** AVX-512/AVX2 SIMD çekirdekleri, Paralel GOP iş paylaşımı, DirectML FP16 & 21 AI Upscale + 10 RIFE modeli.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**