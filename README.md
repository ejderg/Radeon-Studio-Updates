<p align="center"><img src="xara-studio.png" width="96" height="96" alt="Xara Studio"></p>

# Xara Studio 7.7.0

**EjderG · Build 70700 · Windows x64 / Linux x86_64**

Video dönüştürme, çok kanallı kurgu ve ekran kaydı.<br>
Video conversion, multitrack editing and screen recording.

## İndirme / Download

| Platform | Paket / Package | SHA-256 |
| --- | --- | --- |
| Windows x64 | [Kurulum / Setup](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.7.0/XaraStudio-Setup-v7.7.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.7.0/XaraStudio-Setup-v7.7.0-Win64.exe.sha256) |
| Linux x86_64 | [AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.7.0/Xara-Studio-v7.7.0-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v7.7.0/Xara-Studio-v7.7.0-x86_64.AppImage.sha256) |

[7.7.0 sürüm notları / Release notes](https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v7.7.0)

### Windows

Kurulumu çalıştırmadan önce SHA-256 değerini karşılaştırın. Yerel yayıncı sertifikası bazı sistemlerde güvenilir olarak tanınmayabilir.<br>
Check the SHA-256 digest before running the installer. Some systems may not recognise the local publisher certificate as trusted.

```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v7.7.0-Win64.exe
```

### Linux

AppImage ve SHA-256 dosyasını aynı dizine indirin. Medya işlemleri için `ffmpeg` ve `ffprobe` gereklidir. Donanım kodlama desteği sistem sürücülerine ve mevcut kodlayıcılara bağlıdır.<br>
Download the AppImage and its SHA-256 file to the same directory. Media processing requires `ffmpeg` and `ffprobe`. Hardware encoding depends on the drivers and encoders available on the system.

```bash
sha256sum -c Xara-Studio-v7.7.0-x86_64.AppImage.sha256 &&
chmod +x Xara-Studio-v7.7.0-x86_64.AppImage &&
./Xara-Studio-v7.7.0-x86_64.AppImage
```

## Güncellemeler / Updates

Uygulama imzalı güncelleme bildirimlerini doğrular. Güncelleme için hesap veya sürüm kontrol aracı gerekmez.<br>
The application verifies signed update manifests. Updates require no account or version control tools.

© 2025–2026 EjderG · Xaragoth's Studio. Tüm hakları saklıdır / All rights reserved.
