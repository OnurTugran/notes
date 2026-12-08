---
title: "Hypertext Transfer Protocol (HTTP)"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - HTTP
  - HTTPS
  - Hypertext Transfer Protocol
tags:
  - siber-guvenlik
  - web
  - http
  - https
  - tls
  - http-metodlari
  - http-basliklari
  - durum-kodlari
---

# Hypertext Transfer Protocol (HTTP)

> ◀ [Domain Name System (DNS)](03_Domain_Name_System_DNS.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Frontend ve Backend](05_Frontend_ve_Backend.md) ▶

## 📌 HTTP Nedir?
**HTTP**, internet üzerinde bilgi alışverişinin temelini oluşturan bir protokoldür. Web sayfalarının ve diğer medya türlerinin **transferi** için tasarlanmıştır.

- **Temel mantık:** [[02_İstemci_ve_Sunucu_Modeli|İstemci-sunucu modeli]]. Web tarayıcısı (istemci) web sunucusundan belirli bir **kaynağı talep eder**, sunucu bu isteği **karşılar**.

---

## 🗓️ Tarihçe

| Sürüm | Yıl | Not |
|---|---|---|
| **HTTP/0.9** | 1989-1991 | Tim Berners-Lee ve CERN ekibi; çok sınırlı, temel işlevsellik |
| **HTTP/1.0** | 1996 | RFC 1945; protokolün geniş kabul görmesini sağladı |
| **HTTP/1.1** | 1997 | RFC 2068 → RFC 2616 (1999); en yaygın kullanılan sürümlerden |
| **HTTP/2** | 2015 | Performans iyileştirmeleri |
| **HTTP/3** | 2022 | **QUIC** transport protokolünü kullanır; daha iyi performans |

> [!NOTE]
> **Güncel durum**
> Kaynak metinde HTTP/3 için "çalışmalar devam ediyor" yazıyor; HTTP/3 **Haziran 2022'de RFC 9114** ile standartlaştı ve büyük tarayıcılar/CDN'ler tarafından destekleniyor. HTTP/1.1'in güncel tanımı da artık RFC 9110 / 9112.

```mermaid
timeline
    1991 : HTTP/0.9
    1996 : HTTP/1.0 (RFC 1945)
    1997 : HTTP/1.1
    2015 : HTTP/2
    2022 : HTTP/3 (QUIC)
```

---

## 🔒 HTTPS
**HTTPS (Hypertext Transfer Protocol Secure)**, internet üzerinden **güvenli** bilgi alışverişini sağlayan protokoldür.

- **İlk tanıtım:** **Netscape Communications**, **1994**, SSL protokolüyle birlikte.
- **Başlangıç amacı:** Özellikle **çevrimiçi işlemlerde** güvenliği artırmak.
- **Bugün:** Web sitelerinin **büyük çoğunluğu** tarafından kullanılıyor.
- **Temelde:** HTTP'nin **TLS** veya **SSL** ile güçlendirilmiş versiyonudur. Veri aktarımını **şifreleyerek** üçüncü şahısların verilere erişmesini veya verileri değiştirmesini önler.

| Protokol | Açılım | Tanım |
|---|---|---|
| **SSL** | Secure Sockets Layer | Veri iletişimini şifreleyerek güvenli şekilde gerçekleşmesini sağlayan protokol |
| **TLS** | Transport Layer Security | SSL'in geliştirilmiş versiyonu; daha güçlü şifreleme teknikleri ve güvenlik protokolleri |

> [!WARNING]
> **SSL artık güvensiz**
> SSL 2.0/3.0 ve TLS 1.0/1.1 kullanımdan kaldırıldı. Günümüzde **TLS 1.2** ve **TLS 1.3** kullanılır. Sunucuda eski sürümlerin açık olması pentest raporlarında sık çıkan bir bulgudur (ör. POODLE, BEAST).

