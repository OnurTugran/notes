---
title: "Bölüm 7 - DNS Enumeration"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-12
aliases:
  - DNS Enumeration
  - DNS Numaralandırma
  - dig
  - nslookup
  - DNSdumpster
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - dns
---

# Bölüm 7 - DNS Enumeration

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. DNS Nedir?
**DNS** (Domain Name System) internetin temel taşlarından biridir. İnsanların sayısal IP adreslerini hatırlaması zor olduğu için bu sistem **domain isimlerini IP adreslerine çevirmek** için kullanılır. Bu sayede web sitelerine kolay ve hızlı erişim sağlanır. DNS'in işlevselliği internetin sorunsuz çalışması için hayati öneme sahiptir.

### 1.1 DNS'e İhtiyaç Duyulma Sebepleri
- İnsanların sayısal IP adreslerini hatırlaması zordur.
- IP adresleri statik olmayabilir; bu nedenle domain isimlerinin IP adreslerine dönüştürülmesi gerekir.
- İnternetin sorunsuz çalışması için web sitelerinin isimlerinin IP adreslerine hızlıca çevrilmesi gerekir.

### 1.2 Domain Organizasyonu
DNS, milyonlarca web sitesinin IP adreslerini hızlı ve etkili şekilde yönetebilmek için iyi bir organizasyona sahiptir:

| Kavram | Açıklama |
|---|---|
| **DNS kaydı** | Bir alan adının internetteki bir IP adresiyle (veya başka bir bilgiyle) ilişkilendirilmesini sağlayan bilgi |
| **Name Server** | Alan adlarını IP adreslerine çeviren ve bu bilgileri barındıran sunucular |

> [!NOTE]
> DNS'in yapısı, sunucu türleri ve çözümleme süreci için: [Domain Name System (DNS)](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/03_Domain_Name_System_DNS.md)

## 2. DNS Kayıt Türleri

| Kayıt Türü | Açıklama |
|---|---|
| **A** | "Address" anlamına gelir; bir domain ismini **IPv4** adresine çevirir |
| **AAAA** | Bir domain ismini **IPv6** adresine çevirir. "Quad-A" olarak da bilinir |
| **CNAME** | "Canonical Name"; bir alan adını başka bir alan adının **takma adı** (alias) yapar. Bu ad sorgulandığında işaret ettiği adın kayıtlarıyla yanıt verilir |
| **MX** | "Mail Exchange"; e-posta mesajlarının hangi sunucuya yönlendirileceğini belirtir |
| **NS** | "Name Server"; domainin DNS kayıtlarının hangi DNS sunucusunda tutulduğunu gösterir |
| **PTR** | **Ters DNS** kaydı; bir IP adresinin hangi domain ismine çözümlendiğini belirtir. Genellikle e-posta sunucularının spam kontrolünde kullanılır |
| **SOA** | "Start of Authority"; DNS bölgesinin (zone) temel bilgilerini içerir, örneğin bölgenin hangi sunucu tarafından yönetildiği |
| **SRV** | "Service"; bir hizmete hangi sunucu adı ve port üzerinden erişileceğini belirtir (ör. `_sip._tcp.example.com`) |
| **TXT** | Genellikle **SPF** (Sender Policy Framework), **DKIM** (DomainKeys Identified Mail) gibi e-posta doğrulama mekanizmaları ve diğer metin tabanlı bilgiler için kullanılır |

## 3. DNS Enumeration Nedir?
**DNS Enumeration**, hedef sistemin yüzey alanını daha iyi anlamak için yapılan bir **keşif (reconnaissance)** tekniğidir. Hedefin yapılandırmasına bağlı olarak DNS kayıt türleri, host isimleri, IP adresleri ve daha fazlası gibi önemli bilgileri elde etmeyi amaçlar.

> [!NOTE]
> Sorgular varsayılan olarak hedefe değil, kullandığımız çözücüye (örneklerde `8.8.8.8`) gider. Bu yüzden normal DNS sorguları hedefte iz bırakmaz. Hedefin kendi isim sunucusuna doğrudan sorgu atmak (`dig @ns1.hedef.com ...`) ise hedefle etkileşimdir.

## 4. DNSdumpster
**DNSdumpster.com**, siber güvenlik uzmanları ve ağ yöneticileri arasında popüler bir **çevrimiçi** araçtır. Belirli bir domain ile ilgili kapsamlı DNS bilgileri ve **domain haritalama** yetenekleri sunar. Amaç, bir domainin DNS yapılandırmasını derinlemesine analiz etmek ve bu bilgileri güvenlik incelemeleri ve ağ yönetimi için kullanmaktır.

