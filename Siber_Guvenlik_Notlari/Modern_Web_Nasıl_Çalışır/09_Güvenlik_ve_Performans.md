---
title: "Güvenlik ve Performans"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - Güvenlik ve Performans
  - Web Altyapı Bileşenleri
tags:
  - siber-guvenlik
  - web
  - waf
  - ddos
  - load-balancer
  - cdn
  - caching
  - log
  - mail
  - session
  - yedekleme
---

# Güvenlik ve Performans

> ◀ [Web Sunucusu](08_Web_Sunucusu.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Bulut Mimarisi](10_Bulut_Mimarisi.md) ▶

## 📌 Giriş
Modern web uygulamalarının **iki temel önceliği**: **güvenlik** ve **performans**. İkisi de kullanıcı deneyimini doğrudan etkiler ve uygulamanın başarısı için kritiktir.

### 🗺️ Büyük Resim: Bileşenler Nerede Durur?

```mermaid
flowchart LR
    U["👤 Kullanıcı"] --> CDN["🌍 CDN<br/>(yakın sunucu, önbellek)"]
    CDN --> WAF["🛡️ WAF<br/>(filtreleme)"]
    WAF --> LB["⚖️ Load Balancer<br/>(reverse proxy)"]
    LB --> W1["🖥️ Web/Uygulama<br/>Sunucusu 1"]
    LB --> W2["🖥️ Web/Uygulama<br/>Sunucusu 2"]
    W1 & W2 --> C[("⚡ Cache / Session<br/>Redis")]
    W1 & W2 -- "Connection Pool" --> DB[("🗄️ Veri Tabanı")]
    W1 & W2 -. "loglar" .-> LOG["📜 Log Sunucusu<br/>ELK / Splunk"]
    W1 & W2 -. "SMTP" .-> MAIL["📧 Mail Sunucusu"]
    DB -. "yedek" .-> BK["💾 Yedekleme / DR"]
```

| Bileşen | Ana katkısı |
|---|---|
| **WAF** | 🛡️ Güvenlik |
| **Load Balancer** | ⚡ Performans + erişilebilirlik (+ güvenlik: sunucuları gizler) |
| **Connection Pooling** | ⚡ Performans |
| **CDN** | ⚡ Performans (+ güvenlik: kaynak sunucuyu gizler) |
| **Caching** | ⚡ Performans |
| **Log Sunucusu** | 🛡️ Güvenlik + hata ayıklama + izleme |
| **Mail Sunucusu** | 📧 İletişim |
| **Session Servisi** | 👤 Kullanıcı durumu yönetimi |
| **Yedekleme ve Felaket Kurtarma** | 💾 Süreklilik |

---

## 🛡️ WAF (Web Application Firewall)
**WAF (Web Uygulama Güvenlik Duvarı)**, web uygulamalarını güvenlik tehditlerine karşı korumak için tasarlanmış **özel bir güvenlik duvarıdır**.

**Koruduğu tehditler:**
- **SQL Injection** → [[01_SQL_Injection_Temelleri|SQL Injection Temelleri]]
- **Cross-Site Scripting (XSS)**
- **Cross-Site Request Forgery (CSRF)**
- **DDoS** (Distributed Denial of Service)

> [!NOTE]
> **DDoS nedir?**
> Hedef web kaynaklarını **kullanılamaz hale getirmeyi** amaçlayan kötü niyetli girişimlerdir. Çok sayıda bilgisayar (genellikle bir **botnet**) kontrol edilerek hedefe **aşırı miktarda sahte trafik** gönderilir.

**Nasıl çalışır?**
- Gelen trafiği sürekli **izler**, **analiz eder** ve potansiyel tehditleri **filtreler**.
- DDoS'ta **anormal trafik artışlarını** belirler ve önlem alır:
  - Sahte isteklerin **otomatik engellenmesi**
  - Trafiğin **düzenlenmesi**
  - **Meşru kullanıcı isteklerinin önceliklendirilmesi**

