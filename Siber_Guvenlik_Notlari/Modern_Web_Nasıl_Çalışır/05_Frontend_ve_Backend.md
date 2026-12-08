---
title: "Frontend ve Backend"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - Frontend ve Backend
  - İstemci tarafı ve sunucu tarafı
tags:
  - siber-guvenlik
  - web
  - frontend
  - backend
  - html
  - css
  - javascript
  - framework
---

# Frontend ve Backend

> ◀ [Hypertext Transfer Protocol (HTTP)](04_Hypertext_Transfer_Protocol_HTTP.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Application Programming Interface (API)](06_Application_Programming_Interface_API.md) ▶

## 📌 Genel Bakış
**Web geliştirme**, internet üzerindeki sitelerin ve uygulamaların oluşturulması ve yönetilmesi sürecidir. İki ana bileşene ayrılır:

| | Frontend | Backend |
|---|---|---|
| **Diğer adı** | İstemci tarafı (client-side) | Sunucu tarafı (server-side) |
| **Nerede çalışır?** | Kullanıcının tarayıcısında | Sunucuda |
| **Sorumluluk** | Görünüm, his, kullanıcı etkileşimi | Veritabanı, kullanıcı yönetimi, sunucu mantığı |
| **Teknolojiler** | HTML, CSS, JavaScript; React, Angular, Vue.js | Go, Node.js, Python, Ruby, PHP; MySQL, PostgreSQL, MongoDB; Apache, Nginx |

Her iki alan birlikte web sitelerinin **işlevsel** ve **estetik** açıdan nasıl geliştirildiğini belirler.

```mermaid
flowchart LR
    U["👤 Kullanıcı"] --> FE["🎨 Frontend<br/>HTML / CSS / JS<br/>(tarayıcı)"]
    FE -- "HTTP istekleri / API" --> BE["⚙️ Backend<br/>Go / Node.js / Python / PHP<br/>(sunucu)"]
    BE --> DB[("🗄️ Veritabanı<br/>MySQL / PostgreSQL / MongoDB")]
    DB --> BE
    BE -- "Yanıt (HTML / JSON)" --> FE
```

---

## 🎨 Frontend
Kullanıcıların **doğrudan etkileşime girdiği** web sayfasının **görünüm ve hissini** oluşturmaktan sorumludur.

### Temel Teknolojiler

| Teknoloji | Rolü | Ne yapar? |
|---|---|---|
| **HTML** (HyperText Markup Language) | **Yapı / iskelet** | Web'in temel yapı taşı. `<tag>`'ler ile içerik ve yapıyı tanımlar: başlıklar, paragraflar, listeler; resim, video, bağlantı gibi multimedya; **form elementleriyle kullanıcı girdisi** toplama |
| **CSS** (Cascading Style Sheets) | **Görünüm / stil** | HTML yapısına stil ekler; renk, font, aralık, düzen. Tek tek elementlere, belirli bir **ID** veya **sınıfa (class)** sahip elementlere ya da belirli bir **HTML tipindeki** tüm elementlere stil uygulayabilir |
| **JavaScript** | **Davranış / etkileşim** | Sayfayı **dinamik ve interaktif** yapan programlama dili. Kullanıcı etkileşimlerine yanıt verir, veri alışverişi yapar, sayfa içeriğini programla değiştirir |

> [!TIP]
> **Benzetme**
> HTML = binanın iskeleti, CSS = boyası ve dekorasyonu, JavaScript = elektrik tesisatı ve asansörü.

### Örnek: Üç Dosya Birlikte
- **HTML** sayfa yapısını ve içeriğini tanımlar.
- `<link>` etiketi ile **CSS** dosyası bağlanır → sayfanın stili belirlenir.
- `<script>` etiketi ile **JavaScript** dosyası bağlanır → butona tıklama işlevi eklenir.
- Kullanıcı **"Show Message"** butonuna tıklayınca JS, `<p id="message">` elementinin içeriğini **"Welcome!"** yapar.

**index.html**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Home</title>
    <link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>

<h1>Hello World!</h1>
<button id="showMessage">Show Message</button>
<p id="message"></p>

