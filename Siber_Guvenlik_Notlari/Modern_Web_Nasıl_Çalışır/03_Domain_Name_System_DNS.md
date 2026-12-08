---
title: "Domain Name System (DNS)"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - DNS
  - Alan Adı Sistemi
  - Domain Name System
tags:
  - siber-guvenlik
  - web
  - dns
  - alan-adi
  - tld
  - dns-kayitlari
---

# Domain Name System (DNS)

> ◀ [İstemci ve Sunucu Modeli](02_%C4%B0stemci_ve_Sunucu_Modeli.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Hypertext Transfer Protocol (HTTP)](04_Hypertext_Transfer_Protocol_HTTP.md) ▶

## 📌 DNS Nedir?
**Alan Adı Sistemi (DNS)**, kullanıcıları web sitelerine, hizmetlere ve kaynaklara bağlamada temel rol oynayan, İnternet altyapısının kritik bir bileşenidir.

- **Benzetme:** İnternetin **telefon rehberi**.
- **Görevi:** İnsanların kolayca hatırlayabileceği **alan adlarını** (ör. `www.example.com`) bilgisayarların anlayabileceği **IP adreslerine** (ör. `192.168.1.10`) çevirir.
- **Olmasaydı:** Web sitelerine erişmek için doğrudan IP adreslerini kullanmak gerekirdi; bu da pratik değildir.

```mermaid
flowchart LR
    A["www.example.com"] -- "DNS çözümleme" --> B["192.168.1.10"]
```

---