### DDoS Saldırılarına Karşı WAF Stratejileri
| Strateji | Açıklama |
|---|---|
| **Trafik analizi** | Anormallikleri tespit eder: aşırı istek yapısı, belirli bir kaynaktan gelen yoğun trafik |
| **Oran limiti (rate limiting)** | Belirli sürede izin verilen **maksimum istek sayısını** sınırlar; normalin çok üstündeki oranlarda saldırıyı hafifletir |
| **Coğrafi bloklama (geo-blocking)** | Saldırı belirli **bölgelerden** geliyorsa bu bölgelerin trafiğini engeller |
| **Davranışsal bloklama** | **İnsan kullanıcı davranışını taklit etmeyen** trafik modellerini tespit edip engeller |

**Örnek:** **Cloudflare**, geniş bir WAF hizmeti sunar: **önceden tanımlanmış kural setleri** + **özelleştirilebilir kurallar**; trafiği sürekli analiz edip şüpheli davranışları otomatik engeller.

> [!NOTE]
> **WAF ve DDoS sınırı**
> WAF, **uygulama katmanında (L7)** çalışır; HTTP isteklerini inceler. Bu yüzden HTTP flood gibi L7 DDoS'lara karşı etkilidir. Ağ/taşıma katmanındaki **hacimsel (volumetric) DDoS** saldırıları (UDP flood, SYN flood) ise genellikle ayrı **DDoS koruma / trafik temizleme (scrubbing)** hizmetleriyle karşılanır; Cloudflare gibi sağlayıcılar ikisini birlikte sunar.

> [!TIP]
> **Pentest notu**
> - WAF arkasındaki bir hedefte payload'lar engellenir; testlerde **encoding**, büyük/küçük harf değişimi, yorum satırı ekleme (`UN/**/ION`) gibi **WAF bypass** teknikleri denenir.
> - `wafw00f <hedef>` ile önde hangi WAF'ın olduğu tespit edilebilir.
> - CDN/WAF arkasındaki **gerçek (origin) IP** bulunursa (eski DNS kayıtları, Shodan/Censys, mail başlıkları), WAF tamamen atlatılabilir. Bkz. [[07_İnternet_Arama_Motorları_Shodan_ve_Censys|OSINT: Shodan ve Censys]].

---

## ⚖️ Load Balancer (Yük Dengeleyici)
Gelen istekleri **birden fazla sunucu arasında dağıtarak** uygulamanın yükünü dengeler; **tek bir sunucunun aşırı yüklenmesini** önler.

- Aynı zamanda bir tür **reverse proxy** olarak çalışır: istemci ile sunucular arasında **ara katman** oluşturur ve uygulama sunucularının **doğrudan erişime maruz kalmasını** engeller. Bkz. [[08_Web_Sunucusu|Nginx ters proxy]].

**Kullanım alanları:**
- Yüksek trafikli web siteleri
- Büyük ölçekli web uygulamaları
- E-ticaret platformları

```mermaid
flowchart LR
    C1["👤"] & C2["👤"] & C3["👤"] --> LB["⚖️ Load Balancer"]
    LB --> S1["🖥️ Sunucu 1"]
    LB --> S2["🖥️ Sunucu 2"]
    LB --> S3["🖥️ Sunucu 3"]
```

> [!TIP]
> **Yaygın dağıtım algoritmaları**
> - **Round Robin:** Sırayla (1 → 2 → 3 → 1...)
> - **Least Connections:** En az aktif bağlantısı olan sunucuya
> - **IP Hash:** Aynı istemci IP'si hep aynı sunucuya (oturum sürekliliği için)
>
> Örnek yazılımlar: Nginx, HAProxy, AWS ELB.

---

## 🔗 Connection Pooling
**Veri tabanı bağlantılarının yönetimini optimize eden** bir tekniktir.

