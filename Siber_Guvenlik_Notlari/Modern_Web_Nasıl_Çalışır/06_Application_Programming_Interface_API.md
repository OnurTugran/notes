---
title: "Application Programming Interface (API)"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - API
  - Application Programming Interface
  - Uygulama Programlama Arayüzü
tags:
  - siber-guvenlik
  - web
  - api
  - rest
  - soap
  - graphql
  - websocket
---

# Application Programming Interface (API)

> ◀ [Frontend ve Backend](05_Frontend_ve_Backend.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Veri Tabanı Sunucusu](07_Veri_Taban%C4%B1_Sunucusu.md) ▶

## 📌 API Nedir?
**API (Application Programming Interface)**, yazılımlar arasında **iletişim kurmak** için kullanılan bir arayüzdür.

- Farklı yazılım bileşenlerinin birbiriyle etkileşebilmesi için **standart protokoller ve araçlar** sağlar.
- **Backend geliştirmede** genellikle **frontend ile sunucu arasındaki köprü** görevi görür: veritabanı işlemleri, kullanıcı yönetimi ve diğer sunucu tarafı görevler.

> [!TIP]
> **Benzetme**
> API = restorandaki **garson**. Müşteri (frontend) mutfağa (backend/veritabanı) doğrudan girmez; siparişi menüdeki kurallara (API sözleşmesi) göre garsona verir, garson sonucu getirir.

```mermaid
flowchart LR
    FE["🎨 Frontend / Mobil uygulama /<br/>başka bir servis"] -- "İstek (HTTP + JSON/XML)" --> API["🔌 API uç noktası<br/>api.example.com"]
    API --> BE["⚙️ Backend mantığı"]
    BE --> DB[("🗄️ Veritabanı")]
    DB --> BE --> API
    API -- "Yanıt" --> FE
```

---

## 🧩 API Çeşitleri

| Tür | Temeli | Veri formatı | Öne çıkan | Tipik kullanım |
|---|---|---|---|---|
| **REST** | HTTP, kaynak tabanlı | JSON / XML | CRUD, basitlik | Web ve mobil API'lerin çoğu |
| **SOAP** | HTTP + XML protokolü | XML | Güvenlik, işlem yönetimi | Kurumsal uygulamalar |
| **GraphQL** | Sorgulama dili, tek uç nokta | JSON | İstenen veriyi tek istekte alma | Karmaşık, ilişkili veriler |
| **WebSocket** | Kalıcı, iki yönlü bağlantı | Serbest (metin/ikili) | Düşük gecikme, gerçek zamanlı | Sohbet, canlı bildirim, oyun |

### 🌐 REST (Representational State Transfer)
- Web üzerindeki sistemler arasında iletişim için bir **API tasarım modelidir**.
- **HTTP** protokolü üzerinde çalışır; **kaynak tabanlı** (resource-based) bir yaklaşım sunar.
- **CRUD** işlemlerini destekler ve genellikle **JSON** veya **XML** ile veri alışverişi yapar.

| CRUD | Anlamı | HTTP methodu | Örnek |
|---|---|---|---|
| **C**reate | Oluştur | `POST` | `POST /users` |
| **R**ead | Oku | `GET` | `GET /users/123` |
| **U**pdate | Güncelle | `PUT` / `PATCH` | `PUT /users/123` |
| **D**elete | Sil | `DELETE` | `DELETE /users/123` |

**Örnek:** ID değeri `123` olan kullanıcının bilgilerini getirir.

```http
GET /users/123 HTTP/1.1
Host: api.example.com
```

**Uç nokta:** `https://api.example.com/users/123`

> [!WARNING]
> **Pentest notu: IDOR / BOLA**
> URL'deki `123` gibi tahmin edilebilir ID'ler, sunucu yetki kontrolü yapmıyorsa `124`, `125`... ile **başka kullanıcıların verilerine** erişilmesine yol açar. Bu, **OWASP API Security Top 10**'un 1 numaralı riskidir (**Broken Object Level Authorization**).

