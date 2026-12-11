---
title: "Bölüm 2 - Whois"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-11
aliases:
  - Whois
  - Whois Sorgulama
  - RDAP
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - pasif-bilgi-toplama
  - whois
---

# Bölüm 2 - Whois

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Whois Nedir?
**Whois**, bir web sitesi veya bir IP adresi hakkında önemli bilgileri toplamanıza olanak tanıyan bir **sorgulama ve yanıt protokolüdür**. Whois sorgulamaları şu bilgileri ortaya çıkarabilir:

- Domain sahibi
- İletişim bilgileri
- Domainin kayıt ve bitiş tarihi
- Servis sağlayıcı (kayıt kuruluşu, isim sunucuları)

> [!NOTE]
> Whois sorgusu hedefin sunucusuna değil, kayıt veri tabanlarına gider. Bu yüzden **pasif bilgi toplama** yöntemidir: [Bölüm 1 - Giriş](01_Web_Bilgi_Toplama_Giri%C5%9F.md)

## 2. Whois Sorgulama
Whois sorgulaması için önce bir araç seçmek gerekir. Bu araçlar **web tabanlı** çevrimiçi araçlar olabileceği gibi **komut satırı** araçları da olabilir.

### 2.1 Web Tabanlı Araçlar
Popüler web tabanlı whois sorgulama siteleri:

