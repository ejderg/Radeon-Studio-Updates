<p align="center">
  <img src="xara-studio.png" alt="Xara Studio" width="96" />
</p>

# Xara Studio by EjderG

**8.7.4 · 80704** · [Sürüm dosyaları / Downloads](https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v8.7.4)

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

## 8.7.4 sürüm notları

- AMD AMF ekran kaydına `%100` sıfır-kopya VRAM yolu (`d3d11va → amf → vpp_amf`) eklendi; 8-bit (`nv12`) ve 10-bit (`p010`) renk dönüşümü ile bicubic ölçekleme PCIe'ye inmeden doğrudan GPU VRAM içinde yapılır.
- `libsvtav1`, `libx264` ve `libx265` CPU ekran kayıtlarında `scale_d3d11` ile BGRA → NV12/P010 dönüşümü GPU içinde yapılıp indirilir; PCIe bant genişliği %62.5'e kadar düşer ve işlemcinin tamamı sıkıştırmaya kalır.
- Windows (`SetThreadAffinityMask`) ve Linux (`sched_setaffinity`) için gerçek işletim sistemi çekirdek sabitleme (`pin_current_thread_to_core`) eklendi; boru yazıcı iş parçacığı izole çekirdeğe sabitlenerek L3 önbellek sıçramaları önlenir.
- Motor genelinde %0 tiling, VA-API dokunulmazlığı ve 48 kHz stüdyo mikrofon gürültü önleme zinciri korundu.

## English

Xara Studio combines screen capture, timeline editing and batch encoding. Open a recording in Xara Cut Pro, adjust clips and audio, then send the result to the processing queue. Version 8.7.4 adds 100% zero-copy AMD AMF VRAM screen capture (vpp_amf), GPU D3D11 color conversion (scale_d3d11) before DMA readback for CPU encoders (libsvtav1/libx264/libx265), and OS-level Windows/Linux thread affinity isolation for pipe writer threads while preserving zero tiling and studio 48 kHz mic noise suppression.

Download the x64 installer or x86_64 AppImage above. Verify the matching SHA-256 file before use. The installer uses a local publisher certificate that may trigger a trust warning. Existing installations support signed in-app updates without an account.

---

© 2025–2026 EjderG · [Lisans](LICENSE) · [Bileşen bildirimleri](THIRD_PARTY_NOTICES.txt)
