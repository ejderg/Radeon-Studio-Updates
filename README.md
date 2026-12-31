<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.4.0 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.4.0` · Build `70400`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.4.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.4.0/XaraStudio-Setup-v7.4.0-Win64.exe) | 495.1 MB | `865765d04ffdce6dab7fdce8e32c832018d8c05538187a6c8959b00e6e545d7d` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.4.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.4.0/Xara-Studio-v7.4.0-x86_64.AppImage) | 246.8 MB | `f33cd4d500b5c1a742bb62f9944f8ca5b85e85be6b3b8083dd8a309077043020` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.4.0-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.4.0/Xara-Studio-v7.4.0-x86_64.AppImage
chmod +x Xara-Studio-v7.4.0-x86_64.AppImage
./Xara-Studio-v7.4.0-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **21 AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modeli + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir! Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler. Ekran kaydı, Xara Cut Pro ve kodlama için sisteminizde `ffmpeg` kurulu olması yeterlidir (`sudo apt install ffmpeg`).

---

## Xara Studio Ne Yapar? / What Does Xara Studio Do?

- **Xara Cut Pro v3 · CapCut + Adobe Premiere Seviyesi Tam Ekran Video Stüdyosu (Win & Linux):**
  - **12 Görsel Efekt (FX) Kütüphanesi:** Parıltı (Bloom), RGB Glitch (`rgbashift`), VHS/CRT, Hayalet Hareket İzi, 2.39:1 Sinema Bantları, Film Halation, HDR Canlılık, Ayna Bölünme, 8-Bit Piksel, Antika Sepya, Ritim Flaş ve Negatif X-Ray.
  - **24 Hazır Geçiş + Özel Geçiş Oluşturucu (`xfade=transition=custom:expr=...`):** 6 düzenlenebilir matematiksel shader şablonu (Işık Patlaması, Glitch Tarama, Çapraz Perde, İris Halka, Jaluzi, Dalga Savurma), ses geçiş eğrisi (`tri`/`exp`/`log`/`qsin`), otomatik geçiş SFX ve kalıcı özel geçiş kaydetme/silme (`CutTransitions.json`).
  - **Gerçek Elmas (`◆`) Keyframe Animasyon Sistemi:** Zoom/Ölçek (`1.0×–2.5×`), Yatay/Dikey Pan (`X/Y`), Opaklık ve Odak Geçişi (Rack-Focus Blur) + Smoothstep/Doğrusal eğri — önizlemede **120 FPS canlı** izlenebilir ve FFmpeg'e kare-duyarlı derlenir; zaman çizelgesinde tıklanabilir altın `◆` noktaları ve `K` kısayolu.
  - **Tam Çok Kanallı Zaman Çizelgesi:** 20 karelik film şeridi + 0 ms LRU kare önbelleği, 200 çubuklu gerçek ses dalga formu (`A1`), klip kenarından doğrudan kırpma, klip bazlı hız (`0.25×–8×`) + Kare Dondurma, Kanal `V2` B-Roll/PiP/Logo & Yeşil Perde (`Chroma Key`), Kanal `T1` fareyle taşınabilir 6 CapCut viral metin şablonu + `.SRT` içe/dışa aktarım, Kanal `A2` müzik Auto-Duck + 5 prosedürel SFX, AI Sessizlik & Sahne Algılama, 40 adımlı Undo/Redo ve `.xaracut` proje kayıtları.
- **OBS Studio Seviyesi Ekran Kaydedici & Canlı Yayın Pro (Win & Linux):**
  - 4 temiz sekme (**Kayıt & Sahne · Ses Mikseri 3-İz · Canlı Yayın RTMP · Kaplama & Kısayollar**) + 6 tek-tık sahne profili.
  - **OBS 3-İzli Ses Kaydı:** İz 1 Miks Master + İz 2 Oyun/Masaüstü + İz 3 Temiz Mikrofon (RNNoise/FFT+NLM DSP + Auto-Ducking + Canlı VU Metre).
  - **Canlı RTMP Yayın + Eşzamanlı Kayıt (`-f tee`):** YouTube Live, Twitch, Kick ve Özel RTMP için tek GPU kodlamasıyla aynı anda canlı yayın + çökme korumalı MKV kayıt, gizli anahtar maskeleme, **şeffaf PNG kanal logosu** ve **canlı saat bindirmesi (`HH:MM:SS`)** + tek tıkla **`Kaydet + Xara Cut`**.
- **Daha Kolay & Ulaşılabilir 3D Liquid Glass Arayüz + Gelişmiş Özel Tema Stüdyosu:**
  - Görsel 3B Sıvı Cam tasarım %100 korunurken kafa karışıklığı giderildi: `STÜDYO` / `ARAÇLAR` gruplu sol menü, Sade Mod / Pro Mod anahtarı, sağ panel en üstünde hızlı Başlat/Duraklat/Durdur çubuğu, Windows'ta **`0.40 ms` Build / `1.51 ms` Frame P95**, Linux'ta **`5–12 ms`** akıcılık.
  - **Seçerek Özel Tema Silme** (`Seçerek Sil` toplu silme + tek tık çöp simgesi) ve **Gelişmiş Tema Stüdyosu** (Renk Harmonisi oluşturucu, tek tık WCAG kontrast düzeltici, 5 adet 3D cam malzeme ön ayarı ve panodan JSON tema içe aktarma).
- **Sıfır-Darboğaz Saf Rust Engine (`Xara Engine+ EG`) & 31 Dahili AI/RIFE Modeli:**
  - **AVX2+FMA 8-piksel SIMD** YUV420P10LE / P010LE / YUV420P8 / NV12 çekirdekleri, **~10× hızlı ayrılabilir Catmull-Rom bicubic**, sıfır-kopya AVX2 zamansal tutarlılık, **4K ham kare bellek havuzu (`RAW_U8_POOL`)**, **8 MB Windows çekirdek borusu**, en-uzun-önce paralel GOP, **kalıcı 8-işçili IPC havuzu** ve **21 AI Upscale + 10 RIFE (`v4.0–v4.10`)** modeli.

---

## v7.4.0 Yenilikleri / Changelog

- **Daha Kolay & Ulaşılabilir Stüdyo Arayüzü (Win + Linux):** Tasarım %100 korunarak sol menü `STÜDYO / ARAÇLAR` şeklinde gruplandı, üst çubuk sadeleştirildi, Sade Mod / Pro Mod anahtarı eklendi, Başlat/Duraklat/Durdur çubuğu sağ panelin en üstüne taşındı ve motor günlüğü varsayılan kapalı hale getirildi.
- **OBS Studio Rakibi Ekran Kaydedici & Canlı Yayın Pro (Win + Linux):** 4 sekmeli düzenli arayüz, OBS 3-İzli ses kaydı, PNG kanal logosu & canlı saat bindirmesi, YouTube/Twitch/Kick RTMP canlı yayın + tek GPU kodlamasıyla eşzamanlı `-f tee` yayın+kayıt ve tek tıkla `Kaydet + Xara Cut` eklendi.
- **Xara Cut Pro v3 · CapCut + Premiere Pro Rakibi (Win + Linux):** 12 görsel efekt kütüphanesi, 24 hazır geçiş + matematiksel formüllü Özel Geçiş Oluşturucu (kaydet/sil + ses eğrisi + otomatik SFX), canlı 120 FPS önizlemeli gerçek Elmas (`◆`) Keyframe sistemi (Zoom/Pan/Opacity/Blur), 0 ms LRU kare önbelleği, 200 çubuklu ses dalga formu, V2 Chroma Key, T1 `.SRT` ve `.xaracut` proje sistemi eklendi.
- **Gelişmiş Özel Tema Stüdyosu & Seçerek Silme (Win + Linux):** Çoklu seçimle toplu özel tema silme, Renk Harmonisi oluşturucu, tek tık WCAG kontrast düzeltici, 5 adet 3D cam malzeme ön ayarı ve panodan JSON tema içe aktarma eklendi.
- **Sıfır-Darboğaz Rust Engine Optimizasyonu (Win + Linux):** AVX2+FMA SIMD renk çekirdekleri, ~10× hızlı ayrılabilir bicubic, 4K `RAW_U8_POOL` kare havuzu, 8 MB çözücü borusu ve kalıcı 8-işçili IPC havuzuyla maksimum FPS ve minimum gecikme (`1.51 ms` Frame P95) sağlandı.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
