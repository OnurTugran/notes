---
title: "Bölüm 11 - Stacked Queries, Out-of-Band ve Second-Order SQL Injection"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - Stacked Queries
  - Out-of-Band SQL Injection
  - Second-Order SQL Injection
  - OOB SQLi
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - stacked-queries
  - out-of-band
  - second-order
---

# Bölüm 11 - Stacked Queries, Out-of-Band ve Second-Order SQL Injection

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 10](10_Time_Based_SQL_Injection.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

Bu bölümde, daha az karşılaşılan ama etkisi büyük olabilen üç SQL Injection türüne bakalım.

## Stacked Queries (Yığılmış Sorgular)
Enjeksiyon noktasından sonra noktalı virgül (`;`) ile yeni bir SQL ifadesi eklenir ve aynı istekte çalıştırılır. Diğer tekniklerde yalnız mevcut `SELECT` sorgusunu değiştirebilirken, burada `INSERT`, `UPDATE`, `DELETE` gibi tamamen yeni komutlar çalıştırılabilir.

```
?id=1; UPDATE users SET password='hacked' WHERE username='admin'-- -
```

Bu teknik, uygulamanın veritabanı sürücüsü tek istekte birden fazla ifadeye izin veriyorsa çalışır. Örneğin Microsoft SQL Server ve PostgreSQL ile sık görülür; PHP'nin `mysqli_query` fonksiyonu ise tek ifade çalıştırdığı için MySQL uygulamalarında çoğu zaman çalışmaz (`mysqli_multi_query` kullanılıyorsa çalışır).

## Out-of-Band
Out-of-band SQL Injection, verinin sayfa üzerinden değil, veritabanı sunucusunun dışarıya yaptığı bir bağlantı üzerinden alındığı türdür. Genellikle veri bir DNS sorgusunun içine yerleştirilir ve saldırganın kontrolündeki alan adının DNS sunucusunda görülür. Sayfa hiçbir şey göstermediğinde ve time based teknik çok yavaş ya da güvenilmez olduğunda kullanılır. Hedef sunucunun dışarıya DNS veya HTTP isteği yapabilmesi gerekir.

Örneğin veritabanının adı `shop` ise, saldırganın DNS sunucusuna `shop.attacker.com` adı için bir sorgu gelir; veri bu sorgunun içinde okunur. MySQL'de bu, giriş bölümündeki `LOAD_FILE` örneğiyle yapılır ve yalnız Windows sunucularda, gerekli yetkiler ve ayarlar varsa çalışır. Bu tür, hedefin dışarıya bağlantı kurabilmesine bağlı olduğu için diğer türlere göre daha az görülür.

## Second-Order (İkinci Dereceden) SQL Injection
Second-order SQL Injection'da girilen değer önce güvenli bir şekilde kaydedilir, ancak daha sonra başka bir işlemde sorguya doğrudan eklenir. Bu yüzden zafiyet, değeri gönderdiğimiz istekte değil, başka bir sayfada ortaya çıkar.

### Örnek Senaryo

1. Kayıt formunda kullanıcı adı olarak `admin'-- -` yazılır. Kayıt sorgusu parametreli olduğu için bu değer olduğu gibi veritabanına kaydedilir.
2. Parola değiştirme sayfası, oturumdaki kullanıcı adını veritabanından okuyup sorguya doğrudan ekler:

```
UPDATE users SET password = 'yeniParola' WHERE username = 'admin'-- -' AND password = 'eskiParola';
```

3. `-- -` sorgunun geri kalanını yorum satırına çevirdiği için eski parola kontrolü atlanır ve `admin` kullanıcısının parolası değişir.

Second-order zafiyetleri bulmak zordur, çünkü girdi ile etkisi farklı yerlerdedir. Korunmak için veritabanından okunan değerler de dahil olmak üzere, sorguya giren her değer parametreli sorgularla kullanılmalıdır.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> "Giriş bölümündeki `LOAD_FILE` örneği" = [Bölüm 6, Out of Band](06_SQL_Injection_Zafiyet_T%C3%BCrleri_Login_Bypass.md). Daha ayrıntılı anlatım: [Out-of-Band (OAST) SQL Injection](../Web_Hacking/01.5_Out-of-Band_OAST.md).

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 10](10_Time_Based_SQL_Injection.md) · ➡️ [Bölüm 12](12_SQL_Injection_Korunma_Y%C3%B6ntemleri.md)
