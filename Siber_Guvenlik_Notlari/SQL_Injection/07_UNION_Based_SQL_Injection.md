---
title: "Bölüm 7 - UNION Based SQL Injection"
ana-not: "[[00_SQL_Injection_İndeks]]"
tarih: 2026-12-20
aliases:
  - UNION Based SQL Injection
  - UNION SQLi
  - information_schema
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - union
---

# Bölüm 7 - UNION Based SQL Injection

> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 6](06_SQL_Injection_Zafiyet_T%C3%BCrleri_Login_Bypass.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

UNION Based SQL Injection, SQL Injection türleri arasında özellikle veri sızdırmak için kullanılan etkili bir yöntemdir. Bu teknik, SQL sorgularının UNION operatörü kullanılarak birleştirilmesi esasına dayanır. UNION operatörü, iki veya daha fazla SQL sorgusunun sonuçlarını tek bir sorgu sonucu olarak birleştirmek için kullanılır.

UNION SQL Injection saldırıları, orijinal sorguya ek sorgular ekleyerek yürütülür. Saldırının başarılı olabilmesi için orijinal sorgu ve eklenen sorgunun sonuçları aynı sayıda sütun içermeli ve bu sütunların veri tipleri uyumlu olmalıdır.

## Temel Adımlar

1. Sütun Sayısını Belirleme: İlk adım olarak hedef alınan uygulamada çalışan SQL sorgusunun kaç sütundan veri çektiği tespit edilmelidir. Sütun sayısının öğrenilmesi UNION ile birlikte yazacağımız SQL Injection payloadının doğru çalışması için gereklidir. Sütun sayısını tespit etmek için genellikle ORDER BY yöntemi veya UNION sorgusunun değiştirilerek deneme-yanılma yöntemine dayanan teknikler kullanılır.

2. Veri Tipi Uyumluluğunu Sağlama: Sütunların veri tiplerinin uyumlu olduğundan emin olunmalıdır, çünkü UNION kullanılırken tüm sorguların aynı yapıda olması gerekir.

3. Bilgi Çıkarma: Saldırgan, UNION komutunu kullanarak ek bilgileri elde edecek ek sorgular ekler.

## Uygulama

UNION Based SQL Injection tekniğini daha iyi anlamak için bir uygulama yapalım. Uygulama için UNION Based SQL Injection zafiyeti bulunan örnek bir web uygulaması kullanacağız.

Uygulamaya gittiğimizde bizi şöyle bir sayfa karşılıyor.

> 🖼️ *Uygulama (kaynak metinde bu yerde görsel vardı; görsel gelmedi)*

İlk olarak SQL Injection zafiyetinin varlığını test etmek için `' OR 1=1#` payloadını kullanalım.

> 🖼️ *Uygulama (kaynak metinde bu yerde görsel vardı; görsel gelmedi)*

Kullandığımız bu payload ile birlikte SQL Injection zafiyetinin varlığını keşfettiğimizi aşağıdaki görselden de görebiliriz. Yazmış olduğumuz payload ile, arka planda çalışan SQL sorgusuna müdahale ettik ve yaklaşık 100 kadar araç kaydının bilgisini çektik.

> 🖼️ *Uygulama (kaynak metinde bu yerde görsel vardı; görsel gelmedi)*

## Sütun Sayısını Belirleme

Şimdi aşağıdaki gibi bir UNION SQL Injection payloadı yazarak sütun sayısını tespit etmeye çalışalım.

Örnek Payload: `FORD' UNION SELECT 1,2 #`

Bu payload ile birlikte, arka planda çalışan SQL sorgusunda 2 sütundan veri çekildiğini varsayarak deneme yapıyoruz. Eğer yaptığımız deneme başarılı olursa sonuç alacağız, deneme başarısız olursa sonuç almayacağız.

> 🖼️ *Sütun Sayısını Belirleme (kaynak metinde bu yerde görsel vardı; görsel gelmedi)*

Yukarıdaki görselde de görüldüğü üzere sonuç alamadık. Denemelerimizi sırasıyla 3 sütun, 4 sütun, 5 sütun için denemeye devam edeceğiz.

> 🖼️ *Sütun Sayısını Belirleme (kaynak metinde bu yerde görsel vardı; görsel gelmedi)*

Evet sütun sayısını bulmayı başardık! Yukarıdaki görselde de görüldüğü üzere, çıkan sonuç tablosunun en altında 1,2,3,4 verilerini içeren bir satır bulunuyor.

## Veri Çıkarma

Şimdi çalışan payloadımızdaki UNION kısmını düzenleyerek veri tabanından istediğimiz veriyi çıkarabiliriz.

Doğru Payload: `FORD' UNION SELECT 1,2,3,4 #`

## Bilgi Toplama Fonksiyonları

MySQL'deki bazı bilgi toplama fonksiyonları aşağıdaki gibidir.

| Fonksiyon | Açıklama |
|---|---|
| `USER()` | Veri tabanı kullanıcı adı ve host adını geri döndürür |
| `DATABASE()` | Seçili veri tabanı bilgisini geri döndürür |
| `VERSION()` | SQL sunucusunun sürüm bilgisini geri döndürür |

Şimdi bu fonksiyonları SQL Injection payloadımıza ekleyelim ve çalıştıralım.

Payload: `FORD' UNION SELECT USER(),DATABASE(),VERSION(),4 #`

> 🖼️ *Bilgi Toplama Fonksiyonları (kaynak metinde bu yerde görsel vardı; görsel gelmedi)*

UNION Based SQL Injection yöntemi kullanılarak temel olarak veri çıkarma işlemlerini gerçekleştirdik.

## Tabloları ve Sütunları Bulmak

Başka tablolardaki verileri çekmek için önce tablo ve sütun adlarını bilmemiz gerekir. MySQL'de bu bilgiler information_schema veritabanında tutulur.

Mevcut veritabanındaki tablolar:

```sql
FORD' UNION SELECT table_name,2,3,4 FROM information_schema.tables WHERE table_schema=DATABASE() #
```

Bir tablonun sütunları (örneğin users tablosu):

```sql
FORD' UNION SELECT column_name,2,3,4 FROM information_schema.columns WHERE table_schema=DATABASE() AND table_name='users' #
```

Tablodaki veriler:

```sql
FORD' UNION SELECT username,password,3,4 FROM users #
```

Bir sütuna birden fazla değer sığdırmak için CONCAT(username,':',password), bütün satırları tek satırda görmek için GROUP_CONCAT() kullanılabilir.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> Aynı konunun daha ayrıntılı işlenişi: [SQLi UNION Saldırıları](../Web_Hacking/01.1_SQLi_Union.md).

---
> 📚 [İndeks](00_SQL_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 6](06_SQL_Injection_Zafiyet_T%C3%BCrleri_Login_Bypass.md) · ➡️ [Bölüm 8](08_Error_Based_SQL_Injection.md)
