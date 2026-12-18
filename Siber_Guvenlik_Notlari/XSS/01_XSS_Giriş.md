---
title: "Bölüm 1 - Giriş"
ana-not: "[[00_XSS_İndeks]]"
tarih: 2026-12-16
aliases:
  - XSS Giriş
  - XSS Nedir
  - XSS Türleri
tags:
  - siber-guvenlik
  - web
  - xss
---

# Bölüm 1 - Giriş

> 📚 [İndeks](00_XSS_%C4%B0ndeks.md)

## 1. Cross-Site Scripting (XSS) Nedir?
**Cross-Site Scripting (XSS)**, web tabanlı uygulamalarda yaygın olarak karşılaşılan bir güvenlik zafiyetidir ve temelde **istemci tarafında kod enjeksiyonu** saldırılarına dayanır. Saldırganlar genellikle kötü niyetli **JavaScript** kodlarını web sayfalarına veya uygulamalara dahil ederek, bu sayfaları ziyaret eden kullanıcıların **tarayıcılarında** bu kodları çalıştırmayı hedefler.

Saldırı, kullanıcıların zararlı kod içeren sayfayı veya uygulamayı ziyaret etmesiyle tetiklenir. Web sayfası ya da uygulama, kullanıcının tarayıcısında kötü amaçlı scriptler çalıştırmak için bir **aracı** olarak işlev görür. XSS zafiyetleri; kullanıcıların girdi sağladığı **forumlar**, **mesaj arayüzleri** ve **yorum alanları** içeren platformlarda sıkça tespit edilir.

> [!NOTE]
> **SQL injection ile farkı:** SQL injection'da enjekte edilen kod **sunucuda** (veritabanında) çalışır ([Web Hacking](../Web_Hacking/00_Web_Hacking_Index.md)). XSS'te ise kod sunucuda değil, sayfayı açan **kurbanın tarayıcısında** çalışır. Hedef sunucu değil, siteyi kullanan diğer kullanıcılardır.

> [!TIP]
> **Neden tehlikeli?** Tarayıcı, bir sitenin sayfasındaki script'e o sitenin **kendi kodu** gibi güvenir (Same-Origin Policy). Saldırganın kodu güvenilir sitenin sayfasının içinden çalıştığı için, kurbanın o sitedeki çerezlerine, verilerine ve yetkilerine erişebilir.

## 2. XSS Saldırılarının Etkileri
XSS saldırıları; oturum çerezlerini ele geçirme, hassas verileri sızdırma, sayfanın içeriğini değiştirme veya uygulamada yetkisiz işlemler yapma gibi ciddi tehditlere yol açabilir.

| Etki | Açıklama |
|---|---|
| **Oturum çerezlerinin ele geçirilmesi** | Çerezler kullanıcının oturum bilgisini saklar ve siteye otomatik giriş için kullanılır. Saldırgan bu çerezlere eriştiğinde kullanıcının hesabına **yetkisiz erişim** sağlayıp onun adına işlem yapabilir |
| **Hassas verilerin sızdırılması** | Zararlı scriptlerle form verileri, kredi kartı bilgileri ve diğer kişisel bilgiler ele geçirilebilir; dolandırıcılık ve kimlik hırsızlığına yol açabilir |
| **Web sayfası içeriğinin değiştirilmesi** | Sayfanın görünümü ve içeriği değiştirilebilir (defacement); sahte veya zararlı içerikle kullanıcılar yanıltılabilir. Kurumsal imaj ve müşteri güveni zarar görür |
| **Yetkisiz işlemler** | Kurbanın yetkileri kötüye kullanılır: kurbanın hesabıyla diğer kullanıcılara zarar verme, **yeni yönetici ekleme**, veri silme veya değiştirme |
| **Sosyal mühendislik** | Güvenilir bir kaynaktan geliyormuş gibi görünen zararlı bağlantı veya mesajlarla kullanıcılar aldatılır (ör. gerçek sitenin içinde sahte giriş formu) |
| **Diğer zafiyetlerin tetiklenmesi** | XSS, uygulamanın genel güvenliğini tehlikeye atar; örneğin **CSRF** (Cross-Site Request Forgery) gibi saldırılar için aracı olabilir |

