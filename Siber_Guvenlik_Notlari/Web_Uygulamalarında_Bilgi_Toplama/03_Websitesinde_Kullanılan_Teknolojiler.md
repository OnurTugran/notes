---
title: "Bölüm 3 - Websitesinde Kullanılan Teknolojiler"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-11
aliases:
  - Websitesinde Kullanılan Teknolojiler
  - Teknoloji Tespiti
  - Fingerprinting
  - WhatWeb
  - Wappalyzer
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - fingerprinting
---

# Bölüm 3 - Websitesinde Kullanılan Teknolojiler

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Giriş
Web siteleri çeşitli teknolojiler ve araçlar kullanılarak oluşturulur: **sunucu yazılımları**, **programlama dilleri**, **frameworkler**, **veritabanı sistemleri** ve daha fazlası. Bu bölümde bir web sitesinin altında yatan teknolojileri nasıl tespit edebileceğimizi öğreneceğiz.

> [!IMPORTANT]
> Bir web sitesinde kullanılan teknolojilerin tespit edilmesi, **güvenlik açıklarının belirlenmesinde kritik** öneme sahiptir. Sürüm bilindiğinde o sürüme ait bilinen zafiyetler (CVE) aranabilir.

> [!NOTE]
> Bu teknolojilerin web mimarisindeki yeri için: [Frontend ve Backend](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/05_Frontend_ve_Backend.md), [Web Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/08_Web_Sunucusu.md), [Veri Tabanı Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/07_Veri_Taban%C4%B1_Sunucusu.md)

## 2. Kullanılan Araçlar ve Yöntemler