- Uygulamanın açtığı veri tabanı bağlantılarını bir **havuzda (pool)** saklar ve **tekrar kullanılabilir** hale getirir.
- Her istek için yeni bağlantı **açma/kapatma maliyetinden** kaçınılır → **performans artışı**.

| | Pooling yok | Pooling var |
|---|---|---|
| Her sorguda | Yeni bağlantı aç → sorgula → kapat | Havuzdan hazır bağlantı al → sorgula → havuza geri ver |
| Sonuç | Yüksek maliyet ve **gecikme** | Daha **hızlı** veri tabanı işlemleri |

```mermaid
flowchart LR
    R1["İstek 1"] & R2["İstek 2"] & R3["İstek 3"] --> P["🔗 Bağlantı Havuzu<br/>(önceden açılmış N bağlantı)"]
    P --> DB[("🗄️ Veri Tabanı")]
```

> Bağlantı kurmak; TCP el sıkışması, (varsa) TLS, kimlik doğrulama gibi adımlar içerdiği için pahalıdır. Bkz. [[07_Veri_Tabanı_Sunucusu|Veri Tabanı Sunucusu]].

---

## 🌍 CDN (Content Delivery Network)
İçeriği kullanıcılara **coğrafi olarak daha yakın** sunuculardan teslim eden bir **ağdır**.

- **İçerik yükleme sürelerini** azaltır → kullanıcı deneyimi iyileşir.
- **Orijinal (origin) sunucunun yükünü** azaltır.

**Örnek:** Dünya çapında hizmet veren bir **video paylaşım sitesi**, videoları farklı bölgelerdeki CDN sunucularında **önbelleğe** alır. Kullanıcı bir video izlemek istediğinde CDN, videoyu **en yakın sunucudan** sunar → daha hızlı yükleme.

```mermaid
flowchart TB
    O["🏢 Origin Sunucu<br/>(ABD)"] --> E1["📍 CDN Edge<br/>İstanbul"]
    O --> E2["📍 CDN Edge<br/>Frankfurt"]
    O --> E3["📍 CDN Edge<br/>Tokyo"]
    U1["👤 Türkiye"] --> E1
    U2["👤 Almanya"] --> E2
    U3["👤 Japonya"] --> E3
```

---

## ⚡ Caching (Önbellekleme)
**Sık erişilen verilerin** veya **hesaplama sonuçlarının** geçici olarak saklanmasıdır.

- Aynı bilgiye tekrar ihtiyaç duyulduğunda **hızlı yanıt** verir.
- Sistem kaynaklarını **daha verimli** kullandırır.

**Örnek:** Bir **haber sitesi**, ana sayfadaki popüler haberleri önbelleğe alır. Kullanıcı ana sayfayı ziyaret ettiğinde haberler **doğrudan önbellekten** sunulur → **veri tabanı sorguları** ve **sunucu işlem yükü** azalır.

| Önbellek katmanı | Örnek |
|---|---|
| **Tarayıcı önbelleği** | `Cache-Control` başlığıyla yönetilir ([[04_Hypertext_Transfer_Protocol_HTTP\|HTTP]]) |
| **CDN önbelleği** | Statik dosyalar (resim, CSS, JS, video) |
| **Uygulama önbelleği** | **Redis**, Memcached |
| **Veri tabanı önbelleği** | Sorgu sonuçlarının önbelleği |

> [!WARNING]
> **Pentest notu: Cache saldırıları**
> - **Web Cache Poisoning:** Önbellek anahtarına dahil edilmeyen bir başlık (ör. `X-Forwarded-Host`) ile zararlı bir yanıt önbelleğe aldırılır → tüm kullanıcılara zararlı içerik sunulur.
> - **Web Cache Deception:** Kullanıcının kişisel sayfası `/profil/x.css` gibi statik görünen bir yolla önbelleğe aldırılır → saldırgan aynı URL'den kurbanın verisini okur.

---

## 📜 Log Sunucusu
Sistemlerin, uygulamaların ve ağ cihazlarının ürettiği **log verilerini toplar, saklar ve analiz eder**.