> [!IMPORTANT]
> Oturum çerezinde **`HttpOnly`** bayrağı varsa JavaScript (`document.cookie`) o çerezi **okuyamaz**; bu, XSS ile çerez çalınmasını engeller. Ama XSS'in diğer etkilerini (kurban adına işlem yapma, sayfayı değiştirme) engellemez. Bir çerezin `HttpOnly` olup olmadığı tarayıcıda F12 → Application → Cookies tablosunda görülür ([Burp Suite - Proxy](../Burp_Suite/05_Proxy.md)).

## 3. XSS Saldırı Türleri
XSS saldırıları üç ana kategoriye ayrılır:

| Tür | Payload nerede durur? | Nasıl tetiklenir? | Kalıcı mı? |
|---|---|---|---|
| **Reflected XSS** (Yansıtılan) | İstekte (genellikle **URL parametresi**) | Kullanıcıdan alınan veri, uygulama tarafından **filtrelenmeden** yanıtta geri yansıtılır; kurban zararlı bağlantıyı açtığında tarayıcıda çalışır | ❌ Kalıcı olmayan |
| **Stored XSS** (Depolanan) | Uygulamanın **veritabanında** (yorum, profil, mesaj) | Zararlı script kaydedilir; içeriği görüntüleyen **her kullanıcının** tarayıcısında çalışır | ✅ Kalıcı |
| **DOM-based XSS** (DOM tabanlı) | Tarayıcı tarafında, sayfanın **kendi JavaScript'inde** | Saldırgan, uygulamanın istemci tarafı scriptlerinin DOM'u güvensiz şekilde değiştirmesini tetikler; payload sunucuya hiç uğramayabilir | Genellikle ❌ |

> [!TIP]
> Stored XSS genellikle **en tehlikelisidir**: Kurbanın bir bağlantıya tıklaması gerekmez, sayfayı açması yeterlidir; yönetici paneli gibi bir sayfada çalışırsa yöneticinin oturumu ele geçirilebilir.

```mermaid
flowchart LR
    subgraph R["Reflected"]
        A1["Saldırgan zararlı link gönderir"] --> A2["Kurban linke tıklar"] --> A3["Sunucu payload'ı yanıta yansıtır"] --> A4["Kurbanın tarayıcısında çalışır"]
    end
    subgraph S["Stored"]
        B1["Saldırgan yorum olarak payload kaydeder"] --> B2["Veritabanında saklanır"] --> B3["Her ziyaretçinin tarayıcısında çalışır"]
    end
```

## 4. Temel Kavramlar

| Kavram | Açıklama |
|---|---|
| **HTML** (HyperText Markup Language) | Web sayfalarını oluşturmak için kullanılan standart işaretleme dili |
| **JavaScript** | Web sayfalarını etkileşimli yapan programlama dili. XSS'te kötü amaçlı scriptlerin yazılması ve çalıştırılmasında merkezi rol oynar |
| **DOM** (Document Object Model) | Tarayıcının HTML belgesini **hiyerarşik bir ağaç** olarak temsil ettiği ve JavaScript ile etkileşim sağlayan programlama arayüzü |
| **Payload** | XSS saldırısında zararlı içeriği taşıyan ve tarayıcıda çalışması amaçlanan kod parçası |
| **CSP** (Content Security Policy) | Sayfanın **hangi kaynaklardan** script yükleyebileceğini sınırlayan güvenlik mekanizması; XSS'i önlemeye yardımcı olur |

**HTML örneği:**

```html
<html>
    <head>
        <title>Home</title>
    </head>
    <body>
        <h1>Hello World!</h1>
    </body>
</html>
```

**JavaScript örneği:**

```javascript
alert('Hello World!');
```

**Payload örneği:**

```html
<script>alert(1)</script>
```

> [!NOTE]
> `alert(1)` zararsızdır; yalnızca bir kutu açar. Testlerde kullanılmasının nedeni, kodun **çalıştığını kanıtlamaktır** (proof of concept). Kutu açıldıysa, aynı yere zararlı bir kod da yerleştirilebilir.

**CSP örneği:**

```http
Content-Security-Policy: script-src 'self' https://apis.example.com
```

