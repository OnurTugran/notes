---
title: "SQLMap (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-18
aliases:
  - SQLMap
  - sqlmap
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - sqlmap
  - moc
---

# SQLMap

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> SQLMap notları. Bölümler geldikçe eklenir.

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında kullan.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_SQLMap_Giri%C5%9F.md) | Özellikler, entegrasyonlar, bağımlılıklar, kurulum ve kullanım |
| 2 | [SQL Temelleri](02_SQL_Temelleri.md) | Veritabanı, tablo, temel komutlar, WHERE, anahtarlar ve SQL güvenliği |
| 3 | [SQL Injection](03_SQL_Injection.md) | Nasıl çalışır, tespit (AND 1=1 / 1=2), enjeksiyon türleri ve korunma yöntemleri |
| 4 | [SQLMap Temel Kullanımı](04_SQLMap_Temel_Kullanimi.md) | Yardım menüsü, temel parametreler, GET ve POST üzerinden ilk tarama |
| 5 | [Bilgi Toplama](05_SQLMap_Bilgi_Toplama.md) | Kullanıcı, veritabanı, hash, tablo, sütun, veri çekme ve diğer parametreler |
| 6 | [Yaygın Saldırı Teknikleri](06_Yaygin_Saldiri_Teknikleri.md) | --technique (BEUSTQ): Boolean, Error, UNION, Stacked, Time-based, Inline ve Out-of-band |
| 7 | [Gelişmiş Özellikler](07_SQLMap_Gelismis_Ozellikleri.md) | İstek dosyası (-r), POST, oturum, özel sorgular, HTTP parametreleri, Tor/proxy, işletim sistemi erişimi |
| 8 | [Enjeksiyon Noktaları ve Filtre Atlatma](08_Enjeksiyon_Noktalari_ve_Filtre_Atlatma.md) | Çerez/başlık/JSON noktaları, `*` işareti, second-order, --forms, tamper betikleri |

## İlgili Notlar
- SQL injection temelleri ve teknikleri: [Web Hacking / SQL Injection](../Web_Hacking/00_Web_Hacking_Index.md)
- Injection kategorisi: [OWASP A05 Injection](../OWASP_Top_10/06_A05_Injection.md)
- İstekleri yakalamak (sqlmap'e `-r` ile verilecek istek dosyası): [Burp Suite - Proxy](../Burp_Suite/05_Proxy.md)
- Veritabanı sunucuları ve portları: [Veri Tabanı Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/07_Veri_Taban%C4%B1_Sunucusu.md)
