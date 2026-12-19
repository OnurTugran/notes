---
title: "Bölüm 1 - SQL Injection Giriş"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - SQL Injection Giriş
  - SQLi Giriş
tags:
  - siber-guvenlik
  - web
  - sql-injection
---

# Bölüm 1 - SQL Injection Giriş

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md)

## SQL
SQL (Structured Query Language), veritabanı sistemlerinde verileri yönetmek için kullanılan standart bir dildir. Verileri sorgulamak, güncellemek, eklemek ve silmek gibi işlemleri gerçekleştirmek için tasarlanmıştır. Çoğu modern veritabanı sistemi, MySQL, PostgreSQL ve SQL Server gibi, SQL kullanarak veritabanı işlemlerini destekler.

## SQL Injection
SQL Injection, kötü niyetli SQL kodlarının bir uygulamanın veritabanı sorgularına enjekte edilmesiyle gerçekleşen bir güvenlik zafiyetidir. Bu saldırılar, uygulamanın veritabanına gönderdiği SQL sorgularına zararlı veriler ekleyerek gerçekleştirilir ve sonuç olarak veritabanının izinsiz şekilde manipüle edilmesine yol açabilir.

## SQL Injection Tarihçesi
SQL Injection, web uygulamalarının yaygınlaşmaya başladığı 1990'ların sonlarında ortaya çıktı. Bu zafiyet, birçok büyük veri ihlaline neden oldu ve zamanla siber güvenlik topluluğunda büyük bir endişe kaynağı haline geldi. Bugün, SQL Injection hala en yaygın web uygulama güvenlik zafiyetlerinden biri olarak kabul edilmektedir.

## SQL Injection Sınıflandırılması
SQL Injection saldırıları genellikle üç ana kategoriye ayrılır:

* **In-band SQL Injection:** Saldırganın aynı iletişim kanalını kullanarak veri çaldığı veya manipüle ettiği durumlar.
* **Blind SQL Injection:** Saldırganın veritabanı yapısını mantıksal çıkarım yoluyla anlamaya çalıştığı durumlar, doğrudan veri aktarımı olmadan.
* **Out-of-band SQL Injection:** Verilerin farklı kanallar veya metotlar kullanılarak transfer edildiği durumlar.

## SQL Injection'ın Etkisi
SQL Injection saldırıları, veritabanındaki hassas bilgilerin çalınmasına, veritabanı yapılarının bozulmasına veya tamamen silinmesine yol açabilir. Ayrıca, bu saldırılar dolaylı olarak uygulamanın bütünlüğünü ve kullanıcıların gizliliğini tehdit eder. Bu sebeplerden dolayı genellikle SQL Injection zafiyetinin etkisi kritiktir.

## SQL Injection'ı Önleme
SQL Injection'dan korunmak için birkaç temel yöntem vardır:

* **Parametreleştirilmiş Sorgular:** Veri enjeksiyonunu engellemek için sorguların yapılandırılmasında parametre kullanımı.
* **Girdi Doğrulaması:** Kullanıcı girdilerinin uygun şekilde doğrulanması ve temizlenmesi.
* **Hata Mesajlarının Yönetimi:** Potansiyel açıkları gizlemek için hata mesajlarının dikkatli bir şekilde yönetilmesi.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> Bu notta anlatılan kategorilerin ayrıntılı işlenişi için: [UNION](../Web_Hacking/01.1_SQLi_Union.md), [Blind](../Web_Hacking/01.2_Blind_SQL.md), [Error-Based](../Web_Hacking/01.3_Error-Based_SQL_Injection.md), [Time-Based](../Web_Hacking/01.4_Time_Based_Blind_SQL.md), [Out-of-Band](../Web_Hacking/01.5_Out-of-Band_OAST.md).

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ➡️ [Bölüm 2](02_Veri_Tabanlar%C4%B1.md)