<script src="script.js"></script>
</body>
</html>
```

**style.css**
```css
body {
    font-family: Arial, sans-serif;
    margin: 20px;
    padding: 20px;
    background-color: #f0f0f0;
}

h1 {
    color: #333;
}

#message {
    color: green;
    margin-top: 20px;
}
```

**script.js**
```javascript
document.getElementById("showMessage").onclick = function() {
    document.getElementById("message").innerHTML = "Welcome!";
};
```

> [!WARNING]
> **Güvenlik açısından: `innerHTML`**
> Buradaki metin sabit olduğu için sorun yok. Ama `innerHTML`'e **kullanıcıdan gelen veri** yazılırsa, tarayıcı onu HTML olarak yorumlar ve **DOM tabanlı XSS** oluşur (ör. `<img src=x onerror=alert(1)>`). Düz metin için `textContent` kullanmak güvenlidir.

### Frontend Framework ve Kütüphaneleri
Geliştiriciler süreci hızlandırmak ve gelişmiş özellikler eklemek için JavaScript framework/kütüphaneleri kullanır:

| Ad | Geliştiren | Türü | Öne çıkan özellik |
|---|---|---|---|
| **React** | Facebook (Meta) | Kütüphane | Kullanıcı arayüzleri; **SPA** (Tek Sayfa Uygulaması) için popüler; **yeniden kullanılabilir komponentler** |
| **Angular** | Google | Framework | Dinamik web uygulamaları; **MVC** mimarisi; **geniş çaplı** uygulamalar için yapı |
| **Vue.js** | — | Framework | **Hafif ve esnek**; küçük-orta projeler; kolay öğrenilir, detaylı dokümantasyon |

> [!NOTE]
> MVC mimarisi aslında eski **AngularJS** (1.x) için tipiktir; günümüz Angular'ı (2+) **komponent tabanlı** bir mimari kullanır.

---

## ⚙️ Backend
Web sitesinin **"arka planında"** çalışan bölümdür: **veritabanı işlemleri**, **kullanıcı yönetimi**, **sunucu mantığı**.

**İşleyiş:** Kullanıcı isteğini alır → gerekli işlemleri yapar (veritabanı sorgusu, hesaplama vb.) → sonucu frontend'e gönderir.

### Temel Teknolojiler

| Katman | Örnekler | Görev |
|---|---|---|
| **Sunucu dilleri** | Go, Node.js, Python, Ruby, PHP (+ frameworkleri) | İş mantığını çalıştırır |
| **Veritabanı yönetim sistemleri** | MySQL, PostgreSQL, MongoDB | Verileri saklar ve yönetir |
| **Sunucu altyapısı** | Apache, Nginx | İstemcilerden gelen isteklere yanıt verir |

### Backend Dilleri ve Frameworkler

#### 🐹 Go (Golang)
- **Google** tarafından geliştirildi; **açık kaynak**, **statik tipli**, **derlenen** ve **eşzamanlılık (concurrency)** destekleyen bir dil.
- **İdeal kullanım:** Yüksek performanslı ve ölçeklenebilir web uygulamaları, **mikroservisler**, veri işleme.
- **Hedef:** Basit, hızlı ve güvenilir yazılım.

| Go aracı | Açıklama |
|---|---|
| **net/http** (standart kütüphane) | HTTP sunucu ve istemcileri oluşturmak için güçlü araçlar; ek framework olmadan doğrudan kullanılabilir |
| **Fiber** | **Express.js'ten esinlenmiş** minimalist framework; yüksek performans, düşük bellek, tanıdık ve kolay API |
| **Echo** | Yüksek performanslı, minimalist; **RESTful API**'leri hızlı ve kolay geliştirmeye uygun |

**Fiber ile basit bir sunucu:** Kök dizine (`/`) gelen **GET** isteğine `Hello World!` ile yanıt verir.

```go
package main

import "github.com/gofiber/fiber/v2"

