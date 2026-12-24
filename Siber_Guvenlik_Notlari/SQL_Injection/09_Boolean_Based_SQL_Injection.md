---
title: "Bölüm 9 - Boolean Based SQL Injection"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - Boolean Based SQL Injection
  - Boolean-based SQLi
  - Blind SQLi
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - boolean-based
  - blind
---

# Bölüm 9 - Boolean Based SQL Injection

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 8](08_Error_Based_SQL_Injection.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

Boolean-based SQL Injection, SQL Injection saldırılarında mantıksal değerlendirmeler üzerinden bilgi edinmeye çalışan, veritabanı yapısındaki güvenlik açıklarından faydalanan etkili bir tekniktir. Bu teknik, hedef sistemdeki veri tabanının hassas içeriklerini açığa çıkarmak için sunucudan gelen mantıksal (True/False) yanıtları kullanır.

## Temel Adımlar
1. **Giriş Noktasını Belirleme:** Bu tür bir saldırı, doğrudan kullanıcı girdisi alan sorgulara yönelik yapılır. Öncelikle, hedef alınacak giriş noktası belirlenir; kullanıcı adı veya arama kutusu gibi alanlar incelenir.
2. **Mantıksal Yanıt Değerlendirmesi:** Saldırgan, sorguyu manipüle ederek yanıtın mantıksal sonuçlarına göre veri tabanının yapısı ve içeriği hakkında bilgi edinmeye çalışır. Örneğin, sorguya eklenen koşul doğru olduğunda yanıt farklılaşırsa, saldırgan önemli verileri ele geçirebilir.
3. **Mantıksal Operatörlerle Manipülasyon:** Bu tür saldırılarda sorgular, mantıksal operatörler (AND, OR) ve True/False koşulları kullanılarak manipüle edilir. Örneğin:

* Koşullu Sorgu (Doğru Koşul):

```sql
SELECT * FROM products WHERE id = 1 AND 1=1;
```

Bu sorgu orijinal sorguyla aynı sonucu verir; sayfa normal görünür.

* Koşullu Sorgu (Yanlış Koşul):

```sql
SELECT * FROM products WHERE id = 1 AND 1=2;
```

`1=2` her zaman yanlış olduğu için bu sorgu hiç kayıt döndürmez.

Saldırgan bu iki tür sorgu arasındaki yanıt farkını gözlemleyerek veri tabanında hassas içerikleri bulabilir.

## Uygulama Örneği
Bir ürün sayfasının `id` parametresini sorguya doğrudan eklediğini varsayalım:

```sql
SELECT name, price FROM products WHERE id = 1;
```

Sayfa sorgunun sonucunu göstermese bile, ürün bulunduğunda sayfa dolu, bulunamadığında boş görünür. Bu fark bizim "doğru / yanlış" cevabımızdır. Önce iki koşulla farkı doğrularız:

```
?id=1 AND 1=1    → ürün görünür (doğru)
?id=1 AND 1=2    → ürün görünmez (yanlış)
```

Ardından veriyi karakter karakter sorarız. Örneğin veritabanı adının uzunluğunu ve ilk harfini öğrenmek için:

```
?id=1 AND LENGTH(DATABASE())=6                 → doğruysa ad 6 karakterlidir
?id=1 AND SUBSTRING(DATABASE(),1,1)='s'        → doğruysa ilk harf "s"dir
?id=1 AND ASCII(SUBSTRING(DATABASE(),1,1))>109 → harfi ikili aramayla daha az istekle buluruz
```

Aynı yöntemle tablo adları, kullanıcı adları ve parolalar da çıkarılabilir. Her karakter için çok sayıda istek gerektiği için bu işi elle yapmak yerine genellikle SQLMap gibi araçlarla otomatikleştiririz.

**Not:** `' OR 1=1-- -` gibi girdilerle oturum açma ekranını atlatmak da mantıksal operatörlerle yapılır, ancak bu bir veri çıkarma tekniği değil, "Login Bypass" örneğidir (bkz. SQL Injection'a Giriş).

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> "SQL Injection'a Giriş" = [Bölüm 6](06_SQL_Injection_Zafiyet_T%C3%BCrleri_Login_Bypass.md). Araç: [SQLMap](../SQLMap/00_SQLMap_%C4%B0ndeks.md). Daha ayrıntılı blind anlatımı: [Blind SQL Injection](../Web_Hacking/01.2_Blind_SQL.md).

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 8](08_Error_Based_SQL_Injection.md) · ➡️ [Bölüm 10](10_Time_Based_SQL_Injection.md)