| Yöntem | Araçlar | Açıklama |
|---|---|---|
| **Çevrimiçi araçlar** | [BuiltWith](https://builtwith.com/), [Wappalyzer](https://www.wappalyzer.com/) | Web sitesini analiz eder ve hangi teknolojilerin kullanıldığını hızlıca belirler |
| **Tarayıcı eklentileri** | [Wappalyzer](https://www.wappalyzer.com/), [WhatRuns](https://www.whatruns.com/) | Ziyaret ettiğin sitedeki teknolojiler hakkında anında bilgi verir |
| **Komut satırı araçları** | `curl`, `whatweb` | HTTP başlıklarını sorgular. Başlıklarda sunucu yazılımı, CMS ve bazen programlama dili hakkında ipuçları bulunur |

### 2.1 Wappalyzer Tarayıcı Eklentisi
Eklenti kurulduktan sonra herhangi bir siteyi açıp eklenti simgesine tıklamak yeterlidir. Sitede tespit edilen teknolojiler kategorilere ayrılmış şekilde (web sunucusu, CMS, programlama dili, JavaScript kütüphaneleri, analitik vb.) ve biliniyorsa sürümleriyle listelenir.

## 3. Curl ile HTTP Başlıklarından Bilgi Edinme

```text
root@workstation:~# curl --head https://wordpress.org
HTTP/2 200
server: nginx
date: Thu, 28 Mar 2024 10:44:38 GMT
content-type: text/html; charset=UTF-8
vary: Accept-Encoding
strict-transport-security: max-age=3600
x-olaf: ⛄
link: <https://wordpress.org/wp-json/>; rel="https://api.w.org/"
link: <https://wordpress.org/wp-json/wp/v2/pages/457>; rel="alternate"; type="application/json"
link: <https://w.org/>; rel=shortlink
x-frame-options: SAMEORIGIN
alt-svc: h3=":443"; ma=86400
x-nc: HIT ord 2
```

Yaptığımız HEAD isteği sonucunda wordpress.org sitesinin **nginx** web sunucusunda çalıştığını keşfettik.

`--head` (kısaca `-I`) seçeneği sunucuya bir **HEAD isteği** gönderir. Sunucu sayfanın içeriğini göndermez, yalnızca **yanıt başlıklarını** döndürür; bu yüzden başlıkları hızlıca incelemek için kullanışlıdır.

### 3.1 Bakılacak Başlıklar

| Başlık | Ne söyler? | Örnek |
|---|---|---|
| **Server** | Web sunucusunun yazılımı, bazen de sürümü | `Apache/2.4.41 (Ubuntu)` |
| **X-Powered-By** | Uygulamanın çalıştığı dil ya da framework | `PHP/7.4.3`, `Express` |
| **Set-Cookie** | Sunucunun tarayıcıya kaydettirdiği çerez. Çerezin adı ve değeri bu satırda görünür. Çerez adı kullanılan teknolojiyi ele verebilir ([4.1](#41-çerezler)) | `Set-Cookie: PHPSESSID=8f3k2...; path=/` |
| **X- ile başlayanlar** | Standart dışı, uygulamaya ya da altyapıya özel başlıklar. Geliştiricilerin eklediği bu başlıklar bazen hata ayıklama bilgisi ya da iç sistemlere dair ipucu taşır, tek tek okunmalıdır | Yukarıdaki çıktıda `x-olaf`, `x-nc` |

> [!TIP]
> Aynı bilgiler tarayıcıda da görülebilir: Geliştirici araçlarını (**F12**) açıp **Network** sekmesinde bir isteği seçince yanıt başlıkları, **Application** (Firefox'ta **Storage**) sekmesinde ise site için kaydedilen çerezler listelenir.

> [!NOTE]
> Yukarıdaki çıktıdaki `link: <https://wordpress.org/wp-json/>` satırı da bir ipucu: `wp-json` WordPress REST API'sinin yoludur. Yani başlıklar sunucunun yanında sitenin **WordPress** olduğunu da ele veriyor. HTTP başlıklarının genel yapısı için: [Hypertext Transfer Protocol (HTTP)](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/04_Hypertext_Transfer_Protocol_HTTP.md)

## 4. Yaygın Olarak Kullanılan Teknoloji Tespit Tanımlayıcıları

### 4.1 Çerezler
Web sitelerinde kullanılan teknolojiler tarayıcıda kendilerine özgü çerezler oluşturabilir. Bu çerezlerin isimlerinde kullanılan teknolojinin adı geçiyor olabilir.

| Framework | Cookie |
|---|---|
| Zope | `zope3` |
| CakePHP | `cakephp` |
| Kohana | `kohanasession` |
| Laravel | `laravel_session` |
| phpBB | `phpbb3_` |
| WordPress | `wp-settings` |
| 1C-Bitrix | `BITRIX_` |
| AMPcms | `AMP` |
| Django CMS | `django` |
| DotNetNuke | `DotNetNukeAnonymous` |
| e107 | `e107_tz` |
| EPiServer | `EPiTrace`, `EPiServer` |
| Graffiti CMS | `graffitibot` |
| Hotaru CMS | `hotaru_mobile` |
| ImpressCMS | `ICMSession` |
| Indico | `MAKACSESSION` |
| InstantCMS | `InstantCMS[logdate]` |
| Kentico CMS | `CMSPreferredCulture` |
| MODx | `SN4[12symb]` |
| TYPO3 | `fe_typo_user` |
| Dynamicweb | `Dynamicweb` |
| LEPTON | `lep[some_numeric_value]+sessionid` |
| Wix | `Domain=.wix.com` |
| VIVVO | `VivvoSessionId` |

> [!TIP]
> Dil düzeyinde de çerez ipuçları vardır: `PHPSESSID` → PHP, `JSESSIONID` → Java, `ASP.NET_SessionId` → ASP.NET.

### 4.2 HTML Kaynak Kodu
Kullanılan teknolojiler HTML'e kendilerine özgü etiketler eklenmesini gerektirebilir. Bu etiketlerde teknolojinin adı ve çoğu zaman sürümü geçer.

| Application | Keyword |
|---|---|
| WordPress | `<meta name="generator" content="WordPress 3.9.2" />` |
| phpBB | `<body id="phpbb"` |
| Mediawiki | `<meta name="generator" content="MediaWiki 1.21.9" />` |
| Joomla | `<meta name="generator" content="Joomla! - Open Source Content Management" />` |
| Drupal | `<meta name="Generator" content="Drupal 7 (http://drupal.org)" />` |
| DotNetNuke | `<meta name="generator" content="DNN Platform - http://www.dnnsoftware.com" />` |

### 4.3 Genel İşaretçiler
Sayfa kaynağında ya da altbilgide (footer) şu ifadeler aranabilir:
- `framework name`
- `powered by`
- `built upon`
- `running`

### 4.4 Hata Sayfaları ve Varsayılan Sayfalar
Sunucunun hata sayfaları da bilgi verir. Var olmayan bir adres istendiğinde dönen **404 sayfası**, sunucu ayarlarıyla değiştirilmemişse çoğu zaman web sunucusunun adını ve sürümünü yazar:

```text
root@workstation:~# curl http://10.10.10.5/olmayan-sayfa
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML 2.0//EN">
<html><head>
<title>404 Not Found</title>
</head><body>
<h1>Not Found</h1>
<p>The requested URL was not found on this server.</p>
<hr>
<address>Apache/2.4.41 (Ubuntu) Server at 10.10.10.5 Port 80</address>
</body></html>
```

Son satır, sitenin **Ubuntu** üzerinde **Apache 2.4.41** ile çalıştığını söylüyor. Benzer şekilde:

| Sayfa türü | Ne gösterir? |
|---|---|
| **Varsayılan sayfalar** | "Apache2 Ubuntu Default Page", "Welcome to nginx!" ya da IIS'in karşılama sayfası; sunucunun kurulup yapılandırılmadan bırakıldığını ve hangi yazılımın kullanıldığını gösterir |
| **Uygulama hata sayfaları** | Hata ayıklama modu açık bırakılmış uygulamalar (ör. Laravel'de `APP_DEBUG=true`, Django'da `DEBUG = True`) hata anında framework'ün adını, sürümünü, sunucudaki dosya yollarını ve bazen yapılandırma değerlerini gösterir |

## 5. WhatWeb
**WhatWeb**, Wappalyzer'ın yaptığını **komut satırından** yapan bir teknoloji tespit aracıdır. Sayfanın başlıklarına, çerezlerine, HTML'ine ve bilinen dosyalarına bakarak sunucuyu, programlama dilini, CMS'i, JavaScript kütüphanelerini ve sürümlerini listeler.

```text
root@workstation:~# whatweb http://10.10.10.5
http://10.10.10.5 [200 OK] Apache[2.4.41], Cookies[PHPSESSID], HTTPServer[Ubuntu Linux][Apache/2.4.41 (Ubuntu)], IP[10.10.10.5], JQuery[3.5.1], PHP[7.4.3], Title[Giriş], WordPress[5.8.1], X-Powered-By[PHP/7.4.3]
```

Tek satırlık çıktıda sitenin **Apache 2.4.41**, **PHP 7.4.3** ve **WordPress 5.8.1** kullandığı görülüyor.

| Parametre | Açıklama |
|---|---|
| `-v` | Her bulgunun nereden geldiğini ayrıntılı gösterir |
| `-a 3` | Daha çok istek göndererek daha derin (agresif) tarama yapar |

> [!WARNING]
> `whatweb` ve `curl` hedefe doğrudan istek gönderir, yani **aktif bilgi toplamadır** ve hedefin loglarında görünür. `-a 3` gibi agresif seviyeler çok daha fazla iz bırakır. Yalnızca izinli hedeflerde kullan.

## 6. Sayfa Kaynağını İnceleme
Tarayıcıda görünen sayfa, sunucunun gönderdiği kodun yalnızca bir kısmıdır. Sayfa kaynağı şu yollarla açılır:
- Tarayıcıda **Ctrl+U**
- Adresin başına `view-source:` yazarak (ör. `view-source:http://10.10.10.5`)
- Komut satırında seçeneksiz `curl` ile

Kaynakta özellikle şunlara bakılır:

```html
<!-- TODO: canlıya çıkmadan test hesabını sil (test / Test123) -->
<!-- <a href="/yonetim-eski/">Eski yönetim paneli</a> -->
<form action="/profil" method="post">
  <input type="hidden" name="rol" value="kullanici">
</form>
<script src="/assets/js/app.js"></script>
```

| Ne? | Neden önemli? |
|---|---|
| **HTML yorumları** (`<!-- -->`) | Tarayıcıda görünmezler ama kaynakta durur. Geliştiricilerin unuttuğu notlar, test hesapları, kapatılmış bağlantılar ve eski sayfaların yolları burada kalabilir |
| **Gizli form alanları** (`type="hidden"`) | Kullanıcıya gösterilmeden sunucuya gönderilen değerlerdir. Yukarıdaki `rol` alanı gibi değerler, istek değiştirilerek denenebilecek noktalara işaret eder |
| **JavaScript dosyaları** | Sayfanın yüklediği `.js` dosyaları API adreslerini, arayüzde bağlantısı olmayan sayfaları ve bazen unutulmuş anahtarları içerir. Tek tek açılıp okunmalıdır |

JavaScript dosyasındaki API adreslerini çekmek için:

```text
root@workstation:~# curl -s http://10.10.10.5/assets/js/app.js | grep -oE '"/api/[^"]+"'
"/api/v1/users"
"/api/v1/orders"
"/api/internal/debug"
```

Burada uygulamanın üç API adresi bulundu. `/api/internal/debug` gibi **iç kullanım için bırakılmış** adresler özellikle incelenmeye değer.

> [!NOTE]
> Gizli `rol` alanını değiştirmek **Broken Access Control** örneğidir: [A01 Broken Access Control](../OWASP_Top_10/02_A01_Broken_Access_Control.md). Kaynakta bulunan eski yolları ve API'leri doğrulamak için: [Dizin Tarama](../Dizin_Tarama/00_Dizin_Tarama_Indeks.md). WordPress'e özel kaynak kodu incelemesi için: [WordPress Keşif ve Numaralandırma](../WordPress/02_WordPress_Ke%C5%9Fif_ve_Numaraland%C4%B1rma.md)

```mermaid
flowchart LR
    H["HTTP başlıkları<br/>(curl -I)"] --> T["Teknoloji ve sürüm"]
    C["Çerez adları"] --> T
    K["HTML kaynağı<br/>(meta generator, yorumlar)"] --> T
    E["Hata / varsayılan sayfalar"] --> T
    W["Wappalyzer / WhatWeb"] --> T
    T --> V["Bilinen zafiyet (CVE) araştırması"]
```

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Whois.md) · ➡️ [Bölüm 4](04_%C4%B0nternet_Ar%C5%9Fivi_Wayback_Machine.md)