## 🗓️ Tarihçe
- **ARPANET dönemi (1980'lerin başı):** Ana bilgisayar adlarını IP adresleriyle eşleyen, merkezi olarak yönetilen **`hosts.txt`** dosyası kullanılıyordu. Bilgisayarlar IP adreslerini öğrenmek için bu dosyaya bakıyordu.
- **Sorun:** Kullanıcı sayısı arttıkça IP adreslerini yönetmek ve hatırlamak giderek zorlaştı.
- **1983:** **Paul Mockapetris** ve **Jon Postel**, **RFC 882** ve **RFC 883** ile bugünkü DNS'i tanıttı → **dağıtık ve hiyerarşik** bir alan adı çözümleme sistemi.
- **Sonuç:** Modern internetin temelini oluşturan **ölçeklenebilir ve verimli** DNS mimarisinin önü açıldı.

> [!TIP]
> **Günümüzdeki kalıntısı**
> `hosts.txt` fikri bugün hâlâ yaşıyor: Linux'ta `/etc/hosts`, Windows'ta `C:\Windows\System32\drivers\etc\hosts` dosyası DNS'ten önce kontrol edilir. Lab çalışmalarında (HTB/THM) hedef alan adını buraya eklemen bundandır.

---

## 🏷️ Alan Adı (Domain)
Alan adı, internet üzerindeki belirli bir konumu veya kaynağı temsil eden, **insan tarafından okunabilir** bir etikettir. Noktalarla ayrılmış seviyelerden oluşan **hiyerarşik** bir yapıya sahiptir.

**Örnek: `www.example.com`**

| Bölüm | Seviye |
|---|---|
| `www` | Alt alan adı (**subdomain**) |
| `example` | İkinci düzey alan adı (**second-level domain**) |
| `com` | Üst düzey alan adı (**top-level domain, TLD**) |

### Üst Düzey Alan Adı (TLD)
- Alan adı hiyerarşisinin **en üstünde** yer alır; alan adının **son kısmıdır**. Genellikle **alan adı uzantısı** da denir.
- Web sitesinin **türünü, amacını veya coğrafi konumunu** belirtir.

| Tür | Örnekler |
|---|---|
| **Klasik TLD'ler** | `.com` (ticari), `.org` (genellikle kâr amacı gütmeyen), `.gov` (hükümet), `.edu` (eğitim) |
| **Ülke kodu TLD (ccTLD)** | `.uk` (Birleşik Krallık), `.de` (Almanya) — her ülkenin bir veya daha fazla ccTLD'si vardır |
| **Genel TLD (gTLD)** | `.photography`, `.guru`, `.tech` — özel ilgi alanları, sektörler, topluluklar |

- **Erken dönem:** TLD'ler sınırlı sayıdaydı ve sitenin türünü/amacını belirtiyordu.
- **Günümüz:** İnternet büyüdükçe **yüzlerce** farklı TLD oluşturuldu. Bu genişleme sistemi daha **esnek ve çeşitli** yaptı; kullanıcı ve işletmelerin web varlıklarını daha iyi tanımlamasını sağladı.

---

## 🏗️ DNS Yapısı
DNS **hiyerarşik ve dağıtık** bir yapıdadır.

- **En üst seviye:** **Root (kök) DNS sunucuları**. Tüm TLD'leri (`.com`, `.net`, `.org`, `.edu`...) ve bu TLD'lerden **sorumlu yetkili sunucuların adreslerini** içerir.
- **Resolver (çözümleyici):** Kullanıcının isteği önce resolver tarafından işlenir. Genellikle **ISP** tarafından sağlanır; DNS sorgularını çözen bir tür **DNS istemcisidir**.

```mermaid
flowchart TB
    R["🌍 Root ( . )"] --> COM[".com"]
    R --> ORG[".org"]
    R --> TR[".tr"]
    COM --> EX["example.com"]
    EX --> WWW["www.example.com"]
    EX --> MAIL["mail.example.com"]
```

### DNS Sorgulama Süreci (Özet)
1. **Yerel DNS Çözümleyici:** Tarayıcı önce yerel DNS çözümleyicisine sorgu gönderir.
2. **Root DNS Sunucusu:** Çözümleyici cevabı bilmiyorsa sorgu root sunucuya gider; root sunucu, istenen TLD için **yetkili sunucunun adresini** döndürür.
3. **Yetkili DNS Sunucusu:** Sorgu, alan adından sorumlu yetkili sunucuya iletilir; bu sunucu alan adının **IP adresini** içerir.
4. **Cevap:** Yetkili sunucu IP adresini çözümleyiciye, çözümleyici de tarayıcıya iletir → tarayıcı kullanıcıyı hedef siteye yönlendirir.

---

## 📇 DNS Kayıtları
DNS çeşitli kayıt türleri barındırır. En yaygın kullanılanlar:

| Kayıt | Açıklama |
|---|---|
| **A** | Alan adını bir **IPv4** adresine çevirir. |
| **AAAA** | Alan adını bir **IPv6** adresine çevirir. |
| **CNAME** | Alan adını **başka bir alan adına** yönlendirir (Canonical Name). |
| **MX** | Alan adının **e-posta sunucusunun** adresini belirtir (Mail Exchange). |
| **NS** | Alan adının **ad sunucularını** (name servers) belirtir, yani DNS kayıtlarının nerede tutulduğunu gösterir. |
| **PTR** | **IP adresini alan adına** çevirir (ters DNS / reverse lookup). |
| **SOA** | DNS bölgesi (zone) hakkında genel ve **yönetimsel** bilgi verir (Start of Authority). |
| **TXT** | Alan adıyla ilişkili **herhangi bir metni** saklar; genellikle doğrulama ve politika ifadeleri (ör. SPF) için. |
| **SRV** | Belirli bir **hizmetin/protokolün** hangi sunucularda çalıştığını tanımlar (ör. SIP, LDAP). |
| **SPF** | Alan adından e-postaların **hangi sunucular** üzerinden gönderilebileceğini tanımlar; **e-posta spoofing** ve spam'i önler. |

> [!NOTE]
> **SPF hakkında**
> Ayrı bir `SPF` kayıt türü tanımlanmıştı ama artık kullanımdan kaldırıldı (RFC 7208). Günümüzde SPF politikası pratikte bir **TXT** kaydı olarak yayımlanır: `v=spf1 include:_spf.google.com ~all`

---

## 🧩 DNS Sunucu Türleri
Alan adından IP adresi elde etme sürecinde **üç ana oyuncu** vardır:

### 1. Yetkili Ad Sunucusu (Authoritative Name Server)
- Belirli bir alan adı için **"resmi" bilgi kaynağıdır**.
- Her alan adının **en az bir** yetkili ad sunucusu vardır; o alan adının DNS kayıtlarını (IP adresi, MX, CNAME...) tutar.
- Sorgu buraya ulaştığında bilgi **doğrudan ve kesin** olarak buradan alınır.

### 2. Özyineli Çözücü (Recursive Resolver)
- Kullanıcının talebi **ilk olarak** buraya gelir.
- Kullanıcı **adına** sorguyu çözmek için araştırmayı yapar: kök sunuculardan başlayarak, bilgiyi bulana kadar DNS sunucuları arasında **adım adım** ilerler.
- Bulduğu kayıtları **önbelleğe (cache)** alır → sonraki sorgular daha hızlı çözülür.

### 3. Kök Ad Sunucuları (Root Name Servers)
- DNS hiyerarşisinin **en üstündeki** sunuculardır; tüm TLD'lerin (`.com`, `.net`, `.org`...) adres bilgilerini barındırır.
- Çözücü hangi TLD sunucusuna soracağını bilmiyorsa **önce buraya** başvurur.
- Sorgunun doğru TLD sunucusuna gitmesi için **ilk yönlendirme bilgisini** sağlar.

| Sunucu | Rolü | Benzetme |
|---|---|---|
| Recursive Resolver | Kullanıcı adına araştırır, önbelleğe alır | Kütüphaneci |
| Root Name Server | Doğru TLD sunucusunu gösterir | Kütüphane katalogu |
| TLD Server | Yetkili sunucuyu gösterir | Raf bölümü |
| Authoritative Server | Kesin cevabı verir | Aranan kitap |

---

## 🔁 DNS Çözümleme Süreci (Detaylı)
1. **Kullanıcı bilgisayarından sorgu:** Kullanıcı tarayıcıya `www.example.com` girer → istemci bir DNS sorgusu oluşturur ve bunu **ISP'nin Recursive Resolver'ına** gönderir.
2. **Recursive Resolver önbelleği:** Resolver önce **kendi önbelleğini** kontrol eder. Kayıt varsa IP doğrudan döndürülür, süreç biter. Yoksa aşağıdaki adımlar başlar.
3. **Kök DNS sunucusuna sorgu:** Resolver sorguyu **Root Name Server**'a gönderir → root, hangi **TLD sunucusuna** (ör. `.com`) gidilmesi gerektiğini söyler.
4. **TLD DNS sunucusuna sorgu:** Resolver `.com` TLD sunucusuna sorar → TLD sunucusu `example.com`'un **Yetkili Ad Sunucusu**'nun adresini verir.
5. **Yetkili ad sunucusuna sorgu:** Resolver doğrudan yetkili sunucuya sorar → yetkili sunucu `www.example.com` için gerekli kaydı (ör. **A kaydı**) içerir.
6. **Kaydın istemciye dönmesi:** Yetkili sunucu IP adresini Resolver'a, Resolver da kullanıcının bilgisayarına iletir.
7. **Web sitesine bağlantı:** Kullanıcı bilgisayarı aldığı IP adresiyle doğrudan web sunucusuna bir **HTTP isteği** gönderir ve içerik kullanıcıya sunulur.

```mermaid
sequenceDiagram
    participant C as 💻 İstemci
    participant R as 🔄 Recursive Resolver (ISP)
    participant Root as 🌍 Root Server
    participant TLD as 📂 .com TLD Server
    participant A as 📜 Authoritative Server
    participant W as 🖥️ Web Sunucusu
    C->>R: www.example.com ?
    R->>R: Önbellek kontrolü (yoksa devam)
    R->>Root: www.example.com ?
    Root-->>R: .com TLD sunucusuna sor
    R->>TLD: www.example.com ?
    TLD-->>R: example.com yetkili sunucusuna sor
    R->>A: www.example.com ?
    A-->>R: A kaydı: 192.168.1.10
    R-->>C: 192.168.1.10 (önbelleğe de alır)
    C->>W: HTTP GET / (192.168.1.10)
    W-->>C: HTML içerik
```

---

## 🛠️ Pratik: DNS Sorgulama Komutları

```bash
# A kaydı
dig example.com A +short
nslookup example.com

# Belirli kayıt türleri
dig example.com MX
dig example.com NS
dig example.com TXT

# Ters DNS (PTR)
dig -x 93.184.215.14

# Tüm çözümleme zincirini (root → TLD → yetkili) adım adım gör
dig +trace www.example.com
```

> [!TIP]
> **Bağlantı**
> DNS kayıtlarının bilgi toplama amacıyla kullanımı için bkz. [[06_Web_Uygulamaları_ve_DNS_ile_Bilgi_Toplama|OSINT: Web Uygulamaları ve DNS ile Bilgi Toplama]].
