<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v8.0.1 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · XaraCut Pro v8 Pure Rust NLE + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v8.0.1` · Build `80001`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v8.0.1-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.1/XaraStudio-Setup-v8.0.1-Win64.exe) | 495.5 MB | `061ecec5cfd12b2233fb42da2e58fd35d800746950ecc785a3cc70f6e9d46daf` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v8.0.1-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.1/Xara-Studio-v8.0.1-x86_64.AppImage) | 239.49 MB | `8413deb60c8957367a66ef7db82d753e8ee1a1347b651a3a020f8a9a959a9409` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v8.0.1-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.1/Xara-Studio-v8.0.1-x86_64.AppImage
chmod +x Xara-Studio-v8.0.1-x86_64.AppImage
./Xara-Studio-v8.0.1-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modelleri + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir (Windows'a özgü DirectML/DML dosyaları tamamen temizlenmiştir). Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler.

---

## v8.0.1 Yenilikleri — XaraCut Pro v8 Amiral NLE Devrimi / What's New

- **Saf Rust 30 FPS Sıfır-Disk Canlı Oynatma + Senkron Yerel Ses & Stereo VU Metre (Win + Linux):**
  - XaraCut Pro oynatma sırasında tek tek disk dosyası üretmek yerine tek kalıcı Rust video akışını doğrudan RAM bellek tamponundan C FFI (`eg_cut_frame_meta` / `eg_cut_frame_copy`) ile Flutter arayüzüne 30 FPS aktarır.
  - Eşzamanlı olarak Windows Win32 `winmm` ve Linux PipeWire/PulseAudio/ALSA üzerinden düşük gecikmeli gerçek ses oynatır ve monitör yanında canlı Stereo L/R dB VU metreleri gösterir.
- **Çoklu Kaynak Medya Havuzu (Media Bin) & 6-İzli Etkileşimli Pro NLE Zaman Çizelgesi:**
  - Projeye birden fazla video, görsel ve ses dosyası ekleyip tek tıkla Track V1 veya Track V2’ye yerleştirebilirsiniz; Rust NLE motoru farklı çözünürlük/FPS’teki kaynak klipleri otomatik ortak zaman tabanına normalize eder.
  - Track V1 kliplerinde sürüklenebilir sol/sağ kırpma tutamaçları, kesme noktalarında tıklanabilir geçiş (`⚡`) düğümleri, sürüklenebilir V2/T1/`◆` Keyframe/SFX blokları, Mıknatıs hizalama (`N`), Bıçak aracı (`C`), İşaretler (`M`), `1×–12×` yakınlaştırma ve kare-kare ilerleme (`←`/`→`) eklendi.
- **Saf Rust Ses Ritim Algılama (BPM) & Tek Tık "Ritime Göre Kes":**
  - Rust çekirdeği PCM ses akışında enerji akısı (onset) analiziyle `< 80 ms` içinde BPM ve ritim noktalarını tespit eder, zaman çizelgesi cetveline altın ritim işaretleri bırakır ve tek tıkla videoyu ritme göre böler.
- **3-Yönlü RGB Renk Tekerlekleri, Canlı Rust Video Kapsamları & Etkileşimli Kübik-Bezier Grafiği:**
  - Gölgeler / Orta Tonlar / Parlaklar (`Lift / Gamma / Gain`) için etkileşimli 2D renk tekerlekleri ve canlı IRE/kırpma göstergeli Saf Rust **RGB Histogram + Luma Waveform** kapsamları eklendi.
  - `◆` Keyframe hareket motoruna `P1`/`P2` tutamaçlarıyla doğrudan şekillendirilen **Etkileşimli Kübik-Bezier Eğri Editörü** eklendi (canlı 120 FPS önizleme ve Rust/FFmpeg çıktısıyla birebir uyumlu).
- **Doğrudan Tuval Üzerinde Sürükleme, Kadraj Kılavuzları & Tam Donanım Destekli Pro Dışa Aktarma Stüdyosu:**
  - V2 katmanları ve metinler doğrudan video monitörü üzerinde merkez mıknatıs çizgileriyle sürüklenebilir; `3×3`, `9:16 Güvenli Alan` ve `2.39:1` kılavuzları açılabilir.
  - Hem Windows hem Linux’ta **AMD AMF / NVIDIA NVENC / Intel QSV / SVT-AV1 / x265 / x264**, 4K/1440p/1080p/720p, 60/30 FPS, MP4/MKV, ProRes 422 HQ, GIF, Kayıpsız Kesim ve tek tık **"AI Kuyruğuna Gönder"** entegrasyonu eklendi.

---

## Temel Özellikler / Core Features

- **Çerçevesiz Modern 3D Arayüz (0 Outline · 1–2.5 ms · Win & Linux):** Özel sürüklenebilir başlık çubuğu, Windows 11 yuvarlatılmış köşeler ve 3 ana çalışma alanı (**Video Dönüştür · Xara Cut Pro · Ekran Kaydet**).
- **XaraCut Pro v8 (Saf Rust Destekli Tam Ekran NLE Stüdyosu):** 30 FPS gerçek zamanlı oynatma + senkron ses, Medya Havuzu, 6-izli zaman çizelgesi, 3-yönlü RGB renk tekerlekleri, canlı RGB/Luma kapsamları, Kübik-Bezier 6-eksenli keyframe, 3D `.CUBE` LUT, 15 FX, özel shader geçişleri, Rust BPM ritim kesici, AI Sessizlik & Sahne Kesici, `.SRT` altyazı, 7 prosedürel SFX ve donanım destekli dışa aktarma.
- **Stüdyo Seviyesi Ekran Kaydedici & Canlı Yayın Pro:** 3-izli ses mikseri, RNNoise/FFT+NLM mikrofon DSP, PNG logo & canlı saat, YouTube Live / Kick / Twitch RTMP/RTMPS canlı yayın + eşzamanlı MKV kayıt ve Anlık Tekrar.
- **Saf Rust Motor (`Xara Engine+ EG`) & Yerleşik AI/RIFE Modelleri:** AVX-512/AVX2 SIMD çekirdekleri, Paralel GOP iş paylaşımı, donanım hızlandırmalı AMD AMF / NVIDIA NVENC / Intel QSV ve tam kare (0 Tiling) ONNX Süper Çözünürlük + RIFE.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
