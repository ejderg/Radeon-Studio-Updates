<p align="center">
  <img src="xara-studio.png" alt="Xara Studio" width="96" />
</p>

# Xara Studio by EjderG

**8.9.0 · 80900** · [Windows sürüm notları / Release notes](https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v8.9.0)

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

Dönüştürme kuyruğunda donanım veya yazılım kodlayıcılarıyla H.264, HEVC ve AV1 kodlama, ONNX ile tam kare çözünürlük artırma ve RIFE kare oluşturma seçenekleri bulunur. Donanım seçenekleri sürücüye, işletim sistemine ve desteklenen piksel biçimlerine bağlıdır.

## Xara Studio 8.9.0 · Windows

- Xara Cut Pro’da başlıkları doğrudan önizlemede seçip düzenleyin. Bitişik klipleri Ctrl+G ile birleştirin, Ctrl+Shift+G ile ayırın.
- Anahtar kareleri tek kare hassasiyetinde taşıyın. Ses efektlerini zaman çizelgesinde kendi sürelerine göre kırpın.
- Anlık tekrar uygulama açıldığında otomatik başlatılabilir. Alt+F8 ile son 60 saniyeyi kaydedin. Klip süresi 15–180 saniye arasında seçilebilir.
- Mikrofon kazancı, başlık konturları ve dışa aktarma iptali düzeltildi. Çekirdek ve bellek kullanımı donanım kapasitesine göre sınırlandırıldı.

**Kullanım** · Kayıt bölümünde “Açılışta anlık tekrarı başlat” seçeneğini açın. Uygulama açıkken seçili ekran ve ses geçici disk alanında tutulur. Kısayol son tamamlanan parçaları kaydeder. Klip sınırı, yaklaşık bir saniyelik kayıt parçasına göre değişebilir.

**Kurulum** · 8.9.0 mevcut Windows kurulumlarına uygulama içinden dağıtılır. [Yeni kurulum](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) sonrasında güncellemeleri denetleyin.

## English

- Select and edit titles directly in the Xara Cut Pro preview. Group adjacent clips with Ctrl+G and ungroup with Ctrl+Shift+G.
- Nudge keyframes one frame at a time. Trim sound effects on the timeline using their actual durations.
- Instant replay can start automatically when the app opens. Press Alt+F8 to save the last 60 seconds. Choose clip lengths from 15 to 180 seconds.
- Corrected microphone gain, title outlines and export cancellation. Core and memory limits account for available hardware resources.

**Getting started** · Enable “Start replay on launch” under Recording. Selected screen and audio sources are buffered on disk while the app is open. Clips use complete segments, so the boundary can vary by about one second. Install the update from the Windows app.
