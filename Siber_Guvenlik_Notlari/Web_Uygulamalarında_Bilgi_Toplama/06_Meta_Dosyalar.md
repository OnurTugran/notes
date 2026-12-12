---
title: "Bölüm 6 - Meta Dosyalar"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-11
aliases:
  - Meta Dosyalar
  - robots.txt
  - sitemap.xml
  - security.txt
  - humans.txt
  - Meta Etiketler
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
---

# Bölüm 6 - Meta Dosyalar

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Giriş
İnternetin büyümesiyle birlikte web siteleri daha karmaşık hale geldi ve bu durum güvenliklerinin sağlanması için sürekli bir çaba gerektiriyor. Web siteleri, farklı amaçlarla ziyaret eden **botlar**, **arama motorları** ve **kullanıcılar** için çeşitli **meta dosyaları** içerir. Bu bölümde, web siteleri hakkında bilgi toplamak için bu dosyaların nasıl inceleneceğini ele alacağız.

| Dosya / etiket | Konum | Kimin için? | Bilgi toplamada ne verir? |
|---|---|---|---|
| `robots.txt` | `/robots.txt` | Botlar, arama motorları | Gizlenmek istenen yollar, site haritası adresi |
| Meta etiketler | HTML `<head>` | Arama motorları, sosyal ağlar | Teknolojiler, ek yollar, hesap adları |
| `sitemap.xml` | `/sitemap.xml` | Arama motorları | Sitenin yapısı, derinde kalmış sayfalar |
| `security.txt` | `/.well-known/security.txt` | Güvenlik araştırmacıları | İletişim, bug bounty, güvenlik politikası |
| `humans.txt` | `/humans.txt` | İnsanlar | Ekip üyeleri, roller, kullanılan teknolojiler |

## 2. robots.txt
İnternetteki web sitelerini tarayan botlar, arama motorları ve diğer otomatik işlemler, site içeriğine nasıl erişecekleri ve hangi bölümlerden kaçınacakları konusunda yönlendirmeye ihtiyaç duyar. Bu yönlendirmeler genellikle **robots.txt** dosyası ile sağlanır. Dosya sitenin **kök dizininde** yer alır ve botların siteyi nasıl tarayacağını belirleyen kurallar içerir.

### 2.1 Dosyanın Yapısı
robots.txt dosyası genellikle üç ana direktifle yapılandırılır:

| Direktif | Açıklama | Örnek |
|---|---|---|
| **User-agent** | Kuralın hangi bot veya crawler için geçerli olduğunu belirtir | `User-agent: Googlebot` yalnızca Google'ın botu için, `User-agent: *` tüm botlar için |
| **Disallow** | Botların erişiminin yasaklandığı içerik veya dizinleri belirtir | `Disallow: /private` → `/private` dizinine erişimi engeller |
| **Allow** | Disallow ile yasaklanmış bir yolda belirli bir içeriğe izin verir | `Disallow: /folder` + `Allow: /folder/index.html` → klasör yasak, yalnızca `index.html` serbest |

### 2.2 Dosyanın Kullanımı
robots.txt, site sahipleri tarafından sitelerinin nasıl taranacağını kontrol etmek için kullanılır.

> [!IMPORTANT]
> robots.txt'deki direktifler **zorlayıcı değildir**. Bu bir erişim kontrolü değil, botlara yapılan bir **ricadır**; bazı botlar bu kuralları görmezden gelebilir. `Disallow` edilen bir yol herkes tarafından açılabilir.

### 2.3 Dosyayı İnceleme
robots.txt'yi incelemek, bir sitenin **hangi bölümlerinin var olduğunu** görmek açısından önemlidir. Geliştiriciler burada yanlışlıkla **yönetim panelinin yolunu** belirtmiş olabilir. Örneğin `Disallow: /adminpanel` gibi bir kayıt, siber güvenlik uzmanlarına site hakkında değerli bilgi sağlar.

Dosya kök dizinde, doğrudan erişilebilir formattadır. `curl`, `wget` veya bir web tarayıcısıyla açılabilir.

