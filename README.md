<p align="center">
  <img src="https://raw.githubusercontent.com/ejderg/Xara-Studio-Updates/main/xara-studio.png" alt="Xara Studio" width="112" height="112" />
</p>

<h1 align="center">Xara Studio by EjderG — v7.5.0 Stable</h1>

<p align="center">
  <strong>Xara Engine+ EG · Pure Rust + Native Flutter AOT Desktop Suite (Windows x64 &amp; Linux x86_64 AppImage)</strong><br/>
  <em>"Xara" is the abbreviation of <strong>Xaragoth's Studio</strong> — Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. All Rights Reserved.</em>
</p>

---

## İndirme / Download (`v7.5.0` · Build `70500`)

| Platform | Paket / Package | Boyut / Size | SHA-256 |
| :--- | :--- | :---: | :--- |
| **Windows 10/11 (x64)** | [XaraStudio-Setup-v7.5.0-Win64.exe](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.5.0/XaraStudio-Setup-v7.5.0-Win64.exe) | 495.1 MB | `ee95e65c81e1d289db395e385edb4e3252e99472a9a8482d83fca66586f1c14f` |
| **Linux (x86_64 AppImage)** | [Xara-Studio-v7.5.0-x86_64.AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.5.0/Xara-Studio-v7.5.0-x86_64.AppImage) | 246.8 MB | `72bb7ef9c2b375f4a5722f2f763074539339589baf3e640650b6946b7d50f83b` |

### Linux Tek-Dosya `.AppImage` Kurulumu / Quick Start

```bash
curl -fL -o Xara-Studio-v7.5.0-x86_64.AppImage \
  https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.5.0/Xara-Studio-v7.5.0-x86_64.AppImage
chmod +x Xara-Studio-v7.5.0-x86_64.AppImage
./Xara-Studio-v7.5.0-x86_64.AppImage
```

> **Not / Note:** Linux `.AppImage` tek dosyadır ve **21 AI Süper Çözünürlük + 10 RIFE (`v4.0–v4.10`) ONNX modeli + RNNoise (`bd.rnnn`) + resmi `libonnxruntime.so` (v1.23.2)** kurulu olarak gelir! Uygulama içinden tek indirmeli, canlı MB/sn ilerlemeli RSA-3072 imzalı otomatik güncelleme destekler. Ekran kaydı, Xara Cut Pro ve kodlama için sisteminizde `ffmpeg` kurulu olması yeterlidir (`sudo apt install ffmpeg`).

---

## Xara Studio Ne Yapar? / What Does Xara Studio Do?

- **Çerçevesiz Modern Pencere & Gerçek Sade 3D Arayüz (0 Outline · Win & Linux):**
  - Eski Windows/Linux sistem başlık çubuğu tamamen kaldırıldı; yerine sürüklenebilir, çift tıkla tam ekran olabilen, Windows 11 yuvarlatılmış köşeli ve 8 kenardan boyutlandırılabilir özel başlık çubuğu getirildi.
  - Tüm sahte sert plastik gölgeler (`blurRadius: 0`) ve koyu kenar çizgileri tamamen temizlendi; yerine yumuşak fiziksel ortam+temas derinlik gölgeleri ve üstten süzülen saf stüdyo aydınlatması eklendi (Windows **`0.26 ms` Build / `0.92 ms` Raster P50 / `2.15 ms` Frame P95**, Linux **`5–12 ms`**).
  - Sol menü **3 ana çalışma alanına** (**Video Dönüştür · Xara Cut Pro · Ekran Kaydet**) ve 3 sade yardımcı araca (**AI Modelleri · Araçlar · Tema Stüdyosu**) indirildi; boştayken sağ paneldeki gereksiz boş kadran ve sayaç kalabalığı gizlenip işlem başlayınca otomatik açılır hale getirildi.