Bağlantı: [dnsdumpster.com](https://dnsdumpster.com/)

> [!TIP]
> DNSdumpster sonuçta alt alan adlarını, MX ve NS sunucularını, TXT kayıtlarını ve bunların IP adreslerini/barındırıcılarını tablolar halinde verir; ayrıca bunları gösteren bir **ilişki grafiği** çizer.

## 5. host
**host**, DNS sorguları yapmak için kullanılan **basit ve güçlü** bir komut satırı aracıdır. Domain isimlerini IP adreslerine çevirebilir, mail sunucularını (MX kayıtları) sorgulayabilir ve domainlerin NS kayıtlarını bulabilir. Linux ve Unix benzeri işletim sistemlerinde yaygın olarak bulunur.

### 5.1 IP Adresini Sorgulama

```text
root@workstation:~# host youtube.com
youtube.com has address 172.217.17.110
youtube.com has IPv6 address 2a00:1450:4017:810::200e
youtube.com mail is handled by 0 smtp.google.com.
```

Tek komutla **A**, **AAAA** ve **MX** kayıtları birlikte geldi.

> [!TIP]
> Belirli bir kayıt türü için `-t`: `host -t NS youtube.com`, `host -t TXT youtube.com`

## 6. dig
**dig** (Domain Information Groper), DNS sorgulamak için kullanılan **daha gelişmiş** bir araçtır. Gelişmiş sorgu seçenekleri ve çıktı formatlama özellikleri sunar; sistem yöneticileri ve ağ profesyonelleri tarafından tercih edilir.

### 6.1 Basit DNS Sorgusu

```text
root@workstation:~# dig youtube.com

; <<>> DiG 9.10.6 <<>> youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 22383
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	A

;; ANSWER SECTION:
youtube.com.		300	IN	A	172.217.17.110

;; Query time: 98 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:20:41 +03 2024
;; MSG SIZE  rcvd: 56
```

Çıktının bölümleri:

| Bölüm | Anlamı |
|---|---|
| `HEADER` | `status: NOERROR` sorgunun başarılı olduğunu, `ANSWER: 1` kaç cevap geldiğini gösterir |
| `QUESTION SECTION` | Ne sorulduğu: `youtube.com` için `A` kaydı |
| `ANSWER SECTION` | Cevap: `ad  TTL  sınıf  tür  değer`. Burada TTL `300` saniye, IP `172.217.17.110` |
| `SERVER` | Sorguyu cevaplayan çözücü (`8.8.8.8`) |

> [!NOTE]
> Kayıt türü verilmezse `dig` varsayılan olarak **A** kaydını sorgular.

### 6.2 A Kaydı Sorgulama
Bir domain adının IPv4 adresini döndürür.

```text
root@workstation:~# dig A youtube.com

; <<>> DiG 9.10.6 <<>> A youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 30413
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	A

;; ANSWER SECTION:
youtube.com.		115	IN	A	172.217.17.110

;; Query time: 86 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:23:47 +03 2024
;; MSG SIZE  rcvd: 56
```

> [!TIP]
> TTL bu sefer `115`: Kayıt çözücünün önbelleğinden geldi ve önbellekte kalma süresi azalıyor.

### 6.3 AAAA Kaydı Sorgulama
Bir domain adının IPv6 adresini döndürür.

```text
root@workstation:~# dig AAAA youtube.com
; <<>> DiG 9.10.6 <<>> AAAA youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 20780
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	AAAA

;; ANSWER SECTION:
youtube.com.		300	IN	AAAA	2a00:1450:4017:810::200e

;; Query time: 94 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:25:10 +03 2024
;; MSG SIZE  rcvd: 68
```

### 6.4 MX Kaydı Sorgulama
Domain için tanımlı e-posta sunucularını listeler.

```text
root@workstation:~# dig MX youtube.com

; <<>> DiG 9.10.6 <<>> MX youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 53477
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	MX

;; ANSWER SECTION:
youtube.com.		300	IN	MX	0 smtp.google.com.

;; Query time: 107 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:25:55 +03 2024
;; MSG SIZE  rcvd: 68
```

> [!TIP]
> MX değerindeki sayı (`0`) **öncelik** değeridir; küçük olan önce denenir. `smtp.google.com` e-postaların **Google Workspace** üzerinden yönetildiğini gösterir.

### 6.5 NS Kaydı Sorgulama
Domain adının isim sunucularını (Name Servers) döndürür.

```text
root@workstation:~# dig NS youtube.com

; <<>> DiG 9.10.6 <<>> NS youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 45397
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	NS

;; ANSWER SECTION:
youtube.com.		21600	IN	NS	ns4.google.com.
youtube.com.		21600	IN	NS	ns2.google.com.
youtube.com.		21600	IN	NS	ns1.google.com.
youtube.com.		21600	IN	NS	ns3.google.com.

;; Query time: 100 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:26:55 +03 2024
;; MSG SIZE  rcvd: 119
```

> [!NOTE]
> Whois çıktısındaki `Name Server` alanı da aynı bilgiyi verir: [Bölüm 2 - Whois](02_Whois.md)

### 6.6 SOA Kaydı Sorgulama
Domainin Start of Authority (SOA) kaydını döndürür; DNS bölgesinin temel bilgilerini içerir.

```text
root@workstation:~# dig SOA youtube.com

; <<>> DiG 9.10.6 <<>> SOA youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 5695
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	SOA

;; ANSWER SECTION:
youtube.com.		60	IN	SOA	ns1.google.com. dns-admin.google.com. 619472145 900 900 1800 60

;; Query time: 92 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:27:44 +03 2024
;; MSG SIZE  rcvd: 97
```

SOA değerinin alanları:

| Değer | Alan | Anlamı |
|---|---|---|
| `ns1.google.com.` | Birincil sunucu | Bölgenin ana (primary) isim sunucusu |
| `dns-admin.google.com.` | Yönetici e-postası | İlk nokta `@` yerine geçer: `dns-admin@google.com` |
| `619472145` | Seri numarası | Bölge her değiştiğinde artar |
| `900` | Refresh | İkincil sunucuların kaç saniyede bir güncelleme kontrol edeceği |
| `900` | Retry | Güncelleme başarısızsa kaç saniye sonra tekrar deneneceği |
| `1800` | Expire | Ana sunucuya ulaşılamazsa ikincil sunucuların kaç saniye sonra cevap vermeyi bırakacağı |
| `60` | Minimum TTL | Olumsuz (bulunamadı) cevapların önbellekte kalma süresi |

### 6.7 TXT Kaydı Sorgulama
Domain için tanımlı metin (TXT) kayıtlarını döndürür; genellikle SPF, DKIM gibi doğrulama mekanizmalarında kullanılır.

```text
root@workstation:~# dig TXT youtube.com

; <<>> DiG 9.10.6 <<>> TXT youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 44530
;; flags: qr rd ra; QUERY: 1, ANSWER: 3, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	TXT

;; ANSWER SECTION:
youtube.com.		3600	IN	TXT	"google-site-verification=QtQWEwHWM8tHiJ4s-jJWzEQrD_fF3luPnpzNDH-Nw-w"
youtube.com.		3600	IN	TXT	"facebook-domain-verification=64jdes7le4h7e7lfpi22rijygx58j1"
youtube.com.		3600	IN	TXT	"v=spf1 include:google.com mx -all"

;; Query time: 104 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:28:32 +03 2024
;; MSG SIZE  rcvd: 239
```

| Kayıt | Ne söyler? |
|---|---|
| `google-site-verification=...` | Domain sahipliği Google'a (Search Console vb.) doğrulatılmış |
| `facebook-domain-verification=...` | Domain Facebook/Meta hesabına bağlanmış |
| `v=spf1 include:google.com mx -all` | **SPF**: Bu domain adına yalnızca Google'ın sunucuları ve MX sunucuları e-posta gönderebilir; diğerleri reddedilsin (`-all`) |

> [!TIP]
> TXT kayıtlarındaki doğrulama satırları, organizasyonun **hangi üçüncü parti servisleri** (Google, Microsoft 365, Atlassian, Salesforce...) kullandığını ele verir. SPF'te `-all` yerine `~all` ya da `?all` olması e-posta sahteciliğine (spoofing) karşı korumanın zayıf olduğunu gösterir.

### 6.8 PTR Kaydı Sorgulama (Ters DNS Lookup)
IP adresinin hangi domain adına çözümlendiğini belirler.

```text
root@workstation:~# dig -x 172.217.17.110

; <<>> DiG 9.10.6 <<>> -x 172.217.17.110
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 34152
;; flags: qr rd ra; QUERY: 1, ANSWER: 3, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;110.17.217.172.in-addr.arpa.	IN	PTR

;; ANSWER SECTION:
110.17.217.172.in-addr.arpa. 8008 IN	PTR	sof02s47-in-f14.1e100.net.
110.17.217.172.in-addr.arpa. 8008 IN	PTR	ams15s29-in-f110.1e100.net.
110.17.217.172.in-addr.arpa. 8008 IN	PTR	ams15s29-in-f14.1e100.net.

;; Query time: 59 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:30:45 +03 2024
;; MSG SIZE  rcvd: 156
```

> [!NOTE]
> Ters sorguda IP **tersten** yazılır ve sonuna `in-addr.arpa` eklenir (`110.17.217.172.in-addr.arpa`). `1e100.net` Google'ın sunucu alan adıdır; `ams` ve `sof` gibi parçalar sunucunun bulunduğu yeri (Amsterdam, Sofya) gösterir.

### 6.9 CNAME Kaydı Sorgulama
Bir domain adının takma adını (alias) veya gerçek adını (canonical name) döndürür.

```text
root@workstation:~# dig CNAME youtube.com

; <<>> DiG 9.10.6 <<>> CNAME youtube.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 53554
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 512
;; QUESTION SECTION:
;youtube.com.			IN	CNAME

;; AUTHORITY SECTION:
youtube.com.		60	IN	SOA	ns1.google.com. dns-admin.google.com. 619472145 900 900 1800 60

;; Query time: 95 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Thu Mar 28 17:31:40 +03 2024
;; MSG SIZE  rcvd: 97
```

youtube.com alan adının bir CNAME kaydı olmadığı için yanıt boştur (`ANSWER: 0`), yalnız SOA kaydı görünür. CNAME kaydı olan bir ad için `dig CNAME www.youtube.com` komutu denenebilir.

> [!IMPORTANT]
> Kök alan adı (`youtube.com`) CNAME olamaz; CNAME'ler genellikle `www.` gibi alt alan adlarında bulunur. Hiç kullanılmayan bir servise (eski bir bulut kaynağı vb.) işaret eden CNAME kayıtları **subdomain takeover** zafiyetine yol açabilir.

### 6.10 Pratik dig Seçenekleri

| Komut | Açıklama |
|---|---|
| `dig +short youtube.com` | Yalnızca cevabı yazar (ör. `172.217.17.110`) |
| `dig @1.1.1.1 youtube.com` | Sorguyu belirtilen DNS sunucusuna gönderir |
| `dig +noall +answer MX youtube.com` | Sadece `ANSWER SECTION`'ı gösterir |

## 7. nslookup
**nslookup** da DNS sorgulama için kullanılan bir başka komut satırı aracıdır. Hem **interaktif** hem de **komut** modunda çalışabilir. IP adreslerini domain adlarına çevirebilir ve çeşitli DNS kayıtlarını (A, MX, TXT, NS vb.) sorgulayabilir.

### 7.1 IP Adresini Sorgulama

```text
root@workstation:~# nslookup google.com
Server:		8.8.8.8
Address:	8.8.8.8#53

Non-authoritative answer:
Name:	google.com
Address: 216.58.212.14
```

> [!NOTE]
> **Non-authoritative answer**: Cevap, domainin kendi (yetkili) isim sunucusundan değil, çözücünün önbelleğinden geldi.

> [!TIP]
> Kayıt türü için `-type`: `nslookup -type=MX youtube.com`, `nslookup -type=TXT youtube.com`. Windows'ta varsayılan olarak bulunan araç `nslookup`'tır.

## 8. Araç Karşılaştırması

| Araç | Tür | Ne zaman? |
|---|---|---|
| **DNSdumpster** | Web tabanlı | Domainin genel DNS haritasını ve alt alan adlarını hızlıca görmek |
| **host** | Komut satırı | Hızlı, sade bir A/AAAA/MX kontrolü |
| **dig** | Komut satırı | Ayrıntılı çıktı, kayıt türü ve sunucu seçimi, TTL ve bölüm bilgisi |
| **nslookup** | Komut satırı | Windows'ta veya interaktif sorgu için |

> [!NOTE]
> DNS ile bilgi toplamanın OSINT tarafı için: [OSINT: Web Uygulamaları ve DNS ile Bilgi Toplama](../OSINT/06_Web_Uygulamalar%C4%B1_ve_DNS_ile_Bilgi_Toplama.md)

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 6](06_Meta_Dosyalar.md) · ➡️ [Bölüm 8](08_Di%C4%9Fer_Ke%C5%9Fif_Ara%C3%A7lar%C4%B1.md)
