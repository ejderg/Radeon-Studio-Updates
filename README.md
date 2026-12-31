<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v8.0.2 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · XaraCut Pro 4-Zone Pure Rust NLE + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v8.0.2` · Build `80002`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v8.0.2-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.2/XaraStudio-Setup-v8.0.2-Win64.exe) | 495.5 MB | `65dc85446e137f38ac972653dc13f923e166d582ae36d76f576a73799494bd08` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v8.0.2-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.2/Xara-Studio-v8.0.2-x86_64.AppImage) | 239.53 MB | `f44ba6a6bdac99ef92babc24bdd1052ab394765d08091be136ad4e5a14d476f9` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v8.0.2-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.2/Xara-Studio-v8.0.2-x86_64.AppImage
chmod +x Xara-Studio-v8.0.2-x86_64.AppImage
./Xara-Studio-v8.0.2-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modelleri + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir (Windows'a özgü DirectML/DML dosyaları tamamen temizlenmiştir). Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler.

---

## v8.0.2 Yenilikleri — XaraCut Pro 4-Bölgeli Amiral NLE İş İstasyonu / What's New

- **Metin Yazarken Kısayol Çakışması Kökünden Çözüldü (Win + Linux):**
  - Tüm tek tuşlu kurgu kısayolları (`S`, `C`, `V`, `K`, `I`, `O`, `M`, `N`, `J`, `L`, `Space`, `←`/`→`, `Delete`) odak herhangi bir metin giriş kutusundayken kesin olarak devre dışı kalır; başlık, altyazı, proje adı veya özel geçiş shader formülü yazarken asla oynatma, bölme veya işaret ekleme tetiklenmez.
- **4-Bölgeli Gerçek Lüks Pro NLE İş İstasyonu (Sol Görsel Kütüphane + Orta Monitör + Sağ 4-Sekmeli Denetçi + Alt Gerçek Sıralı 6-İzli Zaman Çizelgesi):**
  - Düz metin çipleri tamamen kaldırıldı; **48 px simge raylı Sol Kütüphane** panelinde **Medya Havuzu**, **22 Görsel Efekt önizleme kartı** (yeni: *Rüya Işığı, Işık Sızması, Lens RGB, Bulanıklık, Hız Bulanık, Minyatür Odak, Balıkgözü, Ultra Netlik*), kesme noktasına özel seçilebilen **17+ Shader Geçiş kartı**, **Kinetik Başlık görsel kartları + Otomatik Altyazıya Böl** ve **5-Bant Dikey Grafik EQ (`80/250/1k/4k/12k Hz`) + 12 Prosedürel Stüdyo SFX** (yeni: *Sinema Boom, Sub Drop, Tape Stop, Flaş Sesi, Parıltı*) yer alır.
- **Gerçek Sıralı (Sequential) 6-İzli NLE Zaman Çizelgesi & Kesme Noktası Bazlı Geçişler:**
  - Track V1 klipleri artık kaynak zamanına değil gerçek kurgu sırasına (`tlStart..tlEnd`) göre uç uca dizilir; klip çoğaltma, sıra değiştirme, hız rampası ve çoklu kaynak birleştirmede üst üste binme sorunu kalıcı olarak giderildi.
  - Sol/sağ şekilli kırpma tutamaçları, kesme noktalarına özel tıklanabilir geçiş elmaları (`⚡`), iz gizleme/susturma anahtarları ve `1×–16×` yakınlaştırma eklendi.
- **Sürüklenebilir Önce/Sonra Perdesi, 3-Modlu Saf Rust Yayın Kapsamları & Doğrudan Tuval Ölçeklendirme:**
  - Stüdyo Monitöründe sürüklenebilir **Önce/Sonra bölme perdesi**, V2 katmanları için tuval köşe ölçek tutamacı, akıllı merkez mıknatıs çizgileri, `75%–150%` monitör yakınlaştırma ve `0 / -6 / -12 / -24 dB` kalibreli stereo VU metre eklendi.
  - Renk Denetçisinde Saf Rust **RGB Histogram · Luma Waveform · RGB Parade** 3-modlu canlı yayın kapsamları, 12 görsel sinema görünümü kartı, Yeşil↔Eflatun Ton dengesi, 3-Yönlü RGB Renk Tekerlekleri ve 3D `.CUBE` LUT desteği bir araya getirildi.

---

## Temel Özellikler / Core Features

- **Çerçevesiz Modern 3D Arayüz (0 Outline · 1–2.5 ms · Win & Linux):** Özel sürüklenebilir başlık çubuğu, Windows 11 yuvarlatılmış köşeler, %100 Türkçe/İngilizce dil desteği ve 3 ana çalışma alanı (**Video Dönüştür · Xara Cut Pro · Ekran Kaydet**).
- **XaraCut Pro (Saf Rust Destekli Tam Ekran 4-Bölgeli NLE Stüdyosu):** 30 FPS sıfır-disk canlı oynatma + senkron ses, Medya Havuzu, gerçek sıralı 6-izli zaman çizelgesi, 22 görsel efekt, 17+ kesme bazlı geçiş + özel shader oluşturucu, 3-yönlü RGB renk tekerlekleri, canlı RGB Histogram/Waveform/Parade kapsamları, Kübik-Bezier 6-eksenli keyframe, 3D `.CUBE` LUT, 5-Bant Grafik EQ, 12 prosedürel SFX, Rust BPM ritim kesici, AI Sessizlik & Sahne Kesici, kinetik `.SRT` altyazı ve donanım destekli dışa aktarma.
- **Stüdyo Seviyesi Ekran Kaydedici & Canlı Yayın Pro:** 3-izli ses mikseri, RNNoise/FFT+NLM mikrofon DSP, PNG logo & canlı saat, YouTube Live / Kick / Twitch RTMP/RTMPS canlı yayın + eşzamanlı MKV kayıt ve Anlık Tekrar.
- **Saf Rust Motor (`Xara Engine+ EG`) & Yerleşik AI/RIFE Modelleri:** AVX-512/AVX2 SIMD çekirdekleri, Paralel GOP iş paylaşımı, donanım hızlandırmalı AMD AMF / NVIDIA NVENC / Intel QSV ve tam kare (0 Tiling) ONNX Süper Çözünürlük + RIFE.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