### HTTPS İşleyişi (Handshake)
HTTPS, istemci ile sunucu arasına bir **şifreleme katmanı** ekler. Kullanıcı HTTPS korumalı bir siteyi ziyaret ettiğinde tarayıcı ile sunucu arasında bir **"handshake"** gerçekleşir:

1. **Sunucu kimliğini doğrulama:** Sunucu, kendisine ait **genel anahtarı** içeren bir **sertifika** sunar. Tarayıcı, sertifikanın **güvenilir bir otorite (CA)** tarafından imzalandığını doğrular.
2. **Oturum anahtarının oluşturulması:** Tarayıcı ve sunucu, iletişimde kullanılacak **geçici bir oturum anahtarı** oluşturmak için güvenli bir yöntem kullanır.
3. **Veri şifrelemesi:** Bu oturum anahtarı ile veri aktarımı **şifrelenir**.

```mermaid
sequenceDiagram
    participant T as 💻 Tarayıcı
    participant S as 🖥️ Sunucu
    T->>S: Merhaba (desteklenen şifreleme yöntemleri)
    S-->>T: Sertifika + genel anahtar
    T->>T: Sertifikayı CA ile doğrula
    T->>S: Anahtar değişimi
    Note over T,S: İki taraf da aynı geçici<br/>oturum anahtarına sahip
    T->>S: 🔐 Şifreli HTTP isteği
    S-->>T: 🔐 Şifreli HTTP yanıtı
```

> [!TIP]
> **Bağlantı**
> Sertifika = asimetrik şifreleme + dijital imza; oturum anahtarı = simetrik şifreleme. Bkz. [[04_Asimetrik_Şifreleme|Asimetrik Şifreleme]], [[06_Dijital_İmzalar|Dijital İmzalar]], [[08_Kriptografik_Protokoller|Kriptografik Protokoller]].

---

## 📤 HTTP İstekleri (Request)
Bir HTTP isteği **dört temel bileşenden** oluşur:

1. **URL**
2. **Method**
3. **Başlıklar** (headers)
4. **İstek Gövdesi** (body, opsiyonel)

```http
GET /index.html HTTP/1.1
Host: www.example.com
Cookie: SESSIONID=badb655ebd99ed6c8e58c0a1aab44eb9
```

| Satır | Anlamı |
|---|---|
| `GET /index.html HTTP/1.1` | **Method** (GET) + **yol/path** (`/index.html`) + **HTTP sürümü** (HTTP/1.1) |
| `Host: www.example.com` | İsteğin gideceği **hedef sunucu**; alan adı veya IP adresi yazılabilir |
| `Cookie: SESSIONID=...` | İstemci tarafında veri saklayan **çerez**. Oturum açma süreçleri genellikle çerezlerle yürütülür; sunucu istemciyi `SESSIONID` değeriyle tanır |

> [!WARNING]
> **Güvenlik açısından**
> `SESSIONID` gibi oturum çerezleri ele geçirilirse saldırgan kullanıcı yerine oturum açmış gibi davranabilir (**session hijacking**). Bu yüzden HTTPS ve `HttpOnly` / `Secure` çerez bayrakları önemlidir.

### HTTP İstek Methodları (Request Methods)
Method, sunucuya istemcinin **ne tür bir işlem** yapmak istediğini söyler.

| Method | Tanım |
|---|---|
| **GET** | Bir kaynağı **almak** için; URL ile belirtilen kaynağın içeriğini döndürür. |
| **POST** | Sunucuya **veri göndermek** için; genellikle form verileri. |
| **PUT** | Belirli bir kaynağı **oluşturmak** veya mevcut kaynağı **güncellemek** için. |
| **DELETE** | Belirli bir kaynağı **silmek** için. |
| **HEAD** | GET gibidir, ancak kaynağın kendisi yerine yalnızca **başlıkları** döndürür. |
| **OPTIONS** | Bir kaynağın **hangi methodları desteklediğini** sorgular. |
| **PATCH** | Bir kaynağın **bir kısmını** güncellemek için. |
| **CONNECT** | İstemci ile sunucu arasında **tünel** kurmak için (ör. proxy üzerinden HTTPS). |
| **TRACE** | İsteğin sunucuya ulaşma **yolunu test etmek** için. |

