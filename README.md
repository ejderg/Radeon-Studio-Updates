<p align="center">
  <img src="xara-studio.png" alt="Xara Studio" width="96" />
</p>

# Xara Studio by EjderG

**8.9.5 · 80905** · [Sürüm notları / Release notes](https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v8.9.5)

Xara Studio, ekran kaydı, çok katmanlı kurgu ve video dönüştürme için bir masaüstü uygulamasıdır. Kaydı doğrudan Xara Cut Pro’da açabilir, düzenlenmiş videoyu çözünürlük ve kare hızı işlemleri için kuyruğa aktarabilirsiniz.

## Kurulum

| Sistem | İndir | Doğrulama |
| :--- | :--- | :--- |
| Windows x64 | [Kurulum dosyası](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe.sha256) |
| Linux x86_64 | [AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.9.5/Xara-Studio-v8.9.5-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.9.5/Xara-Studio-v8.9.5-x86_64.AppImage.sha256) |

Windows’ta kurulum dosyasını çalıştırın. Yerel yayıncı sertifikasını tanımayan sistemler güven uyarısı gösterebilir. Dosyanın özetini indirme tablosundaki değerle karşılaştırın.

```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.5.0-Win64.exe
```

Linux’ta AppImage ile SHA-256 dosyasını aynı dizine indirin. Terminalde o dizinden çalıştırın.

```bash
sha256sum -c Xara-Studio-v8.9.5-x86_64.AppImage.sha256 &&
chmod +x Xara-Studio-v8.9.5-x86_64.AppImage &&
./Xara-Studio-v8.9.5-x86_64.AppImage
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

## Xara Studio 8.9.5 · Windows ve Linux

- Hız ve Denge profilleri 2× Adore Renarchi ve 60 FPS kullanır. Profil kartları doğrudan ilgili ayarlara bağlandı.
- Video analizi seçili kaynakla eşleştirildi. Bekleyen işler çıktı boyutuna ve kare hızına göre sıralanabilir.
- Xara Cut Pro’da seçili klipleri birlikte sessize alın veya ses ayarlarını sıfırlayın. Page Up ve Page Down ile işaretler arasında geçiş yapın.
- Linux sürümünde geçişler, ses eşitleme ve anlık tekrar güncellendi.

**Kullanım** · Kayıt bölümünde “Açılışta anlık tekrarı başlat” seçeneğini açın. Uygulama açıkken seçili ekran ve ses geçici disk alanında tutulur. Kısayol son tamamlanan parçaları kaydeder. Klip sınırı, yaklaşık bir saniyelik kayıt parçasına göre değişebilir.

**Linux x86_64** · [AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.9.5/Xara-Studio-v8.9.5-x86_64.AppImage) · [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.9.5/Xara-Studio-v8.9.5-x86_64.AppImage.sha256)

Kurgu ve kayıt için sistemde ffmpeg ve ffprobe bulunmalı. Anlık tekrar X11Grab veya gerekli erişim izinleriyle KMSGrab kullanır. Wayland oturumlarında masaüstü ortamı genel kısayolları sınırlayabilir.

**Windows** · 8.9.5 uygulama içinden dağıtılır. [Yeni kurulum](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.5.0/XaraStudio-Setup-v8.5.0-Win64.exe) sonrasında güncellemeleri denetleyin.

## English

- Speed and Balanced use 2× Adore Renarchi at 60 FPS. Each profile card maps to its own settings.
- Video analysis follows the selected source. Sort pending jobs by estimated output workload.
- Mute or reset audio for selected clips in Xara Cut Pro. Use Page Up and Page Down to navigate markers.
- Updated transitions, audio timing and instant replay on Linux.

**Getting started** · Enable “Start replay on launch” under Recording. Selected screen and audio sources are buffered on disk while the app is open. Clips use complete segments, so the boundary can vary by about one second. Install the update from the Windows app.

**Linux x86_64** · [AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.9.5/Xara-Studio-v8.9.5-x86_64.AppImage) · [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.9.5/Xara-Studio-v8.9.5-x86_64.AppImage.sha256). Install ffmpeg and ffprobe for editing and recording. Replay requires X11Grab or KMSGrab with device access. Global shortcuts depend on the desktop session.
