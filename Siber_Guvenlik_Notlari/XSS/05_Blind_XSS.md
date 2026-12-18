---
title: "Bölüm 5 - Blind XSS"
ana-not: "[[00_XSS_İndeks]]"
tarih: 2026-12-18
aliases:
  - Blind XSS
  - Kör XSS
  - HTTP Header XSS
tags:
  - siber-guvenlik
  - web
  - xss
---

# Bölüm 5 - Blind XSS

> 📚 [İndeks](00_XSS_%C4%B0ndeks.md)

## 1. Blind XSS Nedir?
**Blind XSS**, genellikle web uygulamasının kullanıcı girdisini **doğrudan yansıtmadığı**, ama sunucu tarafında işleyip **sakladığı** durumlarda ortaya çıkan bir XSS türüdür. Zararlı girdi, uygulamanın başka kısımlarında (ör. **yönetici panelleri**, **raporlama araçları** veya diğer backend işlemleri) sonradan görüntülenir. Bir çeşit **Stored XSS** olarak da düşünülebilir ([Bölüm 3](03_Stored_XSS.md)).

1. Saldırgan uygulamaya XSS payload'ı içeren bir girdi gönderir. Bu bir hata mesajı, bir kullanıcı yorumu ya da sisteme **loglanan** herhangi bir bilgi olabilir.
2. Girdi uygulama tarafından alınır ve bir çıktıda kullanılmadan önce **veritabanında** veya benzeri bir ortamda saklanır.
3. Zararlı script, bir **yönetici** veya başka bir kullanıcı bu verileri görüntülediğinde çalışır. Örneğin yönetici kullanıcı yorumlarını incelediğinde veya hata raporlarına baktığında.

Blind XSS genellikle **yönetici gibi yüksek yetkili** kullanıcıların oturumlarını ele geçirmek için kullanılır; çünkü diğer kullanıcıların girdilerini gözden geçiren ya da sistem loglarını inceleyen kişiler genellikle onlardır.

```mermaid
sequenceDiagram
    participant S as Saldırgan
    participant W as Web uygulaması
    participant A as Yönetici paneli
    S->>W: Destek formu / User-Agent içinde payload
    W->>W: Veritabanına / loga kaydet
    Note over S: Saldırgan sonucu göremez ("kör")
    A->>W: Yönetici talepleri / logları açar
    W->>A: Payload'lı veri
    Note over A: Script yöneticinin tarayıcısında çalışır
```

> [!IMPORTANT]
> **Neden "kör"?** Payload saldırganın göremediği bir sayfada (yönetici paneli) ve bilinmeyen bir zamanda (yönetici o sayfayı açtığında) çalışır. Bu yüzden `alert(1)` burada **işe yaramaz**: Kutu yöneticinin ekranında açılır, saldırgan bunu hiç görmez. Blind XSS'te payload, çalıştığında **saldırganın kontrol ettiği bir sunucuya istek gönderen** bir kod olmalıdır; saldırgan payload'ın çalıştığını bu gelen istekten anlar.
>
> Bu "geri arama" (callback / out-of-band) yaklaşımı için kullanılan araçlar: **Burp Collaborator** (Professional, [Burp Suite - Giriş](../Burp_Suite/01_Burp_Suite_Giri%C5%9F.md)) ve XSS Hunter gibi servisler. Aynı mantık SQL injection'da da kullanılır: [Out-of-Band (OAST) SQL Injection](../Web_Hacking/01.5_Out-of-Band_OAST.md)

## 2. Blind XSS ile Karşılaşılabilecek Uygulama Kısımları
Payload'ın gönderilebileceği yerler, genellikle **kullanıcının kontrol ettiği** ve verilerin **başka kullanıcılar veya yöneticiler** tarafından görüntüleneceği alanlardır.

| Alan | Açıklama | Veriyi kim görür? |
|---|---|---|
| **İletişim sayfaları** | Kullanıcıların doldurduğu iletişim formları | Destek ekibi |
| **Yorum alanları** | Blog, haber sitesi veya ürün sayfalarındaki yorumlar | Ziyaretçiler, site yöneticileri (moderasyon) |
| **Kullanıcı profil alanları** | Hakkımda, biyografi gibi kullanıcının kendini tanıttığı alanlar | Diğer kullanıcılar, yöneticiler |
| **Sipariş formları** | Adres, ad soyad gibi sipariş bilgileri | Sipariş işleme, müşteri hizmetleri |
| **Destek talep sistemleri** | Destek talepleri ve sorun raporlama formları | Teknik destek ekibi |
| **Ürün değerlendirmeleri** | E-ticaret sitelerindeki ürün yorumları | Diğer müşteriler, site yöneticileri |
| **Forum mesajları** | Çeşitli konulardaki tartışma mesajları | Forum üyeleri, moderatörler |
| **Anketler ve geri bildirim formları** | Geri bildirim ve anket cevapları | Analiz / raporlama ekibi |

