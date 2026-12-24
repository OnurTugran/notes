---
title: "Bölüm 12 - SQL Injection'dan Korunma Yöntemleri"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - SQL Injection Korunma
  - Parametrik Sorgular
  - Prepared Statement
  - WAF
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - savunma
---

# Bölüm 12 - SQL Injection'dan Korunma Yöntemleri

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 11](11_Stacked_Queries_Out-of-Band_Second-Order.md)

SQL Injection saldırılarına karşı koruma, uygulamanın veri tabanına güvenli ve doğru şekilde erişmesini sağlamak için kritik öneme sahiptir. Bu bölümde, saldırılardan korunmak için alınabilecek temel önlemlerden bahsedeceğiz.

## 1. Parametrik Sorgular Kullanın
Parametrik sorgular (prepared statement), değerler üzerinden yapılan SQL Injection'ı önleyen birincil yöntemdir. Bu yöntem, SQL komutları ile kullanıcı girişlerini birbirinden ayırarak sorgulardaki tehlikeli girdilerin etkisini engeller.

### Örnek Kod

```java
String query = "SELECT * FROM users WHERE username = ? AND password = ?";
PreparedStatement statement = connection.prepareStatement(query);
statement.setString(1, username);
statement.setString(2, passwordHash);
ResultSet result = statement.executeQuery();
```

## 2. Girdi Doğrulama
Kullanıcı girişleri, sorgularda veya fonksiyonlarda doğrudan kullanılmadan önce mutlaka doğrulanmalı ve temizlenmelidir. Doğru formatta olmayan veriler reddedilmelidir. Girdi doğrulama ek bir savunmadır; parametrik sorguların yerine geçmez.

* **Beyaz Liste Yaklaşımı:** Girdiler sadece belirli bir desenle veya sınırlı bir karakter setiyle eşleşiyorsa kabul edin.

## 3. Minimum İzinlerle Veri Tabanına Erişim Sağlayın
Her kullanıcı veya uygulama bileşenine, veri tabanına erişim için yalnızca ihtiyaç duyduğu izinleri verin. Bir uygulamanın tüm tablolara erişimine gerek yoksa, sadece ihtiyaç duyulan tablo veya sütunlara izin verilmelidir.

## 4. Hata Mesajlarını Sınırlayın
Hata mesajları, saldırganların veri tabanı yapısı veya uygulama hakkında bilgi edinmelerine yardımcı olabilir. Bu nedenle, kullanıcılara gösterilen hata mesajlarını sınırlayın ve teknik detayları gizleyin.

## 5. Güncellemeleri ve Yamaları Uygulayın
Veri tabanı yönetim sisteminizi, web sunucunuzu ve uygulama frameworkünü düzenli olarak güncelleyin. Yazılım yamalarını zamanında uygulayarak keşfedilen güvenlik açıklarından korunabilirsiniz.

## 6. Web Uygulama Güvenlik Duvarı (WAF) Kullanın
Web Uygulama Güvenlik Duvarı, zararlı trafik ve saldırı kalıplarını tespit ederek saldırıları engelleyebilir. Uygulama seviyesinde ek bir güvenlik katmanı olarak WAF kullanabilirsiniz.

## 7. Yalnız Başına Yeterli Olmayan Yöntemler

* **Kaçış (escape) fonksiyonları ve kara listeler:** Tırnak işaretini kaçırmak ya da `UNION`, `SELECT` gibi kelimeleri engellemek, sayısal parametrelerde (`id=1 OR 1=1`), farklı karakter kodlamalarında ve büyük/küçük harf değişiklikleriyle aşılabilir. Parametreli sorguların yerini tutmaz.
* **Stored procedure'ler:** Prosedürün içinde girdiyle dinamik SQL oluşturuluyorsa (`EXEC('SELECT ... ' + @girdi)`) zafiyet aynen devam eder.
* **WAF:** Bilinen saldırı kalıplarını engeller, ancak tamper teknikleriyle aşılabilir. Ek bir katmandır, kodu düzeltmenin yerini tutmaz.
* **Tablo ve sütun adları:** `ORDER BY` sütunu ya da tablo adı gibi sorgu yapısının parçaları parametre olarak verilemez. Bunlar kullanıcıdan alınıyorsa yalnız önceden belirlenmiş değerlerden biri (beyaz liste) kabul edilmelidir

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> Önceki bölümlerdeki zafiyetli ve düzeltilmiş kod örnekleri: [Bölüm 6](06_SQL_Injection_Zafiyet_T%C3%BCrleri_Login_Bypass.md). OWASP perspektifi: [A05 Injection](../OWASP_Top_10/06_A05_Injection.md).

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 11](11_Stacked_Queries_Out-of-Band_Second-Order.md)