func main() {
    app := fiber.New()

    app.Get("/", func(c *fiber.Ctx) error {
        return c.SendString("Hello World!")
    })

    app.Listen(":3000")
}
```

> Çalıştırınca `http://localhost:3000` adresine yapılan `GET /` isteği `200 OK` + `Hello World!` döner. Bkz. [[04_Hypertext_Transfer_Protocol_HTTP|HTTP istek/yanıt yapısı]].

#### 🟩 Node.js
- **JavaScript'i sunucu tarafında** çalıştırır → normalde yalnızca tarayıcıda çalışan JS backend'de de kullanılabilir.
- **Olay tabanlı (event-driven)**, **non-blocking (engelsiz) I/O** modeli sayesinde hafif ve verimlidir.

#### 🐍 Python ve Django / Flask
- **Python:** Okunabilirliği ve esnekliğiyle popüler; web geliştirme, veri bilimi, yapay zeka gibi birçok alanda kullanılır.
- **Django:** **Büyük ölçekli** uygulamalar için yüksek seviyeli framework; güçlü ve hızlı geliştirme.
- **Flask:** **Minimalist**, hafif framework; küçük ve orta ölçekli projeler için uygun.

#### 💎 Ruby on Rails
- **Ruby** diliyle web uygulamaları geliştirmek için tasarlanmış framework.
- İki temel prensip:
  - **Convention over Configuration** (Yapılandırma yerine geleneklere/kurallara uyma)
  - **Don't Repeat Yourself — DRY** (Kendini tekrar etme)
- Kod tekrarını azaltır, geliştirmeyi hızlandırır.

#### 🐘 PHP ve Laravel
- **PHP:** Dinamik web içeriği oluşturmak için yaygın kullanılan **server-side scripting** dili. **WordPress** gibi popüler CMS'lerin temelidir. Bkz. [[00_WordPress_İndeks|WordPress Pentest]].
- **Laravel:** PHP için modern, hızlı ve güvenli framework; **MVC** mimarisiyle çalışır.

| Dil | Framework(ler) | Öne çıkan |
|---|---|---|
| Go | net/http, Fiber, Echo | Performans, concurrency, mikroservis |
| JavaScript | Node.js (çalışma ortamı) | Non-blocking I/O, tek dil (frontend + backend) |
| Python | Django, Flask | Okunabilirlik; büyük (Django) / hafif (Flask) |
| Ruby | Ruby on Rails | Convention over Configuration, DRY |
| PHP | Laravel | Yaygınlık (WordPress), MVC |

> [!TIP]
> **Pentest notu**
> Backend teknolojisini tanımak saldırı yüzeyini daraltır: `Server` / `X-Powered-By` başlıkları, çerez adları (`PHPSESSID` → PHP, `connect.sid` → Node/Express, `csrftoken` / `sessionid` → Django, `laravel_session` → Laravel) ve hata sayfaları kullanılan dil ve framework'ü ele verir.

---

## 🔄 Web Geliştirme Süreci
Web geliştirme, teknolojik yeniliklere ve kullanıcı ihtiyaçlarına hızla uyum sağlayan **dinamik** bir alandır. Frontend ve backend birlikte çalışır.

| Aşama | Açıklama |
|---|---|
| **1. Tasarım ve Planlama** | Proje **kullanıcı deneyimi (UX)** ve **kullanıcı arayüzü (UI)** optimize edilecek şekilde tasarlanır; frontend ve backend ekipleri birlikte çalışır. |
| **2. Geliştirme** | İki taraf uygulamayı hayata geçirir. Aralarındaki veri alışverişi genellikle **HTTP istekleri** ve **API'ler** (Uygulama Programlama Arayüzleri) üzerinden olur. |
| **3. Test ve Dağıtım** | Uygulama **hatalar ve güvenlik açıkları** için test edilir, ardından sunuculara veya **bulut** hizmetlerine dağıtılır. |

```mermaid
flowchart LR
    A["🗺️ Tasarım ve Planlama<br/>UX / UI"] --> B["💻 Geliştirme<br/>Frontend ⇄ API ⇄ Backend"]
    B --> C["🧪 Test<br/>hata + güvenlik açığı"]
    C --> D["🚀 Dağıtım<br/>sunucu / bulut"]
```