> [!NOTE]
> Seçeneksiz yazılan `curl <adres>` komutu adrese bir **GET isteği** gönderir ve yanıtın gövdesini, yani dosyanın içeriğini ekrana yazar. `--head` ise yalnızca başlıkları getirdiği için dosyanın içeriğini göstermez ([Bölüm 3](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md)). Dosyaları okumak için `curl` seçeneksiz kullanılır.

```text
root@workstation:~# curl https://www.youtube.com/robots.txt
# robots.txt file for YouTube
# Created in the distant future (the year 2000) after
# the robotic uprising of the mid 90's which wiped out all humans.

User-agent: Mediapartners-Google*
Disallow:

User-agent: *
Disallow: /comment
Disallow: /feeds/videos.xml
Disallow: /get_video
Disallow: /get_video_info
Disallow: /get_midroll_info
Disallow: /live_chat
Disallow: /login
Disallow: /qr
Disallow: /results
Disallow: /signup
Disallow: /t/terms
Disallow: /timedtext_video
Disallow: /verify_age
Disallow: /watch_ajax
Disallow: /watch_fragments_ajax
Disallow: /watch_popup
Disallow: /watch_queue_ajax

Sitemap: https://www.youtube.com/sitemaps/sitemap.xml
Sitemap: https://www.youtube.com/product/sitemap.xml
```