| Site | Adres |
|---|---|
| **ICANN Lookup** | [lookup.icann.org](https://lookup.icann.org/en) |
| **whois.com** | [whois.com/whois](https://www.whois.com/whois/) |
| **DomainTools** | [whois.domaintools.com](https://whois.domaintools.com/) |

### 2.2 Komut Satırı Aracı
Linux'ta `whois` komutu ile sorgu yapılır:

```text
root@workstation:~# whois google.com
% IANA WHOIS server
% for more information on IANA, visit http://www.iana.org
% This query returned 1 object

refer:        whois.verisign-grs.com

domain:       COM

organisation: VeriSign Global Registry Services
address:      12061 Bluemont Way
address:      Reston VA 20190
address:      United States of America (the)

contact:      administrative
name:         Registry Customer Service
organisation: VeriSign Global Registry Services
address:      12061 Bluemont Way
address:      Reston VA 20190
address:      United States of America (the)
phone:        +1 703 925-6999
fax-no:       +1 703 948 3978
e-mail:       info@verisign-grs.com

contact:      technical
name:         Registry Customer Service
organisation: VeriSign Global Registry Services
address:      12061 Bluemont Way
address:      Reston VA 20190
address:      United States of America (the)
phone:        +1 703 925-6999
fax-no:       +1 703 948 3978
e-mail:       info@verisign-grs.com

nserver:      A.GTLD-SERVERS.NET 192.5.6.30 2001:503:a83e:0:0:0:2:30
nserver:      B.GTLD-SERVERS.NET 192.33.14.30 2001:503:231d:0:0:0:2:30
nserver:      C.GTLD-SERVERS.NET 192.26.92.30 2001:503:83eb:0:0:0:0:30
nserver:      D.GTLD-SERVERS.NET 192.31.80.30 2001:500:856e:0:0:0:0:30
nserver:      E.GTLD-SERVERS.NET 192.12.94.30 2001:502:1ca1:0:0:0:0:30
nserver:      F.GTLD-SERVERS.NET 192.35.51.30 2001:503:d414:0:0:0:0:30
nserver:      G.GTLD-SERVERS.NET 192.42.93.30 2001:503:eea3:0:0:0:0:30
nserver:      H.GTLD-SERVERS.NET 192.54.112.30 2001:502:8cc:0:0:0:0:30
nserver:      I.GTLD-SERVERS.NET 192.43.172.30 2001:503:39c1:0:0:0:0:30
nserver:      J.GTLD-SERVERS.NET 192.48.79.30 2001:502:7094:0:0:0:0:30
nserver:      K.GTLD-SERVERS.NET 192.52.178.30 2001:503:d2d:0:0:0:0:30
nserver:      L.GTLD-SERVERS.NET 192.41.162.30 2001:500:d937:0:0:0:0:30
nserver:      M.GTLD-SERVERS.NET 192.55.83.30 2001:501:b1f9:0:0:0:0:30
ds-rdata:     19718 13 2 8acbb0cd28f41250a80a491389424d341522d946b0da0c0291f2d3d771d7805a

whois:        whois.verisign-grs.com

status:       ACTIVE
remarks:      Registration information: http://www.verisigninc.com

created:      1985-01-01
changed:      2023-12-07
source:       IANA

# whois.verisign-grs.com

   Domain Name: GOOGLE.COM
   Registry Domain ID: 2138514_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.markmonitor.com
   Registrar URL: http://www.markmonitor.com
   Updated Date: 2019-09-09T15:39:04Z
   Creation Date: 1997-09-15T04:00:00Z
   Registry Expiry Date: 2028-09-14T04:00:00Z
   Registrar: MarkMonitor Inc.
   Registrar IANA ID: 292
   Registrar Abuse Contact Email: abusecomplaints@markmonitor.com
   Registrar Abuse Contact Phone: +1.2086851750
   Domain Status: clientDeleteProhibited https://icann.org/epp#clientDeleteProhibited
   Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited
   Domain Status: clientUpdateProhibited https://icann.org/epp#clientUpdateProhibited
   Domain Status: serverDeleteProhibited https://icann.org/epp#serverDeleteProhibited
   Domain Status: serverTransferProhibited https://icann.org/epp#serverTransferProhibited
   Domain Status: serverUpdateProhibited https://icann.org/epp#serverUpdateProhibited
   Name Server: NS1.GOOGLE.COM
   Name Server: NS2.GOOGLE.COM
   Name Server: NS3.GOOGLE.COM
   Name Server: NS4.GOOGLE.COM
   DNSSEC: unsigned
   URL of the ICANN Whois Inaccuracy Complaint Form: https://www.icann.org/wicf/
Last update of whois database: 2024-03-28T09:32:14Z

# whois.markmonitor.com

Domain Name: google.com
Registry Domain ID: 2138514_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.markmonitor.com
Registrar URL: http://www.markmonitor.com
Updated Date: 2019-09-09T15:39:04+0000
Creation Date: 1997-09-15T07:00:00+0000
Registrar Registration Expiration Date: 2028-09-13T07:00:00+0000
Registrar: MarkMonitor, Inc.
Registrar IANA ID: 292
Registrar Abuse Contact Email: abusecomplaints@markmonitor.com
Registrar Abuse Contact Phone: +1.2086851750
Domain Status: clientUpdateProhibited (https://www.icann.org/epp#clientUpdateProhibited)
Domain Status: clientTransferProhibited (https://www.icann.org/epp#clientTransferProhibited)
Domain Status: clientDeleteProhibited (https://www.icann.org/epp#clientDeleteProhibited)
Domain Status: serverUpdateProhibited (https://www.icann.org/epp#serverUpdateProhibited)
Domain Status: serverTransferProhibited (https://www.icann.org/epp#serverTransferProhibited)
Domain Status: serverDeleteProhibited (https://www.icann.org/epp#serverDeleteProhibited)
Registrant Organization: Google LLC
Registrant State/Province: CA
Registrant Country: US
Registrant Email: Select Request Email Form at https://domains.markmonitor.com/whois/google.com
Admin Organization: Google LLC
Admin State/Province: CA
Admin Country: US
Admin Email: Select Request Email Form at https://domains.markmonitor.com/whois/google.com
Tech Organization: Google LLC
Tech State/Province: CA
Tech Country: US
Tech Email: Select Request Email Form at https://domains.markmonitor.com/whois/google.com
Name Server: ns2.google.com
Name Server: ns4.google.com
Name Server: ns1.google.com
Name Server: ns3.google.com
DNSSEC: unsigned
URL of the ICANN WHOIS Data Problem Reporting System: http://wdprs.internic.net/
Last update of WHOIS database: 2024-03-28T09:28:24+0000
```

### 2.3 Çıktı Üç Parçadan Oluşur
`whois` komutu cevabı tek yerden almaz; sunucudan sunucuya yönlendirilerek ilerler. Çıktıdaki `#` ile başlayan satırlar her yeni sunucunun başladığı yeri gösterir:

| Sıra | Sunucu | Ne söyler? |
|---|---|---|
| 1 | **IANA** (`whois.iana.org`) | `.com` uzantısını kimin yönettiğini söyler (VeriSign) ve `refer:` satırıyla bir sonraki sunucuyu gösterir |
| 2 | **Registry** (`whois.verisign-grs.com`) | Domainin kayıt ve bitiş tarihini, isim sunucularını ve kayıt kuruluşunu (registrar) verir |
| 3 | **Registrar** (`whois.markmonitor.com`) | Domain sahibi kurum (Registrant), yönetici ve teknik iletişim bilgilerini verir |

```mermaid
flowchart LR
    W["whois google.com"] --> I["IANA<br/>.com kimin?"]
    I -->|"refer: whois.verisign-grs.com"| R["Registry: VeriSign<br/>tarihler, NS, registrar"]
    R -->|"Registrar WHOIS Server"| G["Registrar: MarkMonitor<br/>Registrant, Admin, Tech"]
```

## 3. Whois Bilgilerinin Yorumlanması

| Bilgi | Çıktıdaki alan | Ne işe yarar? |
|---|---|---|
| **Domain sahibi ve iletişim bilgileri** | `Registrant Organization`, `Admin ...`, `Tech ...` | Alan adını kaydeden kurumu gösterebilir. Kişisel iletişim bilgileri günümüzde çoğunlukla gizlenir (GDPR) |
| **Kayıt ve bitiş tarihi** | `Creation Date`, `Registry Expiry Date` | Domainin ne zaman kaydedildiğini ve ne zaman yenilenmesi gerektiğini gösterir. Domainin ne kadar süredir aktif olduğu hakkında fikir verir |
| **Nameserver (isim sunucusu) bilgileri** | `Name Server` | Domainin hangi DNS sunucularını kullandığını gösterir. Hosting sağlayıcısı hakkında ipucu verebilir |

Örnekteki google.com için:
- **Sahip:** Google LLC (CA, US). E-posta adresleri gizlenmiş, yerine bir istek formu verilmiş.
- **Kayıt tarihi:** 1997-09-15, **bitiş tarihi:** 2028-09-14.
- **İsim sunucuları:** `ns1-4.google.com`. Google kendi DNS'ini kendisi barındırıyor.
- **Kayıt kuruluşu:** MarkMonitor. Büyük markaların domain güvenliği için tercih ettiği bir registrar.

> [!NOTE]
> **GDPR ve RDAP:** Kişisel iletişim bilgileri artık çoğu kayıtta gizli (`REDACTED FOR PRIVACY` veya örnekteki gibi bir istek formu). ICANN Lookup da artık WHOIS'in yerini alan **RDAP** (Registration Data Access Protocol) ile sorgu yapar. RDAP aynı bilgiyi yapılandırılmış JSON olarak döndürür.

> [!TIP]
> Whois ve DNS ile bilgi toplamanın OSINT tarafı için: [OSINT: Web Uygulamaları ve DNS ile Bilgi Toplama](../OSINT/06_Web_Uygulamalar%C4%B1_ve_DNS_ile_Bilgi_Toplama.md#whois). DNS kayıtlarının ayrıntısı için: [Domain Name System (DNS)](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/03_Domain_Name_System_DNS.md)

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 1](01_Web_Bilgi_Toplama_Giri%C5%9F.md) · ➡️ [Bölüm 3](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md)
