<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.8.0 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.8.0` · Build `70800`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.8.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.8.0/XaraStudio-Setup-v7.8.0-Win64.exe) | 495.4 MB | `d78038efe2d77c07001dc5faca2ae0c4174cdb142ac55576b7051c0d988a569f` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.8.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.8.0/Xara-Studio-v7.8.0-x86_64.AppImage) | 239.4 MB | `89f25dcc0425235406f457c996326646ab8957690816de22d82b7e13f2382678` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.8.0-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.8.0/Xara-Studio-v7.8.0-x86_64.AppImage
chmod +x Xara-Studio-v7.8.0-x86_64.AppImage
./Xara-Studio-v7.8.0-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modelleri + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir (Windows'a özgü DirectML/DML dosyaları tamamen temizlenmiştir). Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler.

---

## v7.8.0 Yenilikleri / What's New

- **Tam Kare Yapay Zeka İşleme — Tiling Tamamen Kaldırıldı (Win + Linux):**
  - Yapay zeka büyütmede derinlik algısını ve kenar bütünlüğünü bozan `VRAM parça boyutu` (`tile_size`) ayarı ve gizli otomatik tiling motoru hem Windows hem Linux sürümlerinden tamamen kaldırıldı; tüm ONNX modelleri artık %100 tam kare tek geçişte işlenir.
- **Linux Sıfır-DirectML (0-DML) + Gerçek AMD AMF + Wayland Ekran Kaydedici Düzeltmesi:**
  - Linux'ta tüm `_DML.onnx` modelleri, `DirectML akışları` ve Windows'a özgü DirectML arayüz metinleri hem paket düzeyinde hem motor/arayüz düzeyinde tamamen temizlendi.
  - Linux'ta hem Video Kodlama hem Ekran Kaydedici doğrudan yerel **AMD AMF (`av1_amf` / `hevc_amf` / `h264_amf`)** motorunu kullanır (sistemde `libamfrt64` yoksa dahili kesintisiz DRM köprüsüyle).
  - Wayland oturumlarında yaşanan *"Kayıt dosyası oluşturulamadı"* hatası `gpu-screen-recorder`, `wl-screenrec`, düzeltilmiş `wf-recorder`, `kmsgrab`, `hyprctl`/`wlr-randr` monitör algılama, hızlı `SIGINT` durdurma ve gerçek hata tanılama desteğiyle kökünden çözüldü.
- **Kodlayıcıya Göre Dinamik Arayüz & Açık AMF / NVENC / QSV Donanım Kartı (Win + Linux):**
  - Kodlama ve Ekran Kaydedici bölümlerinde **AMD AMF**, **NVIDIA NVENC** ve **Intel QSV** donanım kodlayıcılarının tamamı açıkça seçilebilir hale getirildi.
  - Arayüz artık aktif kodlayıcıya göre akıllıca filtrelenir: CPU kodlayıcı seçildiğinde GPU/AMF ayarları, GPU seçildiğinde ise CPU preset/CRF/iş parçacığı ayarları gizlenir.
- **Intel Arc B580 QSV Sıfır-Kopya (Zero-Copy) Ekran Kaydı & Intel i5-14100F (4C/8T AVX2) Mega FPS Boost:**
  - Windows Intel QSV ekran kaydında tam VRAM hattı (`ddagrab` + `hwmap=derive_device=qsv:extra_hw_frames=16,vpp_qsv`) ve temiz OneVPL ICQ hız denetimi ile takılma ve düşük bit hızı darboğazı giderildi.
  - 8 iş parçacıklı Intel AVX2 işlemciler için 7 kodlayıcı thread bütçesi, 2-işçili Paralel GOP (`lp=2`), `lp=0:pin=0` tek-işçi ölçekleme, Windows `D3D11VA` donanım kod çözme boşaltması ve SVT-AV1 Essential optimizasyonlarıyla dev FPS artışı sağlandı.
- **YouTube Live & Kick Hesap Girişli Canlı Yayın (RTMP/RTMPS):**
  - Canlı yayın motorunda otomatik H.264 8-bit + 2 sn GOP + `-flvflags no_duration_filesize`, ses seçili değilse otomatik 48 kHz sessiz AAC enjeksiyonu ve canlı TCP/TLS RTMP bağlantı testi eklendi.
  - Ekran Kaydedici Canlı Yayın sekmesine tek tıkla **YouTube Live** ve **Kick** hesap bağlama, yönetme ve geçiş kartları eklendi.

---

## Temel Özellikler / Core Features

- **Çerçevesiz Modern 3D Arayüz (0 Outline · 1–3 ms · Win & Linux):** Özel sürüklenebilir başlık çubuğu, Windows 11 yuvarlatılmış köşeler ve 3 ana çalışma alanı (**Video Dönüştür · Xara Cut Pro · Ekran Kaydet**).
- **Xara Cut Pro (Tam Ekran NLE Stüdyosu):** 8 hız eğrisi grafiği, 6-eksenli elmas (`◆`) keyframe (+Döndürme), prosedürel kamera sarsıntısı, 3D `.CUBE` LUT, 3-Yönlü renk dengesi, 15 görsel efekt, özel shader geçişleri, AI Sessizlik & Sahne Kesici, `.SRT` altyazı, 7 prosedürel SFX, ProRes 422 HQ & GIF dışa aktarma.
- **Stüdyo Seviyesi Ekran Kaydedici & Canlı Yayın Pro:** 3-izli ses mikseri, RNNoise/FFT+NLM mikrofon DSP, PNG logo & canlı saat, YouTube/Kick/Twitch RTMP/RTMPS canlı yayın + eşzamanlı MKV kayıt ve Anlık Tekrar.
- **Saf Rust Motor (`Xara Engine+ EG`) & Yerleşik AI/RIFE Modelleri:** AVX-512/AVX2 SIMD çekirdekleri, Paralel GOP iş paylaşımı, donanım hızlandırmalı AMD AMF / NVIDIA NVENC / Intel QSV ve tam kare ONNX Süper Çözünürlük + RIFE.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
