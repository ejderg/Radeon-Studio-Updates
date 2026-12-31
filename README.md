&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;xara-studio.png&quot; alt=&quot;Xara Studio&quot; width=&quot;96&quot; /&gt;
&lt;/p&gt;

# Xara Studio by EjderG

**8.7.0 · 80700** · [Sürüm dosyaları / Downloads](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fejderg%2FXara-Studio-Updates%2Freleases%2Ftag%2Fv8.7.0)

Xara Studio, ekran kaydı, çok katmanlı kurgu ve video dönüştürme için bir masaüstü uygulamasıdır. Kaydı doğrudan Xara Cut Pro’da açabilir, düzenlenmiş videoyu çözünürlük ve kare hızı işlemleri için kuyruğa aktarabilirsiniz.

## Kurulum

| Sistem | İndir | Doğrulama |
| :--- | :--- | :--- |
| Windows x64 | [Kurulum dosyası](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fejderg%2FXara-Studio-Updates%2Freleases%2Fdownload%2Fv8.7.0%2FXaraStudio-Setup-v8.7.0-Win64.exe) | [SHA-256](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fejderg%2FXara-Studio-Updates%2Freleases%2Fdownload%2Fv8.7.0%2FXaraStudio-Setup-v8.7.0-Win64.exe.sha256) |
| Linux x86_64 | [AppImage](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fejderg%2FXara-Studio-Updates%2Freleases%2Fdownload%2Fv8.7.0%2FXara-Studio-v8.7.0-x86_64.AppImage) | [SHA-256](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fejderg%2FXara-Studio-Updates%2Freleases%2Fdownload%2Fv8.7.0%2FXara-Studio-v8.7.0-x86_64.AppImage.sha256) |

Windows’ta kurulum dosyasını çalıştırın. Yerel yayıncı sertifikasını tanımayan sistemler güven uyarısı gösterebilir. Dosyanın özetini indirme tablosundaki değerle karşılaştırın.

```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.7.0-Win64.exe
```

Linux’ta AppImage ile SHA-256 dosyasını aynı dizine indirin. Terminalde o dizinden çalıştırın.

```bash
sha256sum -c Xara-Studio-v8.7.0-x86_64.AppImage.sha256 &&
chmod +x Xara-Studio-v8.7.0-x86_64.AppImage &&
./Xara-Studio-v8.7.0-x86_64.AppImage
```

Mevcut kurulumlar uygulama içinden güncellenebilir. Güncelleme için hesap gerekmez.

## Xara Cut Pro

- **Kurgu** · Farklı çözünürlük ve kare hızlarındaki kaynakları tek zaman çizelgesinde birleştirin. Klibi döngüde izleyin, giriş ve çıkış noktalarını kare adımlarıyla belirleyin.
- **Görüntü** · Önce ve sonra görünümünü karşılaştırın. RGB histogramı, parlaklık dalga biçimi ve kanal grafiklerini kullanarak gölge, orta ton ve parlak alanları ayarlayın.
- **Hareket** · Anahtar kareler, geçiş eğrileri, metin katmanları ve görüntü bindirmeleriyle kompozisyon oluşturun.
- **Ses** · Klip seviyesini, beş bantlı ekolayzırı ve müzik seviyesini ayrı ayarlayın. Konuşma sırasında arka plan sesini otomatik azaltın.
- **Çıktı** · Kayıpsız kesim için tek bir klip seçin. Filtreler, geçişler ve ses miksi için yeniden kodlama kullanın. Proje dosyası kaynak videoların yollarını saklar. Arşivlerken kaynakları da koruyun.

## Ekran kaydı ve dönüştürme

**Kayıt** bölümünde ekranı veya pencereyi, çıktı klasörünü ve kare hızını seçin. **Kayıt profilleri** hazır ayarları, **Gelişmiş ayarlar** renk derinliği, anahtar kare aralığı, anlık tekrar ve otomatik durdurma seçeneklerini içerir. Ses, yayın ve kaplama ayarlarına ayrı sekmelerden ulaşabilirsiniz.

Dönüştürme kuyruğunda AMD AMF, NVIDIA NVENC, Intel QSV, SVT-AV1 ve SVT-AV1-Essential ile H.264, HEVC ve AV1 kodlama, ONNX ile tam kare çözünürlük artırma ve RIFE kare oluşturma seçenekleri bulunur. Donanım seçenekleri sürücüye, işletim sistemine ve desteklenen piksel biçimlerine bağlıdır.

## 8.7.0 sürüm notları

- DirectML AI büyütme ve RIFE çıkarımında Rayon iş parçacığı havuzu ile oturum kilidi arasındaki kilitlenme giderildi; FP16 dönüşümü ve bellek iadesi kilit dışına alındı.
- Motor genelinde tiling tamamen kapatıldı; AI büyütme tam kare tek geçişte, SVT-AV1 / SVT-AV1-Essential (ekran kaydı dahil) sıfır tile ile ve libaom-av1 1×1 olarak çalışır.
- SVT-AV1-Essential hem Windows hem Linux’ta varsayılan olarak variance-boost, QM ve AQ-2 ile çalışır; dengeli moddaki `fast-decode` kalite kaybı kaldırıldı.
- Windows’ta NVIDIA NVENC için Zero-Copy CUDA ekran kaydı eklendi ve `av1_nvenc` `temporal-aq` hatası düzeltildi; çevrimdışı NVENC (`p7`, `fullres`, `lookahead 32`, `b_ref_mode`), Intel QSV (`async_depth 8`, `extbrc`, `bf 7`) ve AMD AMF (`caq`) profilleri optimize edildi.
- Linux’ta VA-API kullanılmadan yerel AMD AMF Zero-Copy VRAM (`vpp_amf`) ve yerel donanım çözme (`cuda`, `qsv`, `amf`) yolları eklendi.
- Zamanlayıcı 12 GB+ NVIDIA RTX ve Intel Arc kartlarda çoklu akış desteğini açar, açık `streams = 1` tercihini korur; Quality Guardian 2.0 luma aralığı kalibre edildi ve iptalde kodlayıcı anında sonlandırılır.

## English

Xara Studio combines screen capture, timeline editing and batch encoding. Open a recording in Xara Cut Pro, adjust clips and audio, then send the result to the processing queue. Version 8.7.0 eliminates the DirectML/Rayon deadlock, disables tiling engine-wide across AI and AV1 encoders, adds Windows Zero-Copy CUDA capture for NVENC and native Linux AMF/QSV/NVENC hardware paths without VA-API, and upgrades multi-GPU scheduling, SVT-AV1-Essential quality, Quality Guardian 2.0 calibration and cancel stability.

Download the x64 installer or x86_64 AppImage above. Verify the matching SHA-256 file before use. The installer uses a local publisher certificate that may trigger a trust warning. Existing installations support signed in-app updates without an account.

---

© 2025–2026 EjderG · [Lisans](https://www.google.com/search?q=LICENSE) · [Bileşen bildirimleri](https://www.google.com/search?q=THIRD_PARTY_NOTICES.txt)
