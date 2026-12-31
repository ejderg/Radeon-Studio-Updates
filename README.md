<p align="center"><img src="xara-studio.png" width="96" height="96" alt="Xara Studio"></p>

<h1 align="center">Xara Studio</h1>
<p align="center"><strong>by EjderG</strong> · 8.0.0 · Build 80000</p>

Xara Studio, videoyu hazırlamadan teslim dosyasına kadar aynı projede çalışmak için tasarlanmış bir masaüstü uygulamasıdır. Bir kaydı kırpabilir, farklı kaynaklardan gelen klipleri birleştirebilir, görüntü ve sesi ayrı düzenleyebilir, çıktı için donanım veya yazılım kodlayıcısı seçebilirsiniz.

[İndir](#indirme) · [Kurgu](#xara-cut-pro) · [Kodlama](#kodlama) · [Yayın](#canlı-yayın) · [English](#english) · [8.0.0 sürüm notları](https://github.com/ejderg/Xara-Studio-Updates/releases/tag/v8.0.0)

## İndirme

| Platform | Uygulama | Dosya doğrulama |
| --- | --- | --- |
| Windows x64 | [Kurulum dosyası](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.0/XaraStudio-Setup-v8.0.0-Win64.exe) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.0/XaraStudio-Setup-v8.0.0-Win64.exe.sha256) |
| Linux x86_64 | [AppImage](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.0/Xara-Studio-v8.0.0-x86_64.AppImage) | [SHA-256](https://github.com/ejderg/Xara-Studio-Updates/releases/download/v8.0.0/Xara-Studio-v8.0.0-x86_64.AppImage.sha256) |

### Windows

Kurulum paketinin özetini indirme tablosundaki SHA-256 değeriyle karşılaştırın. Kurulum yerel yayıncı sertifikasıyla imzalanmıştır. Sistem sertifikayı tanımıyorsa yayıncı uyarısı gösterebilir.

```powershell
Get-FileHash -Algorithm SHA256 .\XaraStudio-Setup-v8.0.0-Win64.exe
```

### Linux

AppImage ile SHA-256 dosyasını aynı dizine indirin. Medya işlemleri için `ffmpeg` ve `ffprobe` gerekir. Donanım kodlama ve ekran yakalama desteği, sürücülere, oturum türüne ve medya aygıtı izinlerine bağlıdır.

```bash
sha256sum -c Xara-Studio-v8.0.0-x86_64.AppImage.sha256 &&
chmod +x Xara-Studio-v8.0.0-x86_64.AppImage &&
./Xara-Studio-v8.0.0-x86_64.AppImage
```

FUSE bulunmayan sistemlerde doğrulanmış AppImage dosyasını `--appimage-extract-and-run` seçeneğiyle çalıştırabilirsiniz.

## Xara Cut Pro

**Kurgu** sekmesinde ilk videoyu açın. İlk kaynağın kare hızı ve boyutları, farklı görüntüler bir araya geldiğinde ortak zaman tabanını ve tuvali belirler.

1. **Klip ekle** ile projeye ikinci bir kaynak ekleyin. Bir projede 32 farklı kaynak kullanılabilir.
2. **Klip sırası** listesinden çalışacağınız klibi seçin. Kaynak görüntüleyicide giriş ve çıkış noktalarını ayarlayın. Klipleri çoğaltabilir, sıralayabilir veya geçici olarak devre dışı bırakabilirsiniz.
3. Ses seviyesi, parlaklık, doygunluk ve yatay çevirme klip bazında çalışır. Sessiz klipler ses izinde kendi süreleri kadar yer tutar.
4. Geçiş, renk, hareket, altyazı, görsel ve efekt kanallarını düzenleyin. Kurgu projesini kaydedin, ardından çıktı profilini seçin.

Proje dosyası kaynaklara başvurur. Düzenleme tamamlanana kadar kaynak dosyaları aynı dizinde tutun. Kaynak önizlemesi ile son render arasında efekt ve renk farkları olabilir.

| Kısayol | İşlem |
| --- | --- |
| Boşluk | Oynat veya duraklat |
| ← / → | Bir kare geri veya ileri |
| I / O | Seçili klibin giriş veya çıkış noktası |
| S | İmleçte böl |
| K | Anahtar kare ekle veya seç |
| Ctrl + Z / Ctrl + Y | Geri al veya yinele |

## Kodlama

| İş akışı | Başlangıç ayarı |
| --- | --- |
| Genel paylaşım | H.264, 8 bit, MP4, AAC |
| Yüksek sıkıştırma | AV1 veya HEVC, kaynakla uyumlu renk aralığı |
| Yazılım kodlama | AV1 Essential, x264 veya x265. Kısa bir kesitte kalite ve süre karşılaştırması |
| Büyütme ve kare üretimi | ONNX modeli, ölçek ve RIFE hedef hızı. Sahne kesimlerinde önce önizleme |
| Çoklu ses ve altyazı | MKV, gerekli dil izleri ve uyumlu akışlarda doğrudan kopyalama |

**Xara Engine+ EG** donanım kodlamasında AMF, QSV, NVENC veya VA-API yollarını sürücü ve biçim desteğine göre kullanır. Uyumlu işlemlerde görüntü bellekteki donanım yüzeyinde kalır. Filtre, renk dönüşümü veya model işlemi ek aktarım gerektirebilir.

10 bit SDR ve HDR10 farklı renk aktarım eğrileri kullanır. HDR10 ekran kaydı için uyumlu bir PQ kaynağı ve desteklenen Windows yakalama yolu gerekir.

## Ekran kaydı

Monitörü veya pencereyi seçin, mikrofon ve sistem sesi seviyelerini denetleyin. Kurgu için 60 FPS ile başlayın. Yüksek yenileme hızında kaçırılan kare ve kodlama hızı sayaçlarını izleyin. Sabit kare hızı, kaynak yetişmediğinde kare tekrarı içerebilir.

## Canlı yayın

**Ekran Kaydet → Canlı Yayın** bölümünde kayıt, yayın veya yayınla eşzamanlı MKV çıkışını seçin.

- **Manuel bağlantı** için sunucu adresini ve anahtarı ayrı alanlara girin. Bağlantı testi ağ erişimini ölçer. Kanal yetkisini doğrulamaz.
- **Hesap bağla** tarayıcıda OAuth onayı ister. İlgili hizmette kayıtlı bir istemci kimliği ve `http://127.0.0.1:47821/` yönlendirme adresi gerekir. Yalnızca kendi istemci bilgilerinizi kullanın. Hesap parolanızı uygulamaya girmeyin.
- **Planlanmış etkinlik** için etkinlik kimliğini girin. Bağlı akışta otomatik başlatma ve durdurmayı açın. Yayın başlamadan önce görünürlüğü kontrol edin.
- **Kanal bağlantısı** için hizmetin sunduğu izinlere göre yayın anahtarı otomatik alınır veya kanal panelindeki RTMPS adresi ve anahtar kullanılır.
- **Yayını bitir** yerel aktarımı keser. Desteklenen planlanmış etkinliklerde ayrıca tamamlama isteği gönderilir. Diğer bağlı hesaplarda kanal durumu sorgulanır. Çevrimdışı onayı alınmazsa yayın panelini kontrol edin.

Bağlantı bilgileri oturumla sınırlıdır. Önceki sürümden geçmeden yayın ayarlarınızı güvenli bir yerde saklayın. Yayın anahtarı, kodlayıcı çalışırken yerel süreç bilgilerine erişebilen kullanıcılara görünebilir.

## Güncellemeler

Uygulama yayıncı imzasını ve dosya özetlerini kontrol eder. Güncelleme için hesap veya sürüm kontrol aracı gerekmez. Yeni kuruluma geçmeden önce etkin kaydı sonlandırın ve açık projelerinizi kaydedin.

## English

Xara Studio combines video conversion, multitrack editing, desktop capture and live streaming. Use the [download table](#indirme) for the Windows x64 installer or Linux x86_64 AppImage. Compare the SHA-256 digest before launching. The installer uses a local publisher certificate. Linux media processing requires `ffmpeg` and `ffprobe`.

**Xara Cut Pro** supports up to 32 source videos in a project. The first source defines the canvas and frame rate. Add clips, mark in and out points, change their order and adjust audio and colour per clip. Keep source files in place when reopening saved projects.

**Live streaming** supports manual RTMP/RTMPS and session-only OAuth. Register a client with the redirect URI `http://127.0.0.1:47821/`. Scheduled events require a bound stream with automatic start and stop enabled. Some services also require your channel key. Ending transmission requests event completion where supported. Check the dashboard if the application cannot confirm offline status.

---

© 2025–2026 EjderG · Xaragoth's Studio · [Lisans](LICENSE) · [Bileşen bildirimleri](THIRD_PARTY_NOTICES.txt)