> [!TIP]
> **Pentest notu**
> `OPTIONS` ile izin verilen methodları öğren; açık bırakılmış `PUT` / `DELETE` dosya yükleme/silme, açık `TRACE` ise Cross-Site Tracing (XST) riskine yol açabilir.

### HTTP İstek Başlıkları (Request Headers)
İstekle birlikte sunucuya gönderilen **ek bilgilerdir**: isteğin nasıl işleneceği, istemcinin tercihleri, gönderilen içeriğin türü vb. Sunucuya isteği işlemek veya yanıtı özelleştirmek için **bağlam ve talimat** sağlar.

**Format:** İsim/değer çifti → `Name: Value`

> [!NOTE]
> Kaynak metinde format `NAME=VALUE` olarak yazılmış; HTTP başlıklarında ayraç aslında **iki nokta üst üste**dir (`Host: example.com`). `=` işareti çerez değerlerinde kullanılır (`SESSIONID=abc`).

```http
GET /api/info HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/89.0.4389.82 Safari/537.36
Accept: application/json
Accept-Language: en-US,en;q=0.5
Authorization: Token secret123
Cache-Control: no-cache
Connection: keep-alive
Referer: https://www.google.com/
Pragma: no-cache
```

Bu örnekte `GET` methodu ile `/api/info` yoluna HTTP/1.1 ile istek gönderilmiştir.

| Başlık | Tanımı |
|---|---|
| **Host** | İstemcinin bağlanmaya çalıştığı sunucunun **ana bilgisayar adı**. |
| **User-Agent** | İsteği yapan **tarayıcı** hakkında bilgi (örnekte Chrome). |
| **Accept** | İstemcinin yanıtta kabul ettiği **MIME veri türleri**. |
| **Accept-Language** | Yanıt için tercih edilen **dil(ler)**. |
| **Authorization** | Kimlik doğrulama için **erişim belirteci (token)**. |
| **Cache-Control** | İstek ve yanıtlar için **önbellekleme** yönergeleri. |
| **Connection** | İstemci-sunucu **bağlantısını yönetme** seçenekleri. |
| **Referer** | Mevcut sayfaya **bağlantı veren sayfanın** URL'si. |
| **Pragma** | İstek-yanıt zincirindeki ajanları etkileyebilecek uygulamaya özgü yönergeler. |
| **Content-Type** | İstek gövdesindeki verinin **MIME türü** (örnek GET olduğu ve gövde olmadığı için kullanılmamış). |

### HTTP İstek Gövdesi (Request Body)
İstemciden sunucuya gönderilmek üzere paketlenen **veridir**.

- **Genellikle** `POST`, `PUT`, `PATCH` isteklerinde kullanılır.
- **İçerik:** Form verileri, dosyalar veya **JSON/XML** gibi yapılandırılmış veriler.
  - Kullanıcı bir formu gönderdiğinde form bilgileri body içinde gider.
  - Bir API'ye JSON gönderildiğinde JSON verisi body içindedir.
- **Format:** `Content-Type` başlığı belirler → ör. `Content-Type: application/json` gövdenin JSON olduğunu söyler, sunucu buna göre işler.
- Bu mekanizma web uygulamalarını ve API'leri **dinamik ve etkileşimli** kılar.

**Örnek: Dosya yükleme isteği**

