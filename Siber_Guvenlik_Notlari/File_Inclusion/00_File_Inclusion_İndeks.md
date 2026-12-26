---
title: "File Inclusion (LFI/RFI) (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-26
aliases:
  - File Inclusion
  - LFI
  - RFI
  - Local File Inclusion
  - Remote File Inclusion
tags:
  - siber-guvenlik
  - web
  - file-inclusion
  - moc
---

# File Inclusion (LFI/RFI)

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> File Inclusion (LFI/RFI) dersi notları. Bölümler geldikçe eklenir.
> Kaynak: [Siber Vatan Atölye](https://atolye.sibervatan.org/trainings/file-inclusion-lfirfi)

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında dene.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_File_Inclusion_Giri%C5%9F.md) | File Inclusion nedir, LFI ve RFI, nedenleri, örnek PHP kodu, riskleri, korunma yöntemleri |
| 2 | [Local File Inclusion (LFI)](02_Local_File_Inclusion_LFI.md) | LFI mantığı ve `../`, hassas dosya okuma, log dosyaları, log poisoning ile kod çalıştırma, `php://filter` ile kaynak kod okuma |

## İlgili Notlar
- File Inclusion ve Directory Traversal kavramlarının kısa tanımı: [Unrestricted File Upload - Giriş](../Unrestricted_File_Upload/01_Unrestricted_File_Upload_Giri%C5%9F.md)
- Sunucuda komut çalıştırma: [Command Injection](../Command_Injection/00_Command_Injection_%C4%B0ndeks.md)
- Gerçek bir LFI örneği (Mail Masta eklentisi): [WordPress Saldırıları](../WordPress/03_WordPress_Sald%C4%B1r%C4%B1lar%C4%B1.md)
- Web sunucusu ayarlarından doğan path traversal: [Web Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/08_Web_Sunucusu.md)
- İstekleri yakalayıp değiştirmek: [Burp Suite - Repeater](../Burp_Suite/07_Repeater.md)
