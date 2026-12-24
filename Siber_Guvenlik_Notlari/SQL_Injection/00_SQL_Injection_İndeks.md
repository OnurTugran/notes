---
title: "SQL Injection (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-20
aliases:
  - SQL Injection
  - SQLi
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - moc
---

# SQL Injection

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> SQL Injection dersi notları. Bölümler geldikçe eklenir.

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında dene.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_SQL_Injection_Giri%C5%9F.md) | SQL, SQL Injection, tarihçe, sınıflandırma, etki, önleme |
| 2 | [Veri Tabanları](02_Veri_Tabanlar%C4%B1.md) | DBMS, ilişkisel veritabanları, NoSQL |
| 3 | [SQL Temelleri](03_SQL_Temelleri.md) | MySQL'e bağlanma, veritabanı/tablo oluşturma, INSERT, SELECT, UPDATE, DELETE, UNION, DROP |
| 4 | [Mantıksal Operatörler](04_Mant%C4%B1ksal_Operat%C3%B6rler.md) | AND, OR, NOT ve sembol operatörleri (&&, \|\|, !) |
| 5 | [Özel Karakterler](05_%C3%96zel_Karakterler.md) | SQL özel karakterleri, yorum satırları (`--`, `#`, `/* */`) ve veritabanı farkları |
| 6 | [SQL Injection'a Giriş, Türleri ve Login Bypass](06_SQL_Injection_Zafiyet_T%C3%BCrleri_Login_Bypass.md) | Zafiyet sebepleri, In-Band / Out-of-Band / Blind türleri, login bypass ve payload tablosu, güvenlik önerisi |
| 7 | [UNION Based SQL Injection](07_UNION_Based_SQL_Injection.md) | Sütun sayısı bulma, veri çıkarma, bilgi toplama fonksiyonları, information_schema ile tablo ve sütun bulma |
| 8 | [Error Based SQL Injection](08_Error_Based_SQL_Injection.md) | Hata mesajlarıyla veri sızdırma, EXTRACTVALUE / UPDATEXML, MSSQL ve PostgreSQL örnekleri |
| 9 | [Boolean Based SQL Injection](09_Boolean_Based_SQL_Injection.md) | Doğru/yanlış yanıt farkıyla veri çıkarma, LENGTH / SUBSTRING / ASCII örnekleri |
| 10 | [Time Based SQL Injection](10_Time_Based_SQL_Injection.md) | Gecikme farkıyla veri çıkarma, SLEEP / WAITFOR / pg_sleep, dikkat edilecekler |
| 11 | [Stacked Queries, Out-of-Band ve Second-Order](11_Stacked_Queries_Out-of-Band_Second-Order.md) | Yığılmış sorgular, DNS ile veri sızdırma, ikinci dereceden SQL Injection |
| 12 | [SQL Injection'dan Korunma Yöntemleri](12_SQL_Injection_Korunma_Y%C3%B6ntemleri.md) | Parametrik sorgular, girdi doğrulama, minimum izin, hata mesajları, güncelleme, WAF, tek başına yetersiz yöntemler |

## İlgili Notlar
- Önceki SQL Injection notları (UNION, Blind, Error-Based, Time-Based, OAST): [Web Hacking / SQL Injection](../Web_Hacking/00_Web_Hacking_Index.md)
- Otomatik sömürü aracı: [SQLMap](../SQLMap/00_SQLMap_%C4%B0ndeks.md)
- Injection kategorisi: [OWASP A05 Injection](../OWASP_Top_10/06_A05_Injection.md)
- Veritabanı sunucuları: [Veri Tabanı Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/07_Veri_Taban%C4%B1_Sunucusu.md)
