---
title: "Bölüm 5 - Özel Karakterler"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - Özel Karakterler
  - SQL Yorum Satırları
  - SQLi yorum
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - sql
---

# Bölüm 5 - Özel Karakterler

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 4](04_Mant%C4%B1ksal_Operat%C3%B6rler.md)

SQL'de kullanılan özel karakterler, belirli işlevleri yerine getirmek veya veritabanı sorgularında özel anlamlar taşımak için kullanılır. Aşağıdaki tablo, SQL'de sıklıkla kullanılan bazı önemli özel karakterler ve açıklamalarını içermektedir.

| Karakter | Açıklama | Örnek Kullanım |
|---|---|---|
| `*` | Tüm sütunları seçmek için kullanılır | `SELECT * FROM users;` |
| `%` | 'LIKE' sorgularında herhangi bir karakter dizisini temsil eder | `SELECT * FROM users WHERE name LIKE 'A%';` |
| `_` | 'LIKE' sorgularında tek bir karakteri temsil eder | `SELECT * FROM users WHERE name LIKE 'A_';` |
| `'` | Karakter dizilerini sınırlamak için kullanılır | `SELECT * FROM users WHERE name = 'Jack';` |
| `"` | Standart SQL'de ve PostgreSQL'de sütun ve tablo adlarını sınırlar. MySQL'de varsayılan olarak string sınırlayıcıdır; MySQL'de adlar için ters tırnak (`` ` ``) kullanılır | `SELECT "name" FROM "users";` |
| `;` | Sorgu sonlandırıcı olarak kullanılır, SQL komutlarını birbirinden ayırır | `SELECT * FROM users; SELECT * FROM products;` |
| `--` | Satır sonuna kadar olan kısmı yorum olarak işaretler (MySQL'de -- işaretinden sonra boşluk gerekir) | `SELECT * FROM users -- Bu sorgu tüm kullanıcıları listeler` |
| `/* */` | Çok satırlı yorum blokları için kullanılır | `/* Bu yorum birden fazla satırı kapsar */ SELECT * FROM users;` |
| `+` | Aritmetik toplama operatörü, SQL Server'da stringleri birleştirmek için de kullanılır (MySQL'de CONCAT(), PostgreSQL ve Oracle'da \`\`\` | |
| `,` | Sütunları ayırmak için kullanılır | `SELECT name, surname, age FROM users;` |
| `#` | MySQL'de tek satırlık yorum başlatıcısı olarak kullanılır | `SELECT * FROM users # Bu yorum satırı` |
| `=` | Eşitlik operatörü, iki değerin eşit olup olmadığını kontrol eder | `SELECT * FROM users WHERE age = 30;` |
| `(, )` | Fonksiyonlar ve sorgu gruplamalarında kullanılır | `SELECT SUM(age) FROM users WHERE age > 20;` |
| `%00` | Null byte'ın (0x00) URL kodlanmış hâli. SQL sorgusunu sonlandırmaz. Bazı uygulamalarda (ör. C tabanlı kütüphaneler, eski PHP sürümleri) string'i bu noktada keserek filtrelerin atlatılmasında kullanılabilir. | `?id=1'%00` |

> [!INFO]
> **Ek not (kaynak metne ait değil)**
> Kaynak metinde `+` satırı "PostgreSQL ve Oracle'da" cümlesinin ortasında kesilmiş geldi (örnek sütunu da boş). Orada büyük olasılıkla `||` string birleştirme operatöründen söz ediliyordu; bu, [Bölüm 4](04_Mant%C4%B1ksal_Operat%C3%B6rler.md)'teki "Sembol Operatörleri" notuyla da uyumlu. Metni değiştirmeden bıraktım; eksik cümleyi gönderirsen ekleyebilirim.

## Yorum Satırları
SQL Injection payload'larında yorum, sorgunun bizden sonra gelen kısmını (ör. kapanış tırnağı ya da parola kontrolü) etkisiz bırakmak için kullanılır. Veritabanlarına göre kullanılabilecek yorumlar:

| Yorum | MySQL | MSSQL | PostgreSQL | Oracle | SQLite |
|---|---|---|---|---|---|
| `--` (arkasında boşlukla) | ✓ | ✓ | ✓ | ✓ | ✓ |
| `--` (arkasında boşluk olmadan, ör. `--'`) | ✗ | ✓ | ✓ | ✓ | ✓ |
| `-- -` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `#` | ✓ | ✗ | ✗ | ✗ | ✗ |
| `/* ... */` | ✓ | ✓ | ✓ | ✓ | ✓ |

- MySQL'de `--` işaretinden sonra mutlaka boşluk gelmelidir. Payload'ın sonundaki boşluk tarayıcıda ya da uygulamada silinebileceği için genellikle `-- -` yazılır; sondaki `-` yalnız boşluğu korur.
- `#` yalnız MySQL'de yorumdur. URL'deki bir parametrede kullanırken `%23` olarak yazılmalıdır; aksi halde tarayıcı `#` sonrasını sunucuya hiç göndermez.
- URL'de boşluk `+` ya da `%20` olarak yazılır: `?id=1'+OR+1=1--+-`
- `/* ... */` satır ortasında da kullanılabilir; boşluk yerine `/**/` yazmak (`UNION/**/SELECT`) bazı filtreleri atlatmak için kullanılır.

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 4](04_Mant%C4%B1ksal_Operat%C3%B6rler.md) · ➡️ [Bölüm 6](06_SQL_Injection_Zafiyet_T%C3%BCrleri_Login_Bypass.md)
