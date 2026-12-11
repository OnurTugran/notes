---
title: "Bölüm 4 - İnternet Arşivi - Wayback Machine"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-11
aliases:
  - Wayback Machine
  - İnternet Arşivi
  - Internet Archive
  - CDX API
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - pasif-bilgi-toplama
---

# Bölüm 4 - İnternet Arşivi - Wayback Machine

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Wayback Machine Nedir?
İnternet Arşivi'nin (Internet Archive) web arşivi olan **Wayback Machine**, internetin dijital bir **zaman kapsülüdür** diyebiliriz. **1996** yılından bu yana web sayfalarının arşivlenmiş kopyalarını saklar ve kullanıcılara sayfaların geçmişteki hallerine erişim imkânı sunar.

Wayback Machine, internet sayfalarının **zaman içindeki değişikliklerini** takip eden bir arşivleme servisidir. Kullanıcılar bu servis aracılığıyla milyarlarca web sayfasının geçmişteki versiyonlarını görüntüleyebilir.

> [!NOTE]
> Arşive yapılan sorgular hedefin sunucusuna değil, archive.org'a gider. Bu yüzden Wayback Machine bir **pasif bilgi toplama** yöntemidir: [Bölüm 1 - Giriş](01_Web_Bilgi_Toplama_Giri%C5%9F.md)

## 2. Kullanım Alanları

| Alan | Açıklama |
|---|---|
| **Araştırma** | Eski haberler, makaleler ve yayınlar hakkında bilgi toplamak |
| **Güvenlik analizi** | Zararlı yazılımların veya phishing sitelerinin geçmişteki hallerini incelemek |
| **Kayıp içerik** | Web siteleri güncellendiğinde veya kapatıldığında eski içeriğe ulaşmak |

Wayback Machine; internetin geçmişini keşfetmek, eski içeriklere erişmek ve web sitelerinin zaman içinde nasıl değiştiğini görmek için eşsiz bir araçtır.

## 3. Kullanım
Bağlantı: [web.archive.org](https://web.archive.org/)

1. Siteye gidince karşımıza bir arama kutusu çıkar. Buraya incelemek istediğimiz sitenin adresi yazılır.
2. Sonuçta yıllara göre bir zaman çizelgesi ve bir takvim gelir. Takvimde işaretli günler, o gün alınmış kopyaları gösterir.
3. Bir güne tıklayınca sayfanın o tarihteki hali açılır. Örneğin The New York Times gazetesinin 30 Haziran tarihli sitesi ve o günün haberleri bu şekilde görülebilir.

> [!TIP]
> Belirli bir tarihe doğrudan gitmek için adres şu biçimde yazılabilir: `https://web.archive.org/web/<YYYYMMDD>/<site>` (ör. `https://web.archive.org/web/20200630/nytimes.com`). Tam o gün kopya yoksa en yakın tarihteki kopya açılır.

## 4. Arşivden Eski Adresleri Toplamak
Wayback Machine yalnızca eski sayfaları görüntülemek için değil, bir sitenin **arşivlenmiş bütün adreslerini listelemek** için de kullanılır. Sitede artık bağlantısı olmayan ama sunucuda **hâlâ duran** sayfalar, **yedek dosyaları** ve **eski API adresleri** bu listede çıkabilir.

Wayback Machine'in **CDX arayüzü** bu listeyi doğrudan verir:

```text
root@workstation:~# curl -s "https://web.archive.org/cdx/search/cdx?url=hedef.com/*&fl=original&collapse=urlkey"
https://hedef.com/
https://hedef.com/hakkimizda
https://hedef.com/eski-panel/login.php
https://hedef.com/yedek/site-2021.zip
https://hedef.com/api/v1/kullanicilar
```

| Parametre | Anlamı |
|---|---|
| `url=hedef.com/*` | Sitenin altındaki **bütün** adresler |
| `fl=original` | Yalnızca **adres** sütunu |
| `collapse=urlkey` | Her adres **bir kez** yazılsın |

Çıkan adresler tek tek denenir. Arşivde kalan bir sayfanın sunucuda **hâlâ çalışıyor** olması sık görülür. Örnek çıktıda özellikle şunlar dikkat çekiyor:
- `/eski-panel/login.php`: Kullanımdan kaldırılmış ama silinmemiş olabilecek bir yönetim paneli
- `/yedek/site-2021.zip`: Sitenin kaynak kodunu ya da veritabanını içerebilecek bir yedek dosyası
- `/api/v1/kullanicilar`: Arayüzde görünmeyen bir API adresi

> [!WARNING]
> CDX sorgusu pasiftir, ama bulunan adresleri hedefte **denemek aktif bilgi toplamadır** ve hedefin loglarında görünür. Yalnızca izinli hedeflerde uygula.

> [!NOTE]
> Arşivden çıkan adresler, sayfa kaynağı ve JS dosyalarından çıkan adreslerle ([Bölüm 3](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md)) birleştirilip [Dizin Tarama](../Dizin_Tarama/00_Dizin_Tarama_Indeks.md) araçlarıyla doğrulanabilir. Wayback Machine'in OSINT tarafı için: [OSINT: Web Uygulamaları ve DNS ile Bilgi Toplama](../OSINT/06_Web_Uygulamalar%C4%B1_ve_DNS_ile_Bilgi_Toplama.md)

```mermaid
flowchart LR
    C["CDX sorgusu<br/>(pasif)"] --> L["Arşivlenmiş adres listesi"]
    L --> F["İlginç adresleri seç<br/>(panel, yedek, API)"]
    F --> D["Hedefte dene<br/>(aktif)"]
    D --> S["Hâlâ çalışan sayfalar"]
```

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 3](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md) · ➡️ [Bölüm 5](05_Google_Dorks.md)
