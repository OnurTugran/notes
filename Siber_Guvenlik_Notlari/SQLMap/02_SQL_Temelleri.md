---
title: "Bölüm 2 - SQL Temelleri"
ana-not: "[[00_SQLMap_İndeks]]"
tarih: 2026-12-18
aliases:
  - SQL Temelleri
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - sqlmap
  - sql
---

# Bölüm 2 - SQL Temelleri

> 📚 [İndeks](00_SQLMap_%C4%B0ndeks.md)

SQLMap aracını öğrenmeye başlamadan önce SQL ve SQL Injection kavramlarına ve temellerine hakim olmamız gerekir. Bu kısımda SQL temellerine özet olarak değineceğiz.

SQL (Structured Query Language), veritabanları ile etkileşim kurmak için kullanılan standart bir dil olup, veri eklemek, güncellemek, silmek ve sorgulamak için kullanılan bir sorgulama dilidir. SQL temellerini kavramak, veritabanı yönetimi ve güvenlik açıklarını anlamak için kritik öneme sahiptir.

## Veritabanları ve Tablolar
Bir veritabanı, ilişkili veri tablolarını içeren bir yapıdır. Her tablo, verileri sütunlar (özellikler) ve satırlar (kayıtlar) şeklinde saklar. Veritabanlarını ve tabloları anlamak, SQL ile çalışmak için önemlidir.

## Sütunlar ve Satırlar
Tablolar, sütun ve satırlardan oluşur. Sütunlar, tablonun her bir öğesinin hangi türde veri içereceğini tanımlar (örneğin, isim, adres, telefon numarası). Satırlar ise bu sütunlarda tanımlanan veri türlerine göre düzenlenmiş gerçek veri kayıtlarıdır.

## Temel SQL Komutları
SQL dilinin temel komutları şunlardır:

* SELECT: Veritabanından belirli verileri sorgulamak için kullanılır. Örneğin, `SELECT * FROM users;` tüm kullanıcı kayıtlarını getirir.
* INSERT: Veritabanına yeni bir satır (kayıt) eklemek için kullanılır. Örneğin, `INSERT INTO users (name, age) VALUES ('Ahmet', 30);`.
* UPDATE: Mevcut verileri güncellemek için kullanılır. Örneğin, `UPDATE users SET age = 34 WHERE name = 'Ahmet';`.
* DELETE: Verileri silmek için kullanılır. Örneğin, `DELETE FROM users WHERE name = 'Ahmet';`.

## WHERE Koşulu
Veriler üzerinde işlem yaparken, belirli koşullar altında sorgulama yapılmasını sağlar. Örneğin, `SELECT * FROM users WHERE age > 25;` 25 yaşından büyük tüm kullanıcıları listeler.

## Anahtarlar

* Birincil Anahtar (Primary Key): Her tablo kaydını benzersiz olarak tanımlayan sütundur. Veri bütünlüğünü korumak için kullanılır.
* Yabancı Anahtar (Foreign Key): İki tablo arasında ilişki kurmak için kullanılan anahtardır. Bir tablonun sütunu, başka bir tablonun birincil anahtarına referans verir.

## SQL ve Güvenlik
SQL bilgisi, özellikle SQL enjeksiyonu gibi güvenlik açıklarını anlamak için önemlidir. SQL enjeksiyonu, kötü niyetli aktörlerin ya da siber güvenlik uzmanlarının veritabanı sorgularını manipüle etmeye çalıştığı bir güvenlik zafiyetidir.

---
> 📚 [İndeks](00_SQLMap_%C4%B0ndeks.md)