Bu veri giriş noktaları doğrudan kullanıcı girdisine açık olduğundan Blind XSS için uygun alanlardır. Saldırganın enjekte ettiği kod, veriler incelenirken **yönetici veya diğer kullanıcıların** tarayıcısında tetiklenir.

> [!TIP]
> En çok gözden kaçan yerler, kullanıcının "sadece metin" sandığı ama başka bir arayüzde gösterilen alanlardır: sipariş notu, kargo adresi, dosya yükleme sırasında **dosya adı**, kayıt formundaki **ad soyad**. Bunlar çoğu zaman yalnızca yönetici panelinde HTML olarak basılır.

## 3. HTTP Header'larından XSS Saldırıları
**HTTP header'ları**, istek ve yanıtların parçası olarak gönderilen **meta veri** bilgileridir: `User-Agent`, `Referer`, `Cookie` gibi. Uygulama gelen header'ları yeterince doğrulamadan **loglama** gibi işlerde kullanıyorsa, bu header'lar zararlı script taşıyabilir.

Saldırgan örneğin `User-Agent` header'ına zararlı bir script yerleştirir. Uygulama bu header'ı doğrudan log dosyasına yazıyor ve loglar daha sonra bir **web arayüzünde** (hata ayıklama arayüzü, yönetici paneli, ziyaretçi istatistikleri) gösteriliyorsa, script bir yönetici o logları incelediğinde çalışır.

| Header | Ne taşır? | Payload örneği |
|---|---|---|
| **User-Agent** | İstemcinin (tarayıcının) kendini sunucuya tanıttığı metin: tarayıcı tipi, işletim sistemi, sürümler. Sunucular içerik sunumu ve uyumluluk için kullanır | `User-Agent: Mozilla/5.0 <script>alert('XSS')</script>` |
| **Referer** | Kullanıcının isteği **hangi URL'den** gelerek gönderdiği. Analiz, loglama ve güvenlik için kullanılır | `Referer: http://other-site.com <script>alert('XSS')</script>` |
| **X-Forwarded-For** | İsteğin **orijinal IP adresi**. Yük dengeleyiciler ve proxy sunucular tarafından eklenir | `X-Forwarded-For: 198.51.100.15 <script>alert('XSS');</script>` |

Her üçünde de mantık aynıdır: Yönetici paneli bu veriyi **filtrelemeden** gösterirse, header'a yerleştirilen JavaScript kodu çalışır.

> [!NOTE]
> - Header adı HTTP standardında yanlış yazımıyla **`Referer`** (tek "r") olarak geçer; "Referrer" yazılırsa sunucu tanımaz.
> - Kaynak metindeki `X-Forwarded-For : ...` örneğinde iki nokta üst üsteden önce **boşluk** vardı; HTTP'de header adı ile `:` arasında boşluk olmaz, yukarıda düzeltildi.

> [!TIP]
> Bu header'lar tarayıcıdan elle değiştirilemez ama **Burp Repeater**'da istek üzerinde doğrudan düzenlenebilir ([Burp Suite - Repeater](../Burp_Suite/07_Repeater.md)). Uygulamanın "son ziyaretçiler", "giriş geçmişi" veya "IP adresiniz" gibi bir ekranı varsa, header'ların orada nasıl gösterildiği kontrol edilmelidir.

> [!WARNING]
> Blind XSS payload'ları gerçek kişilerin (destek ekibi, yöneticiler) tarayıcılarında çalışır. Yalnızca izinli hedeflerde, kapsamı belirlenmiş testlerde ve kendi lab ortamında uygula.

---
> 📚 [İndeks](00_XSS_%C4%B0ndeks.md) · ⬅️ [Bölüm 4](04_DOM_Based_XSS.md) · ➡️ [Bölüm 6](06_S%C4%B1k_Kullan%C4%B1lan_XSS_Payload_Listesi.md)
