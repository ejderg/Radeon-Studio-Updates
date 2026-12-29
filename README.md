# Radeon Studio by EjderG

**6.3.0 · Windows x64 ve Linux x86_64 · Kararlı sürüm**

Güncellemeyi uygulamada **Hakkında → Güncellemeler** bölümünden yükleyebilirsiniz. GitHub hesabı veya Git kurulumu gerekmez.

## 6.3.0

- **Windows** — RIFE ve büyütme aşamalarında kare kopyalama azaltıldı. Uyumlu işlemcilerde FP16 dönüşümleri F16C kullanıyor. 12 iş parçacıklı Ryzen sistemlerde eşzamanlı SVT-AV1, büyütme ve RIFE işlemleri için otomatik iş parçacığı dağılımı güncellendi.
- **Linux** — RIFE giriş tamponları yeniden kullanılıyor. FFmpeg ile X11 ve KMS kaydında son 30, 60 veya 120 saniye kaydedilebiliyor. Bu özellik wf-recorder ile kullanılamaz.
- **Kayıt** — Anlık Tekrar son bölümün kapanmasını bekler. Tamamlanan kaydın süresi dosyadan okunur.
- **Sürüm bilgisi** — Uygulama ve güncelleme kanallarında 6.3.0 sürümü 60300 derleme numarasıyla yayımlandı.

## Dağıtım

Bu depo yalnızca imzalı güncelleme bildirimlerini ve ikili paket parçalarını barındırır. Kurulum dosyaları ve kaynak kod içermez. Güncelleyici RSA imzasını ve SHA-256 dosya özetlerini doğrular. Önceki kararlı sürüm 6.2.0’dır.

Linux için FFmpeg, FFprobe ve OpenSSL gerekir.
