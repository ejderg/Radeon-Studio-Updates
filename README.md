# Radeon Studio by EjderG

**v6.13.0 Stable · Windows x64 & Linux x86_64**  
**Copyright © 2025–2026 EjderG (EjderGörkem). Tüm Hakları Saklıdır / All Rights Reserved.**

Profesyonel video kodlama, yapay zeka büyütme (DirectML ONNX), RIFE kare hızı artırma, renk yönetimi ve sabit kare hızı (CFR) ekran kayıt uygulaması.

---

## İndirme ve Kurulum

### Windows x64 (Tek Tık Kurulum)
1. En güncel sürüm sayfasından **`RadeonStudio-Setup-v6.13.0-Win64.exe`** dosyasını indirin:
   - [Son Sürüm (v6.13.0 Stable)](https://github.com/ejderg/Radeon-Studio-Updates/releases/latest)
2. `RadeonStudio-Setup-v6.13.0-Win64.exe` dosyasını çalıştırın — tüm gerekli çalışma dosyaları, FFmpeg, SVT-AV1 Essential ve ONNX modelleri tek kurulumda hazır gelir.
3. Kurulumdan sonra yeni sürümler uygulama içindeki **Hakkında → Güncellemeler** bölümünden otomatik indirilebilir.

### Linux x86_64 (Tek Satır Kurulum)
FFmpeg, FFprobe ve OpenSSL kurulu olmalıdır (`sudo apt install ffmpeg openssl` veya dağıtımınızın paket yöneticisi):

```bash
curl -fsSL https://github.com/ejderg/Radeon-Studio-Updates/releases/download/v6.13.0/Radeon-Studio-Linux-x86_64-v6.13.0.tar.gz -o /tmp/rs.tar.gz && mkdir -p ~/RadeonStudio && tar -xzf /tmp/rs.tar.gz -C ~/RadeonStudio --strip-components=1 && ~/RadeonStudio/install-desktop.sh
```

Sistem geneli kurulum (`/opt/radeon-studio`, `/usr/share/licenses/radeon-studio`, `udev` DRM ve `systemd --user` servisi):
```bash
sudo ~/RadeonStudio/install-system.sh
```

---

## Öne Çıkan Özellikler (v6.13.0)

- **Video Kodlama & Yapay Zeka:** AMD Radeon AMF / VA-API (AV1, HEVC 10-bit, H.264), Ryzen CPU kodlayıcıları (SVT-AV1 Essential 4.3.1, libsvtav1, libx265, libx264, ProRes 422, DNxHR HQX, FFV1, VP9), DirectML FP16 ONNX süper çözünürlük ve RIFE ara kare üretimi.
- **Ekran Kaydedici (Windows & Linux · Çoklu GPU Donanım Desteği):**
  - **AMD Radeon AMF / VA-API** (AV1, HEVC 10-bit, H.264)
  - **NVIDIA NVENC** (AV1, HEVC 10-bit, H.264)
  - **Intel Quick Sync Video / QSV** (AV1, HEVC 10-bit, H.264)
  - Sabit kare hızı (CFR), Anlık Tekrar tamponu, küresel kısayollar, WASAPI Loopback / PipeWire çift kanal ve çoklu iz ses kaydı.
- **38 Yerleşik Tema & Tema Stüdyosu:** 5 farklı 3D yüzey dokusu, 5 arka plan atmosferi, HSL renk stüdyosu, canlı WCAG kontrast ölçümü ve anında **Türkçe / English** dil geçişi.
- **Discord Rich Presence:** Kodlama (`Encoding...`), ekran kaydı (`Recording...`) ve Anlık Tekrar durumlarını Discord profilinizde canlı gösterir.

---

## Sürüm Geçerliliği, Güvenlik ve Yasal Haklar

- **Minimum Geçerli Sürüm:** `v6.10.1` (`build 61001`) ve üzeri sürümler geçerlidir. `v6.10.1` altındaki sürümlerin kurulumu, geri dönüşü ve çalıştırılması desteklenmez.
- **İmza Doğrulama:** Tüm güncelleme kanalları RSA-2048 (`SHA-256`) ile imzalanır ve her paket parçası SHA-256 özet kontrolünden geçirilir.
- **Lisans & Telif Hakkı:** Bu depo yalnızca derlenmiş yayın paketlerini, imzalı güncelleme bildirimlerini ve yasal bildirim dosyalarını içerir; kaynak kodu içermez. Tüm hakları **EjderG (EjderGörkem)** adına saklıdır ([LICENSE](LICENSE), [COPYRIGHT.txt](COPYRIGHT.txt)).
