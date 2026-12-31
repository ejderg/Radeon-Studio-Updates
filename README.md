<p align="center">
  <img src="xara-studio.png" alt="Xara Studio" width="96" />
</p>

# Xara Studio by EjderG

**8.7.1 · 80701** · [Sürüm dosyaları / Downloads](https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v8.7.1)

Xara Studio, ekran kaydı, çok katmanlı kurgu ve video dönüştürme için bir masaüstü uygulamasıdır. Kaydı doğrudan Xara Cut Pro’da açabilir, düzenlenmiş videoyu çözünürlük ve kare hızı işlemleri için kuyruğa aktarabilirsiniz.

## Kurulum

| Sistem | İndir | Doğrulama |
| :--- | :--- | :--- |
| Windows x64 | [Kurulum dosyası](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe.sha256) |
| Linux x86_64 | [AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/Xara-Studio-v8.5.0-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/Xara-Studio-v8.5.0-x86_64.AppImage.sha256) |

Windows’ta kurulum dosyasını çalıştırın. Yerel yayıncı sertifikasını tanımayan sistemler güven uyarısı gösterebilir. Dosyanın özetini indirme tablosundaki değerle karşılaştırın.

```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.5.0-Win64.exe
```

Linux’ta AppImage ile SHA-256 dosyasını aynı dizine indirin. Terminalde o dizinden çalıştırın.

```bash
sha256sum -c Xara-Studio-v8.5.0-x86_64.AppImage.sha256 &&
chmod +x Xara-Studio-v8.5.0-x86_64.AppImage &&
./Xara-Studio-v8.5.0-x86_64.AppImage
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

## 8.7.1 sürüm notları

- VRAM ön-boşaltma ve 1-model önbellek koruması eklendi; çift aşamalı tam kare büyütme + RIFE işlerinde akış sayısı dengelenerek AMD, NVIDIA ve Intel kartlarda (Windows + Linux) VRAM taşması ve PCIe disk belleği darboğazı giderildi.
- DirectML/ONNX oturum kilidi ham tensör kopyalanır kopyalanmaz serbest bırakılır; YUV420, P010 ve NV12 dönüşümleri tüm CPU çekirdeklerinde paralel `rayon` + AVX2/FMA ile koşarken GPU sonraki kareye beklemeden geçer.
- SVT-AV1-Essential tarafında döşeme (tiling) %0 kapalı kalarak `draft`/`fast`/`balanced` kademelerinde `fast-decode=1` geri getirildi; ağır `variance-boost` + QM + AQ kombinasyonu `quality`/`archive` kademelerine ayrıldı.
- Flutter arayüzünde aktif kodlama hafif GPU (`eco`) eşiği %60 GPU / %75 CPU seviyesine indirildi ve tüm görünür telemetri alanlarını izleyen `telemetryHash` ile 0.5–1.5 ms düzeyinde akıcılık sağlandı.

## English

Xara Studio combines screen capture, timeline editing and batch encoding. Open a recording in Xara Cut Pro, adjust clips and audio, then send the result to the processing queue. Version 8.7.1 adds VRAM pre-eviction and single-model cache protection across AMD, NVIDIA, and Intel (Windows and Linux), releases ONNX/DirectML session locks before multi-core Rayon + AVX2/FMA YUV/P010 conversion, restores high-FPS SVT-AV1-Essential balance with zero tiling, and lowers Flutter's active-encoding lean GPU threshold with telemetry deduplication for 0.5-1.5 ms UI fluidity.

Download the x64 installer or x86_64 AppImage above. Verify the matching SHA-256 file before use. The installer uses a local publisher certificate that may trigger a trust warning. Existing installations support signed in-app updates without an account.

---

© 2025–2026 EjderG · [Lisans](LICENSE) · [Bileşen bildirimleri](THIRD_PARTY_NOTICES.txt)
