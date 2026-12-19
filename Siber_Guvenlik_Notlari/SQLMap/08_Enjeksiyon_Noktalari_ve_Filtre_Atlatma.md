---
title: "Bölüm 8 - Enjeksiyon Noktaları ve Filtre Atlatma"
ana-not: "[[00_SQLMap_İndeks]]"
tarih: 2026-12-19
aliases:
  - Enjeksiyon Noktaları ve Filtre Atlatma
  - Tamper
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - sqlmap
---

# Bölüm 8 - Enjeksiyon Noktaları ve Filtre Atlatma

> 📚 [İndeks](00_SQLMap_%C4%B0ndeks.md)

SQL enjeksiyonu yalnız URL'deki ?id=1 gibi parametrelerde olmaz. Uygulamanın sorguya koyduğu her değer bir enjeksiyon noktası olabilir. Bu bölümde SQLMap'e farklı noktaları nasıl test ettireceğimize ve filtreleri nasıl aşabileceğimize bakalım.

## Hangi Parametreler Test Edilir?
Varsayılan olarak SQLMap, URL'deki (GET) ve --data ile verilen (POST) parametreleri test eder. Diğer noktalar --level ile açılır:

| Seviye | Eklenen noktalar |
|---|---|
| `--level=2` | Çerezler (Cookie) |
| `--level=3` | User-Agent ve Referer başlıkları |
| `--level=5` | Host başlığı |

Yalnız belirli parametreleri test etmek için -p, bazılarını dışarıda bırakmak için --skip kullanılır.

**Örnek: Çerezdeki enjeksiyon**

```bash
sqlmap -u "http://example.com/profile.php" --cookie="user_id=5" -p user_id --level=2
```

## Özel Enjeksiyon Noktası (*)
Bazı uygulamalar değeri parametre olarak değil, adresin bir parçası olarak alır (ör. /products/5). Ayrıca JSON gövdeleri ya da özel başlıklar da sorguya girebilir. Bu durumlarda enjeksiyonun yapılacağı yere yıldız (*) koyarız; SQLMap yalnız orayı test eder.

**URL yolunda**

```bash
sqlmap -u "http://example.com/products/5*"
```

**JSON gövdesinde**

```bash
sqlmap -u "http://example.com/api/login" --data='{"username":"admin*","password":"test"}' -H "Content-Type: application/json"
```

**Başlıkta**

```bash
sqlmap -u "http://example.com/" -H "X-Forwarded-For: 127.0.0.1*"
```

Aynı işaret -r ile verilen istek dosyasının içinde de kullanılabilir.

## Second-order (İkinci Dereceden) SQL Injection
Bazı uygulamalarda girilen değer önce kaydedilir, sorguda ise başka bir sayfada kullanılır. Örneğin kayıt formuna yazılan kullanıcı adı, profil sayfası açılırken sorguya girer. Bu durumda enjeksiyonun sonucu, isteği gönderdiğimiz sayfada değil başka bir sayfada görünür. SQLMap'e sonucu okuyacağı sayfayı --second-url ile (ya da bir istek dosyası olarak --second-req ile) veririz.

**Örnek Kullanım**

```bash
sqlmap -u "http://example.com/register.php" --data="username=test&password=test" -p username --second-url="http://example.com/profile.php"
```

## Formları ve Sayfaları Bulmak
Test edilecek adresi tek tek vermek yerine SQLMap'e bulmasını da söyleyebiliriz:

- `--forms`: Verilen sayfadaki HTML formlarını bulur ve alanlarını test eder.
- `--crawl=2`: Siteyi verilen derinliğe kadar gezer ve bulduğu parametreli adresleri test eder.

**Örnek Kullanım**

```bash
sqlmap -u "http://example.com/" --forms --batch
```

## Filtreleri Atlatmak: Tamper Betikleri
Uygulama ya da bir WAF, payload'daki boşluk, UNION, SELECT gibi ifadeleri engelliyor olabilir. SQLMap'in tamper betikleri payload'ları göndermeden önce değiştirir. Örneğin space2comment boşlukları /**/ ile, between karşılaştırmaları BETWEEN ile değiştirir. Birden fazla betik virgülle yazılabilir; bütün betikler --list-tampers ile listelenir.

**Örnek Kullanım**

```bash
sqlmap -u "http://example.com/vulnerable.php?id=1" --tamper=space2comment,between
```

Payload'ın başına ve sonuna eklenecekleri kendimiz belirlemek için --prefix ve --suffix kullanılabilir (ör. değer bir parantez içinde sorguya giriyorsa).

## Laboratuvarlarda Tarama Hızı
SQLMap varsayılan olarak tek thread ile çalışır ve bu laboratuvarlar için yeterlidir. --threads değerini artırmak çoğu zaman taramayı hızlandırmaz: time-based testlerde SQLMap çoklu thread'i kendisi kapatır, fazla istekler de hedef tarafından 429 Too Many Requests ile geri çevrilebilir. Taramayı kısaltmanın daha iyi yolları -p ile parametreyi, --technique ile tekniği ve --dbms ile veritabanını belirtmektir.

---
> 📚 [İndeks](00_SQLMap_%C4%B0ndeks.md)
