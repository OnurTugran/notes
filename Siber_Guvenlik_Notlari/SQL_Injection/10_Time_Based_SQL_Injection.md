---
title: "Bölüm 10 - Time Based SQL Injection"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - Time Based SQL Injection
  - Time-based SQLi
  - SLEEP
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - time-based
  - blind
---

# Bölüm 10 - Time Based SQL Injection

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 9](09_Boolean_Based_SQL_Injection.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

Time based SQL Injection, sayfanın hiçbir koşulda değişmediği, hata mesajı da göstermediği durumlarda kullanılır. Saldırgan, koşul doğruysa veritabanını bir süre bekleten bir ifade ekler ve sayfanın ne kadar geç yanıt verdiğine bakar. Yanıtın gecikmesi "doğru", hemen gelmesi "yanlış" demektir.

## Temel Adımlar
1. **Gecikmeyi Test Etme:** Önce koşulsuz bir bekleme ekleyip yanıtın gerçekten geciktiğini görürüz.

```
?id=1 AND SLEEP(5)            → yanıt yaklaşık 5 saniye gecikirse enjeksiyon vardır
```

2. **Koşula Bağlı Bekleme:** Beklemeyi bir koşula bağlarız. Koşul doğruysa sayfa gecikir, yanlışsa hemen gelir.

```
?id=1 AND IF(1=1, SLEEP(5), 0)   → gecikir (doğru)
?id=1 AND IF(1=2, SLEEP(5), 0)   → hemen gelir (yanlış)
```

3. **Veriyi Karakter Karakter Çıkarma:** Boolean based teknikte olduğu gibi her karakteri ayrı ayrı sorarız:

```
?id=1 AND IF(SUBSTRING(DATABASE(),1,1)='s', SLEEP(5), 0)
```

## Veritabanlarına Göre Bekleme İfadeleri
| Veritabanı | İfade |
|---|---|
| MySQL | `SLEEP(5)`, eski sürümlerde `BENCHMARK(5000000, MD5('a'))` |
| Microsoft SQL Server | `WAITFOR DELAY '0:0:5'` |
| PostgreSQL | `pg_sleep(5)` |

## Dikkat Edilmesi Gerekenler
- Ağ gecikmesi sonuçları yanıltabilir. Bekleme süresini, sayfanın normal yanıt süresinden belirgin şekilde uzun seçmek ve şüpheli sonuçları tekrar denemek gerekir.
- Time based teknik en yavaş tekniktir: her karakter için birden fazla istek ve her doğru cevap için bekleme gerekir. Bu yüzden genellikle başka bir teknik çalışmadığında kullanılır ve araçlarla otomatikleştirilir.
- Aynı anda çok sayıda istek göndermek gecikmeleri birbirine karıştırır; bu teknikte istekleri sırayla göndermek daha güvenilir sonuç verir.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> Aynı konunun daha ayrıntılı işlenişi: [Time-Based Blind SQL Injection](../Web_Hacking/01.4_Time_Based_Blind_SQL.md). Otomatikleştirme için: [SQLMap](../SQLMap/00_SQLMap_%C4%B0ndeks.md).

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 9](09_Boolean_Based_SQL_Injection.md) · ➡️ [Bölüm 11](11_Stacked_Queries_Out-of-Band_Second-Order.md)