- **Xara Cut Pro v4 · CapCut Pro + Adobe Premiere Pro + Alight Motion Rakibi Tam Ekran Gömülü Stüdyo (Win & Linux):**
  - Doğrudan ana pencere içinde tam genişlikte çalışan, 0 videoyla bile anında açılan modern çok kanallı NLE stüdyosu!
  - **Alight Motion Hareket Motoru:** 8 hız eğrisi grafiği (`Linear`, `Ease In`, `Ease Out`, `Smoothstep`, `Expo Out`, `Back Out Overshoot`, `Elastic Spring`, `Bounce`), **6 eksenli Elmas (`◆`) Keyframe** (`Ölçek/Zoom`, `Pan X/Y`, `Döndürme -180°..+180°`, `Opaklık`, `Odak Blur`), **Kamera Sarsıntısı** (`El Kamerası`, `Darbe/Beat`, `Deprem`), **V2 Karışım Modları** (`Normal`, `Screen`, `Multiply`, `Overlay`, `Lighten`, `Addition`) ve **Şekil Maskeleri**.
  - **Adobe Premiere Pro Renk & Mastering:** 3D `.CUBE` / `.3DL` LUT yükleyici (`lut3d`), **3-Yönlü Renk Dengesi** (Gölgeler / Orta Tonlar / Parlaklar), 12 Sinema Görünümü, Lumetri ayarları, `J/K/L` oynatma, `I/O` hızlı kırpma ve **ProRes 422 HQ** 10-bit master çıktı.
  - **CapCut Pro Hızı & Araçları:** 15 Görsel Efekt (Bloom, RGB Glitch, Balıkgözü Warp, Chroma Pulse, Duotone, VHS/CRT, Hareket İzi, Halation, HDR Pop, Ritim Flaş vb.), 24 hazır + özel shader geçiş oluşturucu, klip bazlı hız & kare dondurma, AI Sessizlik & Sahne Kesici, viral altyazı + `.SRT` içe/dışa aktarım, 7 prosedürel stüdyo SFX, **GIF Döngüsü**, Discord <10 MB ve `.xaracut` projeler.
- **OBS Studio Seviyesi Ekran Kaydedici & Canlı Yayın Pro (Win & Linux):**
  - Tam genişlik stüdyo görünümü, **OBS 3-İzli Ses Kaydı** (İz 1 Miks + İz 2 Oyun/Sistem + İz 3 Temiz Mikrofon), RNNoise/FFT+NLM gürültü engelleme, PNG kanal logosu & canlı saat bindirmesi, YouTube/Twitch/Kick RTMP canlı yayın + eşzamanlı MKV kayıt (`-f tee`) ve anlık tekrar.
- **Sıfır-Darboğaz Saf Rust Engine (`Xara Engine+ EG`) & 31 Dahili AI/RIFE Modeli:**
  - AVX2+FMA 8-piksel SIMD çekirdekleri, ayrılabilir Catmull-Rom bicubic, 4K ham kare havuzu (`RAW_U8_POOL`), 8 MB Windows çözücü borusu, 8-işçili IPC havuzu ve 21 AI Upscale + 10 RIFE (`v4.0–v4.10`) modeli.

---

## v7.5.0 Yenilikleri / Changelog

- **Çerçevesiz Özel Pencere Başlık Çubuğu (Win + Linux):** Eski mor/sistem Windows & Linux başlık çubuğu tamamen kaldırıldı; Xara Studio üst çubuğu doğrudan sürüklenebilir başlık çubuğu oldu (özel Küçült / Tam Ekran / Kapat tuşları, çift tıkla büyütme, Win11 yuvarlatılmış köşeler ve 8 kenardan boyutlandırma).
- **Gerçek Sade 3D Tasarım (0 Outline · Win + Linux):** Tüm `blurRadius: 0` sert plastik gölgeler ve koyu kenar çizgileri silinip yerine yumuşak fiziksel ortam+temas derinlik gölgeleri getirildi (`0.92 ms` Raster P50 / `2.15 ms` Frame P95).
- **Kokpitsiz Sadeleştirilmiş Arayüz (Win + Linux):** `Sade Mod` tuşu tamamen kaldırıldı; sol menü 3 ana çalışma alanına (`Video Dönüştür · Xara Cut Pro · Ekran Kaydet`) sadeleştirildi; sağ panel boştayken temiz Kuyruk + Başlat görünümüne geçirildi; Xara Cut Pro ve Ekran Kaydedici artık tam genişlik stüdyo alanı kullanır.
- **Xara Cut Pro v4 · Tam Ekran Gömülü Stüdyo (CapCut + Premiere + Alight Motion):** Açılmama (Navigator) hatası kökünden çözüldü; Alight Motion 8 eğri grafiği, 6-eksenli keyframe (+Döndürme), Kamera Sarsıntısı, V2 Blend Modları, Şekil Maskeleri, 15 FX, Adobe Premiere 3D `.CUBE` LUT + 3-Yönlü renk dengesi, 7 SFX ve GIF dışa aktarma eklendi.

---

## Yasal Bildirim / Legal Notice

Bu depo yalnızca **Xara Studio by EjderG** (`Xaragoth's Studio`) için RSA-3072 imzalı güncelleme bildirimleri ve derlenmiş yayın dosyalarını barındırır; kaynak kodu içermez.
**Copyright © 2025–2026 EjderG (EjderGörkem) / Xaragoth's Studio. Tüm Hakları Saklıdır / All Rights Reserved.**