### 🧼 SOAP (Simple Object Access Protocol)
- **HTTP ve XML tabanlı** bir protokolle ağ üzerindeki **nesneler arasında** iletişim kurmak için tasarlanmıştır.
- **Güvenlik** ve **işlem (transaction) yönetimi** gibi özellikler sunar.
- Genellikle **kurumsal** uygulamalarda tercih edilir.

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ser="http://example.com/service">
   <soapenv:Header/>
   <soapenv:Body>
      <ser:GetUser>
         <userId>123</userId>
      </ser:GetUser>
   </soapenv:Body>
</soapenv:Envelope>
```

**Uç nokta:** `https://api.example.com/soap`

- **Envelope:** Mesajın tamamını saran zarf.
- **Header:** Kimlik doğrulama gibi ek bilgiler (örnekte boş).
- **Body:** Asıl çağrı → `GetUser` işlemi, `userId = 123`.

> [!TIP]
> **Pentest notu**
> SOAP servisleri XML işlediği için **XXE (XML External Entity)** saldırılarına açık olabilir. Servisin işlemlerini tanımlayan **WSDL** dosyası çoğu zaman `?wsdl` ile okunabilir (ör. `https://api.example.com/soap?wsdl`).

### 🔷 GraphQL
- **Facebook** tarafından geliştirilmiş bir **sorgulama dili** ve API tasarımı.
- Kullanıcı **istediği verileri tek bir istekte** alabilir.
- Veri alışverişini daha verimli yapar; **aşırı (over-fetching)** ve **eksik (under-fetching)** veri çekme sorunlarını azaltır.

```graphql
query {
  user(id: "123") {
    name
    email
  }
}
```

**Uç nokta:** `https://api.example.com/graphql`

> Bu sorgu yalnızca `name` ve `email` alanlarını döndürür. REST'te aynı iş için `/users/123` kullanıcının **tüm** alanlarını dönebilir (over-fetching) ya da ilişkili veriler için **ek istekler** gerekebilir (under-fetching).

| | REST | GraphQL |
|---|---|---|
| Uç nokta sayısı | Kaynak başına bir tane (`/users`, `/posts`...) | Genellikle **tek** (`/graphql`) |
| Dönen veri | Sunucu belirler | **İstemci** belirler |
| Over/under-fetching | Sık görülür | Azalır |

> [!TIP]
> **Pentest notu**
> GraphQL'de **introspection** açık bırakılmışsa tüm şema (tipler, alanlar, gizli mutation'lar) sorgulanabilir: `{ __schema { types { name } } }`. Ayrıca iç içe derin sorgularla **DoS** riski vardır.

### 🔁 WebSocket
- İstemci ile sunucu arasında **iki yönlü (full-duplex)**, **sürekli** bir bağlantı sağlayan protokoldür.
- HTTP'nin istek-yanıt (aç-kapa) modeline göre **daha düşük gecikme** sunar → **gerçek zamanlı** uygulamalar için ideal.
- Bağlantı bir HTTP isteğiyle başlar ve `101 Switching Protocols` yanıtıyla WebSocket'e geçer. Bkz. [[04_Hypertext_Transfer_Protocol_HTTP|HTTP durum kodları]].

```javascript
const socket = new WebSocket('ws://api.example.com/socket');

socket.onopen = function(event) {
    console.log('WebSocket connection successful.');

    socket.send('Hello server!');
};

socket.onmessage = function(event) {
    console.log('Message from the server: ', event.data);
};

socket.onclose = function(event) {
    console.log('WebSocket connection closed.');
};

socket.onerror = function(error) {
    console.error('WebSocket error: ', error);
};
```

**Uç nokta:** `ws://api.example.com/socket`

| Olay | Ne zaman tetiklenir? |
|---|---|
| `onopen` | Bağlantı kurulduğunda → sunucuya `Hello server!` gönderilir |
| `onmessage` | Sunucudan mesaj geldiğinde |
| `onclose` | Bağlantı kapandığında |
| `onerror` | Hata oluştuğunda |

```mermaid
sequenceDiagram
    participant C as 💻 İstemci
    participant S as 🖥️ Sunucu
    C->>S: HTTP GET /socket (Upgrade: websocket)
    S-->>C: 101 Switching Protocols
    Note over C,S: Bağlantı açık kalır
    C->>S: Hello server!
    S-->>C: Mesaj
    S-->>C: Mesaj (sunucu kendiliğinden gönderebilir)
    C->>S: Mesaj
```

