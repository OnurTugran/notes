---
title: "Unrestricted File Upload (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-24
aliases:
  - Unrestricted File Upload
  - File Upload
  - Dosya Yükleme Zafiyeti
tags:
  - siber-guvenlik
  - web
  - file-upload
  - moc
---

# Unrestricted File Upload

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> Unrestricted File Upload dersi notları. Bölümler geldikçe eklenir.
> Kaynak: [Siber Vatan Atölye](https://atolye.sibervatan.org/trainings/unrestricted-file-upload)

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında dene.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_Unrestricted_File_Upload_Giri%C5%9F.md) | Unrestricted File Upload nedir, çalışma mekanizması, etkileri, temel kavramlar (web shell, MIME type, uzantı, beyaz/kara liste), örnek senaryolar |
| 2 | [Shell Temelleri](02_Shell_Temelleri.md) | Linux ve Windows'ta sık kullanılan shell komutları ve açıklamaları |
| 3 | [Zafiyeti Tespit Etmek](03_Zafiyeti_Tespit_Etmek.md) | Test yöntemleri (tür, içerik, MIME, ad/yol, boyut), `cmd.php` web shell örneği, zafiyetli ve güvenli PHP kodu |
| 4 | [Filtre Atlatma Teknikleri](04_Filtre_Atlatma_Teknikleri.md) | MIME type, dosya imzası (`GIF89a`), uzantı, `.htaccess`, null byte ve büyük/küçük harf ile atlatma, teknikleri birleştirmek |
| 5 | [Web Shell Listesi](05_Web_Shell_Listesi.md) | Hazır web shell kaynakları, P0wny Shell, PHP / ASP / JSP / Python / Node.js için basit shell kodları ve PoC adresleri |

## İlgili Notlar
- Dosya yükleme isteğinin yapısı: [HTTP](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/04_Hypertext_Transfer_Protocol_HTTP.md)
- `.htaccess` yüklenebilmesinin etkisi: [Web Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/08_Web_Sunucusu.md)
- İstekleri yakalayıp değiştirmek: [Burp Suite - Repeater](../Burp_Suite/07_Repeater.md)