```http
POST /v1/photos/upload HTTP/1.1
Host: api.myphotos.com
x-api-key: API_KEY
Content-Length: 232
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="/C:/Users/John/Photos/my_photo.jpg"
Content-Type: image/jpeg

(data)
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

- `api.myphotos.com` sunucusundaki `/v1/photos/upload` **API uç noktasına** `POST` ile, yerel bilgisayardaki `C:/Users/John/Photos/my_photo.jpg` fotoğrafı yükleniyor.
- Sunucu isteği alınca gövdeyi **ayrıştırır** ve fotoğraf veritabanında **yeni bir kayıt** oluşturur.
- `multipart/form-data` → gövde, `boundary` değeriyle ayrılmış **parçalardan** oluşur.

---

## 📥 HTTP Yanıtları (Response)
Web sunucusunun istemcinin isteğine verdiği **cevaptır**. İçerir:
- İstenen kaynağın **durumu**,
- Sunucunun **kendisi hakkında** bilgiler,
- İsteğe bağlı olarak istenen **kaynağın kendisi**.

```http
HTTP/1.1 200 OK
Date: Sun, 28 Mar 2023 10:15:00 GMT
Content-Type: application/json
Server: Apache/2.4.39 (Unix) OpenSSL/1.1.1c PHP/7.3.6
Content-Length: 1024

{
    "name": "John Doe",
    "email": "johndoe@example.com"
}
```

- **Durum satırı (status line):** `HTTP/1.1 200 OK` → HTTP sürümü + isteğin sonucunu gösteren **durum kodu**.
- **Content-Type: application/json** → yanıt gövdesi JSON formatında; John Doe kullanıcısının bilgileri dönmüş.

> [!TIP]
> **Pentest notu**
> `Server: Apache/2.4.39 (Unix) OpenSSL/1.1.1c PHP/7.3.6` başlığı sunucu yazılımlarını ve **sürümlerini** ifşa ediyor; bu bilgi bilinen zafiyetleri (CVE) aramak için kullanılabilir. Bkz. [[12_Servis_Versiyon_Tespiti|Nmap: Servis Versiyon Tespiti]].

### HTTP Durum Kodları
Yanıtın genel durumunu belirten sayısal kodlardır; **beş kategori**ye ayrılır:

| Aralık | Kategori |
|---|---|
| **1xx** | Bilgilendirici |
| **2xx** | Başarılı |
| **3xx** | Yönlendirme |
| **4xx** | İstemci Hatası |
| **5xx** | Sunucu Hatası |

#### 1xx: Bilgilendirici Yanıtlar
| Kod | Ad | Açıklama |
|---|---|---|
| 100 | Continue | İstemci isteğini sürdürebilir. |
| 101 | Switching Protocols | Sunucu, protokol değişim talebini kabul etti. |
| 102 | Processing | İstek işleniyor, henüz tamamlanmadı (WebDAV). |
| 103 | Early Hints | Sunucu istemciye erken başlık bilgileri gönderebilir. |

#### 2xx: Başarılı Yanıtlar
| Kod | Ad | Açıklama |
|---|---|---|
| 200 | OK | İstek başarılı. |
| 201 | Created | Kaynak başarıyla oluşturuldu. |
| 202 | Accepted | İstek kabul edildi, ancak henüz işlenmedi. |
| 204 | No Content | İstek başarılı; döndürülecek içerik yok. |
| 205 | Reset Content | İstek başarılı; istemci belge görünümünü sıfırlamalı. |

#### 3xx: Yönlendirme
| Kod | Ad | Açıklama |
|---|---|---|
| 301 | Moved Permanently | Kaynak **kalıcı** olarak başka bir URI'ya taşındı. |
| 302 | Found | Kaynak **geçici** olarak başka bir URI'ya taşındı. |
| 303 | See Other | Yanıt başka bir URI'da (GET ile) bulunabilir. |
| 304 | Not Modified | Kaynak değişmedi; önbellekteki sürüm kullanılabilir. |
| 307 | Temporary Redirect | Geçici taşındı; **method değişmez**. |

#### 4xx: İstemci Hatası
| Kod | Ad | Açıklama |
|---|---|---|
| 400 | Bad Request | Hatalı istek. |
| 401 | Unauthorized | İstek **kimlik doğrulama** gerektiriyor. |
| 403 | Forbidden | Sunucu isteği anladı ama **işlemeyi reddediyor**. |
| 404 | Not Found | Kaynak bulunamadı. |
| 405 | Method Not Allowed | İstenen method bu kaynakta kullanılamaz. |

#### 5xx: Sunucu Hatası
| Kod | Ad | Açıklama |
|---|---|---|
| 500 | Internal Server Error | Sunucu tarafında genel bir hata. |
| 501 | Not Implemented | Sunucu isteği desteklemiyor veya tanımıyor. |
| 502 | Bad Gateway | Ara sunucu geçersiz yanıt aldı. |
| 503 | Service Unavailable | Sunucu geçici olarak hizmet dışı / aşırı yüklü. |
| 504 | Gateway Timeout | Ara sunucu başka bir sunucudan zamanında yanıt alamadı. |

> [!TIP]
> **Pentest notu**
> Dizin taramada (gobuster/ffuf) `200`, `301/302`, `401` ve `403` yanıtları ilgi çekicidir: `403` kaynağın **var olduğunu** ama erişimin engellendiğini gösterir. `500` hataları ise girdinin sunucuda beklenmedik bir şeyi tetiklediğine (ör. SQLi) işaret edebilir.

---

## 🧭 Adım Adım Çalışma Prensibi
Bir web sitesine eriştiğimizde gerçekleşen adımların özeti:

1. **Tarayıcıyı açma ve URL girme:** Ziyaret edilecek sitenin adresi (URL) girilir. Ör. `https://google.com`
2. **DNS sorgusu:** URL insanlar için anlamlıdır, ama ağlar **IP adresi** kullanır. Tarayıcı, sunucunun IP adresini bulmak için [[03_Domain_Name_System_DNS|DNS]] sorgusu yapar.
3. **Sunucuya istek gönderme:** Elde edilen IP adresiyle tarayıcı sunucuya bir **HTTP isteği** gönderir ve belirli bir sayfanın içeriğini talep eder.
4. **Sunucudan yanıt alınması:** Sunucu isteği işler ve sayfa içeriğini bir **HTTP yanıtı** ile gönderir; yanıt genellikle sayfanın nasıl görüneceğini tanımlayan **HTML** kodlarından oluşur.
5. **Web sayfasının görüntülenmesi:** Tarayıcı HTML'i işleyip görsel sayfa olarak sunar. Bu aşamada **ek kaynaklar** (resimler, CSS, JavaScript dosyaları) da sunucudan istenebilir.
6. **Bağlantının sonlandırılması:** Sayfa yüklendikten sonra bağlantı kapatılabilir. Kullanıcı başka bir linke tıklarsa süreç **yeniden başlar**.

