---
title: "Bölüm 4 - Mantıksal Operatörler"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - Mantıksal Operatörler
  - AND OR NOT
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - sql
---

# Bölüm 4 - Mantıksal Operatörler

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 3](03_SQL_Temelleri.md)

SQL'de tek bir koşul bazen kullanıcıların gereksinimlerini karşılamak için yeterli olmayabilir. Bu durumlarda, SQL birden fazla koşulu aynı anda kullanabilmek için mantıksal operatörler sağlar. En yaygın kullanılan mantıksal operatörler AND, OR ve NOT'tur.

## AND Operatörü
AND operatörü, iki koşulu alır ve bu koşulların değerlendirilmesine bağlı olarak doğru veya yanlış değerini döndürür.

```
SELECT 1 = 1 AND 'example' = 'example';
```

Yukarıdaki sorgu, her iki ifadenin de doğru olarak değerlendirilmesi durumunda doğru (1) değerini döndürür. Ancak, ikinci koşul yanlış ise (örneğin 'example' = '1234'), yanlış (0) değerini döndürür.

## OR Operatörü
OR operatörü, iki ifade alır ve ifadelerden en az biri doğru olduğunda doğru değerini döndürür.

```
SELECT 1 = 1 OR 'leet' = '1337';
```

Yukarıdaki sorgu, ilk koşul 1 = 1 doğru olduğu için doğru (1) değerini döndürür. İki koşuldan birinin yanlış olması sonucu yanlış yapmaz.

## NOT Operatörü
NOT operatörü, boolean bir değeri tersine çevirir, yani doğruyu yanlışa, yanlışı doğruya dönüştürür.

```
SELECT NOT 1 = 1;
```

Yukarıdaki örnekte, NOT operatörü 1 = 1 ifadesinin tersini alır ve yanlış (0) döndürür.

## Sembol Operatörleri
AND, OR ve NOT operatörleri MySQL'de sırasıyla &&, || ve ! sembolleri ile de yazılabilir. Bu semboller MySQL'e özgüdür ve MySQL'de kullanımdan kaldırılmaktadır. PostgreSQL, Oracle ve SQLite'ta `||` string birleştirme operatörüdür.

```
SELECT 1 = 1 && 'example' = 'abc';
SELECT 1 = 1 || 'example' = 'abc';
SELECT !(1 = 1);
```

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 3](03_SQL_Temelleri.md) · ➡️ [Bölüm 5](05_%C3%96zel_Karakterler.md)