Bu kural, yalnızca **aynı kaynaktan** (`'self'`) ve `https://apis.example.com` adresinden script yüklenmesine izin verir; böylece dışarıdan kötü amaçlı script yüklenmesini engeller.

> [!TIP]
> CSP bir HTTP yanıt başlığıdır; bir sitenin CSP'si olup olmadığı `curl -I` ile ya da Burp'te yanıt başlıklarına bakılarak görülür ([Web Bilgi Toplama - HTTP Başlıkları](../Web_Uygulamalar%C4%B1nda_Bilgi_Toplama/03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md)). `'unsafe-inline'` içeren bir CSP, sayfa içine yazılmış `<script>` bloklarına izin verdiği için XSS'e karşı korumayı büyük ölçüde kaybeder.

## 5. XSS Saldırılarında Sık Kullanılan JavaScript Fonksiyon ve Nesneleri

| Fonksiyon / Nesne | Açıklama |
|---|---|
| `alert()` | Kullanıcıya bir mesaj kutusu gösterir |
| `prompt()` | Kullanıcıdan bir değer girmesini ister ve bu değeri döndürür |
| `confirm()` | Kullanıcıya **Tamam / İptal** seçenekli bir onay kutusu gösterir |
| `eval()` | Bir metni JavaScript koduna dönüştürüp çalıştırır; kullanıcı girdisiyle kullanılırsa güvenlik açığına yol açar |
| `fetch()` | Belirtilen URL'ye HTTP isteği gönderir ve bir Promise döndürür |
| `document.cookie` | Tarayıcının (o siteye ait) çerezlerine erişim sağlar |
| `innerHTML` | Bir HTML öğesinin içeriğini değiştirir; içine yazılan metin HTML olarak yorumlanır |
| `setTimeout()` | Belirli bir süre sonra bir işlevi çalıştırır |
| `setInterval()` | Belirli aralıklarla bir işlevi tekrar tekrar çalıştırır |
| `XMLHttpRequest` | Sunucuyla arka planda veri alışverişi yapar |
| `localStorage` | Tarayıcıda kalıcı veri depolar (bazı uygulamalar oturum token'larını burada tutar) |
| `sessionStorage` | Tarayıcının oturum deposuna (sekme kapanınca silinen) erişim sağlar |

> [!NOTE]
> `eval()` ve `innerHTML`, **DOM tabanlı XSS**'in en sık görülen nedenleridir: Sayfanın kendi kodu, URL'den ya da kullanıcıdan aldığı veriyi bu fonksiyonlara verirse saldırganın kodu çalışır. `localStorage`'da tutulan token'lar `HttpOnly` ile korunamaz, XSS ile doğrudan okunabilir.

## 6. XSS Saldırılarında Sık Kullanılan HTML Etiketleri

| Etiket | Açıklama | Payload örneği |
|---|---|---|
| `<script>` | Sayfada JavaScript kodu bulundurur | `<script>alert(1)</script>` |
| `<img>` | Resim ekler | `<img src=x onerror=alert(1)>` (resim yüklenemeyince kod çalışır) |
| `<iframe>` | Başka bir sayfayı mevcut sayfaya gömer | `<iframe src="javascript:alert(1)">` |
| `<a>` | Bağlantı oluşturur | `<a href="javascript:alert(1)">tıkla</a>` |
| `<input>` | Kullanıcıdan veri alır | `<input autofocus onfocus=alert(1)>` |
| `<textarea>` | Çok satırlı metin girişi alır | `<textarea autofocus onfocus=alert(1)>` |
| `<svg>` | Vektörel grafik oluşturur | `<svg onload=alert(1)>` |

> [!TIP]
> Görüldüğü gibi XSS için `<script>` etiketi şart değildir: `onerror`, `onload`, `onfocus` gibi **olay işleyicileri** (event handler) ve `javascript:` adresleri de kod çalıştırır. Bu yüzden yalnızca `<script>` kelimesini engelleyen filtreler kolayca atlatılır.

---
> 📚 [İndeks](00_XSS_%C4%B0ndeks.md) · ➡️ [Bölüm 2](02_Reflected_XSS.md)