> [!WARNING]
> **`ws://` vs `wss://`**
> `ws://` **şifresizdir** (HTTP gibi); `wss://` TLS ile şifrelenir (HTTPS gibi). Ayrıca sunucu `Origin` başlığını kontrol etmiyorsa **Cross-Site WebSocket Hijacking (CSWSH)** mümkündür.

---

## 🗂️ API Kullanım Alanları ve Örnek API'ler

### 📱 Sosyal Medya Entegrasyonu
| API | Kullanım Alanı |
|---|---|
| **Facebook Graph API** | Facebook verilerine erişim; gönderi ve yorum yönetimi; analitik veriler |
| **Twitter API** | Tweet gönderme/silme, kullanıcı bilgisi çekme, tweet akışı analizi |
| **Instagram Graph API** | Hesap etkileşimlerini yönetme, medya yayınlama, hikaye oluşturma |

> [!NOTE]
> Twitter'ın adı **X** oldu; API'si de artık **X API** olarak geçiyor ve çoğu özelliği ücretli katmanlarda.

### 🗺️ Harita ve Konum Servisleri
| API | Kullanım Alanı |
|---|---|
| **Google Maps API** | Harita ekleme, konum bazlı arama, yol tarifi |
| **OpenStreetMap API** | Ücretsiz harita verileri, harita üzerinde özelleştirme |
| **Mapbox API** | Zengin ve özelleştirilebilir harita çözümleri |

### 💳 Ödeme Sistemleri
| API | Kullanım Alanı |
|---|---|
| **PayPal API** | Güvenli ödeme, faturalandırma, ödeme yönetimi |
| **Stripe API** | Ödeme işlemleri, abonelik yönetimi, otomatik ödemeler |
| **Square API** | Satış noktası (POS) işlemleri, envanter, ödeme |

### 🌦️ Hava Durumu Bilgileri
| API | Kullanım Alanı |
|---|---|
| **OpenWeather API** | Güncel hava, tahminler, tarihsel veriler |
| **Weatherstack API** | Gerçek zamanlı hava durumu sorgulama |
| **AccuWeather API** | Kapsamlı veri ve tahminler, global erişim |

---

## 🔐 API Güvenliği
API güvenliği, uygulamanın güvenliğinde **kritik** rol oynar. API'leri kötü niyetli kullanımlara karşı korumak için kullanılan yöntemler:

| Yöntem | Açıklama |
|---|---|
| **Yetkilendirme protokolleri** | **OAuth**, **API anahtarları** vb. ile kimin neye erişebileceğini kontrol etme |
| **Veri şifreleme** | Aktarılan verinin **HTTPS/TLS** ile şifrelenmesi |
| **Rate limiting (oran sınırlama)** | Belirli sürede yapılabilecek istek sayısını sınırlama → brute-force ve DoS'a karşı |

> [!WARNING]
> **Sık görülen hatalar**
> - API anahtarlarının frontend JS dosyalarında, GitHub depolarında veya mobil uygulama içinde **açıkta** bırakılması
> - Nesne düzeyinde yetki kontrolü eksikliği (**IDOR/BOLA**)
> - Gereğinden fazla veri dönülmesi (**Excessive Data Exposure**)
> - Belgelenmemiş / eski API sürümlerinin açık kalması (`/api/v1` kapatılmadan `/api/v2`'ye geçilmesi)
>
> Referans: **OWASP API Security Top 10**

---

## 🛠️ Pratik: curl ile API İstekleri

```bash
# REST - kullanıcı bilgisi (GET)
curl -s https://api.example.com/users/123 -H "Authorization: Bearer <token>"

# REST - yeni kullanıcı (POST)
curl -s -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"test","email":"test@example.com"}'

# SOAP - XML gövde ile
curl -s -X POST https://api.example.com/soap \
  -H "Content-Type: text/xml" \
  -d @istek.xml

# GraphQL - sorgu JSON içinde gönderilir
curl -s -X POST https://api.example.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ user(id: \"123\") { name email } }"}'
```
