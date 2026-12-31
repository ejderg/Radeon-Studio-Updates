<p align="center"><img src="xara-studio.png" width="96" height="96" alt="Xara Studio"></p>

# Xara Studio by EjderG

**8.5.1 · 80501** · [Sürüm dosyaları / Downloads](https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v8.5.1)

Xara Studio, ekran kaydı, çok katmanlı kurgu ve video dönüştürme için bir masaüstü uygulamasıdır. Kaydı doğrudan Xara Cut Pro’da açabilir, düzenlenmiş videoyu çözünürlük ve kare hızı işlemleri için kuyruğa aktarabilirsiniz.

## Kurulum

| Sistem | İndir | Doğrulama |
| --- | --- | --- |
| Windows x64 | [Kurulum dosyası](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.1/XaraStudio-Setup-v8.5.1-Win64.exe) (495.5 MB) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.1/XaraStudio-Setup-v8.5.1-Win64.exe.sha256) |
| Linux x86_64 | [AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.1/Xara-Studio-v8.5.1-x86_64.AppImage) (239.56 MB) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.1/Xara-Studio-v8.5.1-x86_64.AppImage.sha256) |

Windows’ta kurulum dosyasını çalıştırın. Yerel yayıncı sertifikasını tanımayan sistemler güven uyarısı gösterebilir. Dosyanın özetini indirme tablosundaki değerle karşılaştırın.

```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.5.1-Win64.exe
```

Linux’ta AppImage ile SHA-256 dosyasını aynı dizine indirin. Terminalde o dizinden çalıştırın.

```bash
sha256sum -c Xara-Studio-v8.5.1-x86_64.AppImage.sha256 &&
chmod +x Xara-Studio-v8.5.1-x86_64.AppImage &&
./Xara-Studio-v8.5.1-x86_64.AppImage
```

Mevcut kurulumlar uygulama içinden güncellenebilir. Güncelleme için hesap gerekmez.

## 8.5.1 sürüm notları

- **Gerçek FFmpeg ilerleme takibi:** AI/RIFE kodlama hattında `%93–99` arasında donan ilerleme göstergesi artık doğrudan FFmpeg’in gerçek kare, FPS ve hız verilerini okur ve sonlandırma boyunca akıcı şekilde `%100`’e ilerler.
- **İptal edilebilir asenkron boru hattı (`AsyncPipe`):** Boru tamamen dolduğunda veya kodlayıcı yavaşladığında **Durdur** düğmesi kilitlenmeden anında yanıt verir.
- **Sonlandırma zaman aşımı koruması & çözücü tanılaması:** 120 sn yanıt vermeme koruması ve çözücü kare sayısı/hata günlüğü eklendi.
- **SVT-AV1 Essential Kalite optimizasyonu:** `lookahead=32` sınırıyla son kare beklemesi kısaltıldı ve halka tampon boyutu dengelendi.

## Xara Cut Pro

- **Kurgu** · Farklı çözünürlük ve kare hızlarındaki kaynakları tek zaman çizelgesinde birleştirin. Klibi döngüde izleyin, giriş ve çıkış noktalarını kare adımlarıyla belirleyin.
- **Görüntü** · Önce ve sonra görünümünü karşılaştırın. RGB histogramı, parlaklık dalga biçimi ve kanal grafiklerini kullanarak gölge, orta ton ve parlak alanları ayarlayın.
- **Hareket** · Anahtar kareler, geçiş eğrileri, metin katmanları ve görüntü bindirmeleriyle kompozisyon oluşturun.
- **Ses** · Klip seviyesini, beş bantlı ekolayzırı ve müzik seviyesini ayrı ayarlayın. Konuşma sırasında arka plan sesini otomatik azaltın.
- **Çıktı** · Kayıpsız kesim için tek bir klip seçin. Filtreler, geçişler ve ses miksi için yeniden kodlama kullanın.

## Ekran kaydı ve dönüştürme

**Kayıt** bölümünde ekranı veya pencereyi, çıktı klasörünü ve kare hızını seçin. **Kayıt profilleri** hazır ayarları, **Gelişmiş ayarlar** renk derinliği, anahtar kare aralığı, anlık tekrar ve otomatik durdurma seçeneklerini içerir.

Dönüştürme kuyruğunda H.264, HEVC ve AV1 kodlama, ONNX ile çözünürlük artırma ve kare oluşturma seçenekleri bulunur.

## English

Xara Studio combines screen capture, timeline editing and batch encoding. Version 8.5.1 fixes encoding stalls and progress freezes around 93–99% by tracking real FFmpeg frame/FPS/speed output, making `AsyncPipe` cancellation-aware, adding a 120s flush stall watchdog, logging decoder truncation diagnostics, capping SVT-AV1 Essential Quality lookahead at 32, and tightening ring buffer sizing.

Download the x64 installer or x86_64 AppImage above. Verify the matching SHA-256 file before use. Existing installations support signed in-app updates without an account.

---

© 2025–2026 EjderG · [Lisans](LICENSE) · [Bileşen bildirimleri](THIRD_PARTY_NOTICES.txt)