Çıktıdan okunanlar:
- `User-agent: Mediapartners-Google*` + boş `Disallow:` → Google'ın reklam botuna **her yer serbest**.
- `User-agent: *` → diğer tüm botlara `/login`, `/signup`, `/live_chat` gibi yollar yasak. Bu liste aynı zamanda sitenin bu yolları **kullandığını** da gösterir.
- `Sitemap:` satırları → site haritalarının adresi ([4. Site Haritası](#4-site-haritası)).

## 3. Meta Etiketler
Web sayfaları, içerdikleri bilgileri daha iyi anlatmak ve organize etmek için çeşitli **meta etiketler** kullanır. Bu etiketler genellikle HTML belgesinin `<head>` bölümünde bulunur ve sayfanın arama motorları ve diğer web hizmetleri tarafından nasıl anlaşılacağını yönlendirir.

### 3.1 Robots Meta Etiketi
Robots meta etiketi, belirli bir sayfanın arama motorları tarafından nasıl **indeksleneceği** veya **takip edileceği** konusunda yönerge verir. Sayfada `<meta name="robots" ...>` girişi yoksa **Robots Exclusion Protocol** varsayılan olarak `INDEX,FOLLOW` kabul eder: arama motorları sayfayı indeksleyebilir ve sayfadaki linkleri takip edebilir. Bu davranış iki değerle değiştirilebilir:

| Değer | Etkisi |
|---|---|
| `NOINDEX` | Sayfanın arama motorları tarafından indekslenmesini engeller |
| `NOFOLLOW` | Sayfadaki linklerin takip edilmesini engeller |

```html
<meta name="robots" content="noindex, nofollow">
```

> [!TIP]
> robots.txt **site düzeyinde**, robots meta etiketi **sayfa düzeyinde** çalışır. `noindex` konmuş bir sayfa, site sahibinin arama sonuçlarında görünmesini istemediği bir sayfadır; bu da onu incelemeye değer kılar.

### 3.2 Çeşitli Meta Bilgi Etiketleri
Organizasyonlar; teknolojiyi desteklemek, sosyal ağ ön izlemeleri sağlamak, arama motoru indekslemesi yapmak ve daha birçok amaç için sayfalarına bilgilendirici meta etiketler yerleştirir. Bu etiketler, testçilere **kullanılan teknolojileri**, **keşfedilecek ek yolları** ve işlevleri belirlemek için değerli bilgiler sunabilir.

| Etiket | Açıklama |
|---|---|
| `og:title`, `og:description` | Sosyal ağlarda sayfanın nasıl görüneceğini belirleyen başlık ve açıklama |
| `og:image` | Sayfa linki paylaşıldığında gösterilecek resim |
| `twitter:card`, `twitter:image`, `twitter:creator` | Twitter'da paylaşıldığında sayfanın nasıl görüneceği. `twitter:creator` bir **hesap adı** verir |
| `apple-mobile-web-app-title`, `msapplication-TileColor` | Mobil cihazlarda ve Windows'ta siteye özel uygulama kısayolları |

Bu etiketler sayfanın içeriği ve sosyal medyadaki görünümü üzerinde etkilidir; sayfanın tanıtımı ve erişilebilirliği açısından da önemli rol oynar.

> [!NOTE]
> Teknolojiyi doğrudan ele veren `<meta name="generator" ...>` etiketi için: [Bölüm 3 - HTML Kaynak Kodu](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md)

## 4. Site Haritası
Sızma testi sürecinde hedef sistemin kapsamlı bir şekilde analiz edilmesi kritik öneme sahiptir. Bu aşamada **site haritasının** incelenmesi, hedef sistemin yapısını ve potansiyel zayıf noktalarını belirlemek için değerli bilgiler sağlar.

Site haritası, site sahibinin **arama motorlarına bildirmek istediği** sayfaların adreslerini listeler; sitedeki her sayfayı içermek zorunda değildir. Yine de uygulamanın genel yapısını anlamak için önemli bir başlangıç noktasıdır. Özellikle geniş ve karmaşık uygulamalarda **derinde veya gizli kalmış** bölümlere ulaşmayı sağlayabilir.

Hedef sitenin `sitemap.xml` dosyası genellikle kök dizinde bulunur ve doğrudan erişilebilir durumdadır. `wget` veya `curl` ile kolayca incelenebilir.

```text
root@workstation:~# curl https://www.google.com/sitemap.xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.google.com/schemas/sitemap/0.84">
  <sitemap>
    <loc>https://www.google.com/gmail/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/forms/sitemaps.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/slides/sitemaps.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/sheets/sitemaps.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/drive/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/docs/sitemaps.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/get/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/travel/flights/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/admob/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/business/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/services/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/partners/about/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/adwords/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/search/about/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/adsense/start/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/retail/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/sitemap_search.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/webmasters/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/chromebook/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/chrome/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/calendar/about/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/photos/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/nonprofits/sitemap.xml</loc>
  </sitemap>
  <sitemap>
    <loc>https://www.google.com/finance/sitemap.xml</loc>
  </sitemap>
</sitemapindex>
```

> [!TIP]
> Bu çıktı bir `<sitemapindex>`, yani **site haritalarının listesi**. Her `<loc>` başka bir site haritasını gösterir. Asıl sayfa adresleri bu alt haritalarda (`<urlset>` içindeki `<loc>` etiketlerinde) bulunur. Adresleri tek listede toplamak için:
> ```text
> curl -s https://hedef.com/sitemap.xml | grep -oE '<loc>[^<]+</loc>' | sed -E 's#</?loc>##g'
> ```

## 5. security.txt
**security.txt**, hedef sistemlerin **güvenlik politikalarını** ve **iletişim detaylarını** tanımlayan bir dosya formatıdır. IETF tarafından **RFC 9116** olarak belirlenen bu format, güvenlik açıklarının ifşa edilmesine (vulnerability disclosure) yardımcı olur.

Test senaryolarında security.txt şu sebeplerle ilgi çekicidir:
- Daha fazla kaynak ve yol keşfetme
- Açık kaynak istihbaratı toplama
- Bug bounty bilgilerini bulma
- Sosyal mühendislik

Dosyanın standart yeri `/.well-known/security.txt`'dir (RFC 9116); bazı siteler eski alışkanlıkla kök dizinde de tutar:

```text
https://example.com/security.txt
https://example.com/.well-known/security.txt
```

Bu dosyanın incelenmesi, hedef organizasyonun güvenlik politikaları ve iletişim yolları hakkında önemli bilgiler sunar. Ayrıca güvenlikle ilgili bir sorunun **nasıl raporlanacağına** dair yönergeler içerebilir.

GitHub örneği:

```text
root@workstation:~# curl https://github.com/.well-known/security.txt
Contact: https://hackerone.com/github
Acknowledgments: https://hackerone.com/github/hacktivity
Preferred-Languages: en
Canonical: https://github.com/.well-known/security.txt
Policy: https://bounty.github.com
Hiring: https://github.careers
Expires: 2024-04-27T13:11:03z
```

| Alan | Anlamı | Örnekteki değer |
|---|---|---|
| `Contact` | Güvenlik bildirimlerinin gönderileceği yer (zorunlu) | HackerOne programı |
| `Acknowledgments` | Açık bildirenlere teşekkür sayfası | HackerOne hacktivity |
| `Preferred-Languages` | Tercih edilen bildirim dili | İngilizce |
| `Canonical` | Dosyanın resmi adresi | `/.well-known/security.txt` |
| `Policy` | Açık bildirme / bug bounty politikası | bounty.github.com |
| `Hiring` | Güvenlik ekibine iş ilanları | github.careers |
| `Expires` | Dosyanın geçerlilik sonu (zorunlu) | 2024-04-27 |

Bu örnek, güvenlikle ilgili bildirimler için kullanılabilecek iletişim bilgilerini ve güvenlik politikalarını içeriyor.

Security.txt analizi; hedef organizasyonla iletişime geçme, güvenlik açıklarını **etik bir şekilde raporlama** ve potansiyel zayıf noktaları değerlendirme sürecinde kritik öneme sahip olabilir.

> [!TIP]
> `Policy` adresindeki bug bounty programı **kapsamı** (hangi alan adları, hangi zafiyet türleri test edilebilir) tanımlar. Bir hedefte test yapmadan önce okunması gereken ilk belge budur.

## 6. humans.txt
Hedef sistemlerin analizinde genellikle teknik konfigürasyonlar ve güvenlik açıkları üzerinde durulsa da, hedef organizasyonun **insan unsurunu** anlamak da önem taşır. **humans.txt** dosyası bu bağlamda benzersiz bir fırsat sunar: Bir web sitesinin arkasındaki insanları tanıtma girişimidir ve siteyi oluşturan kişiler hakkında bilgi içerir. Kariyer veya iş yollarıyla ilgili bilgiler de barındırabilir.

humans.txt; ekip üyelerinin **rolleri**, **uzmanlık alanları** ve katkıda bulundukları **projeler** gibi bilgiler sağlayabilir. Bu tür bilgiler **sosyal mühendislik** saldırıları gibi ofansif tekniklerin planlanmasında kullanılabilir.

```text
root@workstation:~# curl https://www.google.com/humans.txt
Google is built by a large team of engineers, designers, researchers, robots, and others in many different sites across the globe. It is updated continuously, and built with more tools and technologies than we can shake a stick at. If you'd like to help us out, see careers.google.com.
```

Bu örnek, Google'ın global bir ekip tarafından oluşturulduğunu ve sürekli güncellendiğini belirtiyor. Ayrıca katkıda bulunmak isteyenleri bir kariyer sitesine yönlendiriyor.

humans.txt, sızma testi ve ofansif siber güvenlik faaliyetleri sırasında değerlendirilmesi gereken bir kaynaktır. Hedef organizasyonun insan unsurunu ve kullanılan teknolojileri daha iyi anlamak için fırsatlar sunar.

## 7. Hepsini Birden Kontrol Etme
Meta dosyaların hangilerinin var olduğunu tek komutla görmek için:

```text
for f in robots.txt sitemap.xml humans.txt security.txt .well-known/security.txt; do
  echo "$f -> $(curl -s -o /dev/null -w '%{http_code}' https://hedef.com/$f)"
done
```

`200` dönen dosyalar mevcuttur ve seçeneksiz `curl` ile okunabilir.

> [!WARNING]
> Bu dosyalar herkese açık olsa da istekler hedefin sunucusuna gider; bu **aktif bilgi toplamadır** ve loglarda görünür. Yalnızca izinli hedeflerde uygula.

> [!NOTE]
> robots.txt ve site haritasından çıkan yollar; arşivden ([Bölüm 4](04_%C4%B0nternet_Ar%C5%9Fivi_Wayback_Machine.md)) ve JS dosyalarından ([Bölüm 3](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md)) çıkan adreslerle birleştirilip [Dizin Tarama](../Dizin_Tarama/00_Dizin_Tarama_Indeks.md) ile doğrulanabilir. robots.txt'nin OSINT tarafı için: [OSINT: Web Uygulamaları ve DNS ile Bilgi Toplama](../OSINT/06_Web_Uygulamalar%C4%B1_ve_DNS_ile_Bilgi_Toplama.md)

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 5](05_Google_Dorks.md) · ➡️ [Bölüm 7](07_DNS_Enumeration.md)
