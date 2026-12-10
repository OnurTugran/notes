---
title: "Manuel Keşif"
ana-not: "[[00_Dizin_Tarama_Indeks]]"
tarih: 2026-12-09
aliases:
  - Manuel Keşif
  - robots.txt
  - sitemap.xml
tags:
  - siber-guvenlik
  - dizin-tarama
  - web-hacking
  - manuel-kesif
  - robots-txt
  - sitemap
---

# Manuel Keşif

> ◀ [Giriş: Dizin Tarama, İçerik Keşfi ve Fuzzing](01_Giris_Dizin_Tarama.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Gobuster](03_Gobuster.md) ▶

Otomatik araçlarla dosya/dizin taramasına başlamadan önce yaygın olarak kullanılan bazı dosyaları **manuel olarak** da kontrol edebiliriz.

---

## robots.txt

Arama motoru robotlarının site içinde **hangi sayfaları ziyaret edip indeksleyebileceğini**, hangilerini ziyaret etmemesi gerektiğini belirten bir standarttır. Site sahibi, botların taramasını istemediği sayfa ve dizinleri `Disallow` ile belirtir.

> [!WARNING]
> **`Disallow` bir güvenlik kontrolü değildir**
> `Disallow` yalnızca taramayı engeller; sayfa yine de arama sonuçlarında görünebilir. Dosya herkese açık olduğu için burada listelenen yollar **gizli kalmaz, tam tersine dikkat çeker.**

### Sızma testinde değeri

robots.txt, potansiyel zafiyetleri ve gizli olabilecek dizin/dosyaları keşfetmek için başvurulan bir kaynaktır. Birçok site yöneticisi hassas olabilecek veya keşfedilmemesi gereken yolları buraya "yasaklar". Ama "yasaklanmış" bu yollar genellikle **daha fazla incelemeye değer** yerlerdir.

Örneğin `/admin` dizininin yasaklanmış olması bir yönetici arayüzünün varlığına işaret edebilir ve daha detaylı inceleme gerektirir.

### Kullanımı

```text
https://target.com/robots.txt
```

**Örnek robots.txt:**

```text
User-agent: *
Disallow: /admin
Disallow: /private_data
Disallow: /temp
```

---

## sitemap.xml

Web sitesinin **yapısal bir haritasını** sunan XML formatında bir dosyadır. Önemli sayfaların listesini içerir ve arama motorlarının siteyi daha etkin taramasına yardımcı olur. Site sahibinin arama motorlarına bildirmek istediği sayfa adreslerini (ve isteğe bağlı olarak son güncellenme tarihlerini) listeler; **sitedeki her sayfayı içermek zorunda değildir.**

Özellikle büyük, sürekli güncellenen veya karmaşık link yapısına sahip siteler için önemlidir; yeni içeriklerin daha hızlı keşfedilmesine yardımcı olur ve SEO performansını doğrudan etkileyebilir.

### Sızma testinde değeri

- Hedef sitenin **kapsamlı bir görünümünü** elde etmek için önemli bir kaynaktır.
- Hangi sayfalara odaklanılacağı konusunda ipucu verir.
- Potansiyel olarak **ihmal edilmiş veya unutulmuş sayfaları** ortaya çıkarabilir.
- Uzmanlar bu dosyayı analiz ederek gizli veya daha az bilinen sayfalardaki güvenlik açıklarını belirlemek için **başlangıç noktası** olarak kullanır.

> [!TIP]
> **Dikkat edilecek yer**
> `sitemap.xml` içinde listelenen ama normal kullanıcıların erişimine kapalı olan sayfalar, güvenlik açısından daha detaylı incelenmelidir.

### Kullanımı

```text
https://target.com/sitemap.xml
```

**Örnek sitemap.xml:**

```xml
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
   <url>
      <loc>http://www.example.com/</loc>
      <lastmod>2024-01-01</lastmod>
      <changefreq>daily</changefreq>
      <priority>1.0</priority>
   </url>
   <url>
      <loc>http://www.example.com/about</loc>
   </url>
   <url>
      <loc>http://www.example.com/contact</loc>
   </url>
</urlset>
```

---

## Özet

| Dosya | Ne anlatır | Pentest'te ne aranır |
|---|---|---|
| `robots.txt` | Botların gitmemesi istenen yollar (`Disallow`) | `/admin`, `/private_data`, `/temp` gibi gizli olması istenen yollar |
| `sitemap.xml` | Sitenin indekslenmesi istenen sayfaları | Unutulmuş veya erişime kapalı sayfalar |

---
> ◀ [Giriş: Dizin Tarama, İçerik Keşfi ve Fuzzing](01_Giris_Dizin_Tarama.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Gobuster](03_Gobuster.md) ▶