> [!NOTE]
> **Keep-alive düzeltmesi**
> HTTP/1.1'de **kalıcı bağlantı (keep-alive) varsayılandır**; bağlantı, taraflardan biri `Connection: close` gönderirse ya da zaman aşımı olursa kapanır. Bu sayede ek kaynaklar (CSS, JS, resim) aynı TCP bağlantısı üzerinden çekilebilir. HTTP/1.0'da ise varsayılan, her istekten sonra bağlantıyı kapatmaktı.

```mermaid
flowchart LR
    A["1. URL gir<br/>https://google.com"] --> B["2. DNS sorgusu<br/>alan adı → IP"]
    B --> C["3. HTTP isteği<br/>GET /"]
    C --> D["4. HTTP yanıtı<br/>200 OK + HTML"]
    D --> E["5. Render<br/>+ CSS/JS/resim istekleri"]
    E --> F["6. Bağlantı kapanır<br/>veya açık kalır"]
```

---

## 🛠️ Pratik: curl ile HTTP

```bash
# Sadece başlıkları gör (HEAD)
curl -I https://example.com

# İstek ve yanıtı ayrıntılı gör (TLS handshake dahil)
curl -v https://example.com

# Desteklenen methodları sorgula
curl -i -X OPTIONS https://example.com

# JSON gövdeli POST isteği
curl -X POST https://example.com/api/login \
  -H "Content-Type: application/json" \
  -d '{"username":"test","password":"test"}'

# Çerez ile istek
curl -b "SESSIONID=<oturum_degeri>" https://example.com/profile
```
