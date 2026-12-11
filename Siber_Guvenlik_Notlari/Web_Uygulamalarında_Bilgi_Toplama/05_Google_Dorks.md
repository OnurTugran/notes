---
title: "Bölüm 5 - Google Dorks"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-11
aliases:
  - Google Dorks
  - Google Hacking
  - GHDB
  - Google Hacking Database
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - pasif-bilgi-toplama
  - google-dork
---

# Bölüm 5 - Google Dorks

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Google Dorks Nedir?
**Google Dorks**, Google arama motorunu kullanarak **hassas bilgilere**, **public verilere** ve **güvenlik açıklarına** ulaşmak için özel arama sorguları kullanma pratiğidir.

Google Dorks, Google'ın **gelişmiş arama operatörlerini** kullanarak belirli bilgilere daha hızlı ulaşmayı sağlayan sorgulardır. Bu operatörler; belirli dosya türlerinde, belirli web sitelerinde veya belirli metinler içeren sayfalarda arama yapmaya olanak tanır.

> [!NOTE]
> Sorgular hedefe değil Google'a gider, bu yüzden Google Dorks bir **pasif bilgi toplama** yöntemidir: [Bölüm 1 - Giriş](01_Web_Bilgi_Toplama_Giri%C5%9F.md). Ancak sonuçlardaki sayfaları açmak hedefe istek göndermek demektir.

## 2. Temel Google Dork Operatörleri

| Operatör | Açıklama | Örnek |
|---|---|---|
| `site:` | Belirli bir site içinde arama yapar | `site:hedef.com` |
| `filetype:` | Belirli bir dosya türünde arama yapar | `filetype:pdf` |
| `inurl:` | URL'sinde belirli bir metin bulunan sayfaları bulur | `inurl:admin` |
| `intext:` | Web sayfasının metni içinde belirli metni arar | `intext:"password"` |
| `intitle:` | Sayfa başlığında belirli metni arar | `intitle:"index of"` |

Sorguları güçlendiren yardımcı işaretler:

| İşaret | Açıklama | Örnek |
|---|---|---|
| `" "` | Tam ifade araması | `"internal use only"` |
| `-` | Sonuçlardan çıkarır | `site:hedef.com -site:www.hedef.com` |
| `OR` | Koşullardan biri yeterli | `filetype:sql OR filetype:bak` |

## 3. Google Dorks Kullanımı
1. **Amaç belirleme:** Ne tür bilgilere ulaşmak istediğini belirle. Bu belirli bir dosya türü, hassas bilgiler veya güvenlik açıkları olabilir.
2. **Operatörleri kullanma:** Amaca uygun operatörleri seç. Operatörleri **kombinleyerek** daha spesifik sonuçlar elde edebilirsin.

### 3.1 Örnek Uygulama

```text
site:youtube.com filetype:pdf
```

Bu sorgu, youtube.com alan adı altında yayınlanmış **PDF dosyalarını** listeler.

### 3.2 Bilgi Toplamada Sık Kullanılan Kombinasyonlar

| Amaç | Dork |
|---|---|
| Dizin listelemesi açık sayfalar | `site:hedef.com intitle:"index of"` |
| Giriş ve yönetim panelleri | `site:hedef.com inurl:login OR inurl:admin` |
| Yedek ve veritabanı dosyaları | `site:hedef.com filetype:sql OR filetype:bak OR filetype:zip` |
| Yapılandırma ve log dosyaları | `site:hedef.com filetype:env OR filetype:log` |
| Alt alan adları | `site:*.hedef.com -site:www.hedef.com` |
| Belgeler (meta veride kullanıcı adları olabilir) | `site:hedef.com filetype:pdf OR filetype:docx` |

> [!WARNING]
> Dork ile bulunan hassas verilere (parola, veritabanı, kişisel bilgi) **izinsiz erişmek suçtur**. Bu sorguları yalnızca izinli hedeflerde ya da kendi sitenin neyi açığa verdiğini kontrol etmek için kullan.

## 4. Google Hacking Database (GHDB)
**Google Hacking Database (GHDB)**, hackerların ve güvenlik araştırmacılarının Google ile güvenlik açıklarını, hassas bilgileri ve ilgili diğer verileri bulmak için kullandıkları **arama sorgularının bir koleksiyonudur**. Potansiyel olarak tehlikeli ve savunmasız web kaynaklarını keşfetmek için özel olarak hazırlanmış sorguları içerir.

Bağlantı: [exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database)

> [!TIP]
> GHDB'deki dorklar kategorilere ayrılmıştır (ör. *Files Containing Passwords*, *Sensitive Directories*, *Vulnerable Servers*). Bir dorku alıp başına `site:hedef.com` ekleyerek kendi hedefine uyarlayabilirsin.

> [!NOTE]
> Google Dork'un OSINT tarafı için: [OSINT: Google Dork ile Bilgi Toplama](../OSINT/04_Google_Dork_ile_Bilgi_Toplama.md). Dorklarla bulunan dizin ve dosyaları doğrulamak için: [Dizin Tarama](../Dizin_Tarama/00_Dizin_Tarama_Indeks.md)

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 4](04_%C4%B0nternet_Ar%C5%9Fivi_Wayback_Machine.md) · ➡️ [Bölüm 6](06_Meta_Dosyalar.md)