**Kullanım amaçları:**
- **Güvenlik:** İhlallerin **erken tespiti**
- **Hata ayıklama:** Sistem hatalarının analizi
- **İzleme:** Sistem performansı ve **kullanıcı davranışlarının** incelenmesi

**Nasıl çalışır?**
- Genellikle **Syslog**, **Windows Event Log** gibi standart log protokolleri/formatlarıyla veri alır.
- Veriler **zaman damgası**, **kaynak**, **olay türü** gibi bilgiler içerir.
- Loglar arama ve analiz için **merkezi bir veri tabanında** saklanır.

| Araç | Açıklama |
|---|---|
| **ELK Stack** | **E**lasticsearch (depolama/arama) + **L**ogstash (toplama/işleme) + **K**ibana (görselleştirme) |
| **Splunk** | Güçlü veri toplama ve analiz platformu; **karmaşık sorgulama** ve **görselleştirme**de yetenekli |

```mermaid
flowchart LR
    S1["🖥️ Web sunucusu<br/>access.log"] --> L["Logstash<br/>(topla/işle)"]
    S2["🪟 Windows<br/>Event Log"] --> L
    S3["🔥 Firewall<br/>syslog :514"] --> L
    L --> E[("Elasticsearch<br/>(depola/ara)")]
    E --> K["📊 Kibana<br/>(görselleştir)"]
```

> [!TIP]
> **Bağlantı**
> Bu merkezi log sistemleri **SIEM** (Security Information and Event Management) çözümlerinin temelidir; SOC analistleri saldırıları buradan tespit eder. Linux log dosyaları için bkz. [[13_Sistem_Logları|Linux: Sistem Logları]].

---

## 📧 Mail Sunucusu
**Kurum içi ve dışı e-posta iletişimini** sağlar.

**Kullanım alanları:** Kurumsal iletişim, müşteri destek hizmetleri, pazarlama ve bilgilendirme e-postaları.

| Protokol | Görev | Varsayılan port (düz / şifreli) |
|---|---|---|
| **SMTP** | E-posta **gönderme** ve alıcının posta sunucusuna **iletme** | 25, 587 (submission) / 465 |
| **POP3** | E-postaları sunucudan **indirir** | 110 / 995 |
| **IMAP** | E-postaları **sunucuda tutar**, çoklu cihazdan yönetim | 143 / 993 |

```mermaid
sequenceDiagram
    participant G as ✉️ Gönderen
    participant MS as 📤 Gönderenin Mail Sunucusu
    participant MA as 📥 Alıcının Mail Sunucusu
    participant A as 👤 Alıcı
    G->>MS: SMTP (gönder)
    MS->>MA: SMTP (ilet, MX kaydına göre)
    A->>MA: IMAP / POP3 (al)
    MA-->>A: E-postalar
```

| Yazılım | Açıklama |
|---|---|
| **Microsoft Exchange** | Entegre **e-posta, takvim ve kişiler** yönetimi |
| **Postfix** | **Açık kaynaklı**, yüksek performanslı **SMTP** sunucusu |

> [!TIP]
> **Bağlantı**
> Alıcı sunucu, DNS'teki **MX** kaydıyla bulunur; sahte e-postaları önlemek için **SPF** (ve DKIM, DMARC) kayıtları kullanılır. Bkz. [[03_Domain_Name_System_DNS|DNS Kayıtları]]. Açık SMTP'de `VRFY` / `EXPN` komutlarıyla **kullanıcı numaralandırma** yapılabilir.

---

## 👤 Session Servisi
Kullanıcıların web uygulamalarıyla **etkileşim durumlarını (state)** yönetir.

- **Sakladıkları:** Alışveriş sepetleri, kullanıcı tercihleri, oturum bilgileri.
- **Kullanım alanları:** E-ticaret, çevrimiçi bankacılık, kişiselleştirilmiş içerik.

