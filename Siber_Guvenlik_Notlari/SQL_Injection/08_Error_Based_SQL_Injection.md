---
title: "Bölüm 8 - Error Based SQL Injection"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - Error Based SQL Injection
  - Error-Based SQLi
  - EXTRACTVALUE
  - UPDATEXML
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - error-based
---

# Bölüm 8 - Error Based SQL Injection

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 7](07_UNION_Based_SQL_Injection.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

Error based SQL Injection, veritabanının ürettiği hata mesajları sayfada gösterildiğinde kullanılır. Saldırgan, sorguya hata üretecek bir ifade ekler ve okumak istediği veriyi bu hatanın içine yerleştirir. Böylece veri, sorgunun sonucu sayfada hiç görünmese bile hata mesajıyla birlikte dışarı çıkar.

## Temel Adımlar
1. **Hatanın Görünüp Görünmediğini Test Etme:** Parametreye tek tırnak (`'`) gibi sorguyu bozan bir karakter ekleriz. Sayfada `You have an error in your SQL syntax` gibi bir veritabanı hatası görünüyorsa, hata mesajları kullanıcıya gösteriliyor demektir.

2. **Veriyi Hataya Yerleştirme:** Veritabanına göre, değeri hata mesajına taşıyan bir fonksiyon kullanırız.

3. **Veriyi Parça Parça Okuma:** Hata mesajları genellikle sınırlı uzunluktadır (MySQL'de `EXTRACTVALUE` ve `UPDATEXML` için 32 karakter). Uzun veriler `SUBSTRING` ile parçalar hâlinde okunur.

## MySQL Örnekleri
`EXTRACTVALUE` ve `UPDATEXML` fonksiyonları, geçersiz bir XPath ifadesi aldıklarında bu ifadeyi hata mesajında gösterir. Başına `~` (0x7e) karakteri eklemek ifadeyi geçersiz yapar:

```sql
SELECT * FROM products WHERE id = 1 AND EXTRACTVALUE(1, CONCAT(0x7e, (SELECT VERSION())));
```

Veritabanının cevabı:

```
ERROR 1105 (HY000): XPATH syntax error: '~8.0.36'
```

Aynı şekilde mevcut veritabanının adı ya da bir tablodaki veri okunabilir:

```sql
?id=1 AND UPDATEXML(1, CONCAT(0x7e, (SELECT DATABASE())), 1)
?id=1 AND EXTRACTVALUE(1, CONCAT(0x7e, (SELECT password FROM users LIMIT 0,1)))
```

## Diğer Veritabanları
| Veritabanı | Örnek |
|---|---|
| Microsoft SQL Server | `1 AND 1=CONVERT(int, @@version)`: metni sayıya çevirmeye çalışırken çıkan hata, metnin kendisini gösterir |
| PostgreSQL | `1 AND 1=CAST(version() AS int)`: aynı yöntem |

Error based teknik, blind tekniklere göre çok daha az istekle sonuç verir. Bu yüzden hata mesajlarını kullanıcıya göstermemek, korunma yöntemlerinin önemli bir parçasıdır.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> Aynı konunun daha ayrıntılı işlenişi: [Error-Based SQL Injection](../Web_Hacking/01.3_Error-Based_SQL_Injection.md).

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 7](07_UNION_Based_SQL_Injection.md) · ➡️ [Bölüm 9](09_Boolean_Based_SQL_Injection.md)
