# Radeon Studio by EjderG

**Windows x64 · Stable 5.3.0 | Linux x86_64 · Stable 5.3.0**

Bu depo, Radeon Studio için dijital imzalı Windows ve Linux ikili güncelleme bileşenlerini barındırır (kaynak kod içermez).

- **Windows x64 5.3.0 Stable:** Flutter Dart AOT + Rust `RadeonEngine+ EG` (AVX-512 / AsyncPipe / Akıllı Zamanlayıcı), 165 Hz+ çerçevesiz 2.5D Soft Liquid Glass arayüz, SVT-AV1 Essential 4.3.1 Pro ve çoklu kodek optimizasyonları.
- **Linux x86_64 5.3.0 Stable:** Rust SIMD + 1 MB `AsyncPipe` yerel motoru (`radeon_studio_native.so`), otomatik VA-API (AV1 / HEVC 10-bit / H.264) sürücü doğrulaması, ONNX Runtime oturum önbelleği (`ORT_ENABLE_ALL`), Exact Frame Reuse ve çok çekirdekli kodek optimizasyonları.

Güncellemeleri uygulama içerisindeki **Hakkında → Güncellemeler** bölümünden denetleyebilirsiniz.

Güncelleme güvenliği RSA-3072 dijital imzaları ve SHA-256 bütünlük doğrulaması ile sağlanır.

Linux sürümü FFmpeg, FFprobe ve OpenSSL gerektirir.

---

This repository hosts digitally signed Windows and Linux binary update components for Radeon Studio (no source code).

Updates are managed through the built-in updater with RSA digital signatures and SHA-256 integrity verification.

Linux Stable requires FFmpeg, FFprobe, and OpenSSL.

No standalone installers or source files are hosted in this repository.