**İşleyiş:**
1. Kullanıcı **giriş yapar**.
2. Session servisi bir **session ID** oluşturur ve kullanıcıya (genellikle **çerez** olarak) ve sunucuya bildirir.
3. Bu ID, kullanıcının sunucuyla **tüm etkileşimlerinde** kullanılır → kullanıcıya özel veriler saklanır ve takip edilir.

```mermaid
sequenceDiagram
    participant T as 💻 Tarayıcı
    participant W as 🖥️ Uygulama
    participant R as ⚡ Session Store (Redis)
    T->>W: POST /login (kullanıcı adı + parola)
    W->>R: SET session_abc123 {user, role}
    W-->>T: Set-Cookie: SESSIONID=abc123
    T->>W: GET /sepet (Cookie: SESSIONID=abc123)
    W->>R: GET session_abc123
    R-->>W: {user, role, sepet}
    W-->>T: Kullanıcıya özel sayfa
```

| Teknoloji | Açıklama |
|---|---|
| **Redis Session Store** | Hızlı veri erişimi için popüler **anahtar-değer** deposu; oturum verileri sunucu tarafında tutulur. Bkz. [[07_Veri_Tabanı_Sunucusu\|Redis]] |
| **JWT (JSON Web Tokens)** | Kimlik doğrulama ve oturum yönetiminde kullanılan **standart** (RFC 7519) |

> [!NOTE]
> **Session ID vs JWT**
> - **Session ID (stateful):** Çerezde yalnızca rastgele bir kimlik vardır; asıl veri **sunucuda** (Redis vb.) tutulur.
> - **JWT (stateless):** Kullanıcı bilgileri **token'ın içinde** (`header.payload.signature`, Base64URL) taşınır ve **imzalanır**; sunucunun ayrı bir oturum deposu tutması gerekmez. Payload şifreli değil, yalnızca imzalıdır → içine hassas veri konmamalı.

> [!WARNING]
> **Pentest notu**
> - Session ID tahmin edilebilir, çalınabilir (XSS, şifresiz HTTP) veya girişten sonra **yenilenmiyorsa** (session fixation) oturum ele geçirilebilir.
> - JWT'de `"alg": "none"` kabulü, **zayıf HMAC anahtarı** (hashcat ile kırılabilir) veya imzanın hiç doğrulanmaması gibi hatalarla token değiştirilip `"role": "admin"` yapılabilir. Bkz. [[05_Hash_Fonksiyonlar_ve_Algoritmaları|Hash Fonksiyonları]], [[06_Dijital_İmzalar|Dijital İmzalar]].

---

## 💾 Yedekleme ve Felaket Kurtarma Sistemleri
**Veri kaybını önlemek** ve sistem çökmesi gibi durumlarda verilerin ve hizmetlerin **hızla geri yüklenmesini** sağlar.

- Verilerin **düzenli olarak yedeklenmesi**
- Acil durumlarda **hızlı kurtarma**

**Kullanım alanları:**
- Veri merkezleri
- Kurumsal IT altyapıları
- Online hizmet sağlayıcılar

> [!TIP]
> **Temel kavramlar**
> - **RPO (Recovery Point Objective):** En fazla **ne kadar veri** kaybı kabul edilebilir? (ör. son 1 saat)
> - **RTO (Recovery Time Objective):** Sistem en geç **ne kadar sürede** geri dönmeli? (ör. 4 saat)
> - **3-2-1 kuralı:** **3** kopya, **2** farklı ortam, **1** kopya başka bir lokasyonda (fidye yazılımına karşı tercihen çevrimdışı).
>
> Linux'ta yedekleme için bkz. [[10_Yedekleme_ve_Rsync|Linux: Yedekleme ve Rsync]].

> [!WARNING]
> **Pentest notu**
> Web kök dizininde unutulmuş yedek dosyaları (`backup.zip`, `db.sql`, `index.php.bak`, `.git/`) dizin taramasında sık bulunan ve kaynak kod / parola sızdıran bulgulardır.
