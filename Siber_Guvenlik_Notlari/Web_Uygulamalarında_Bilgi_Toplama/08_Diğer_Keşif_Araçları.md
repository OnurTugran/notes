---
title: "Bölüm 8 - Diğer Keşif Araçları"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-12
aliases:
  - Diğer Keşif Araçları
  - theHarvester
  - Netcraft
  - viewdns
  - mxtoolbox
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - osint
---

# Bölüm 8 - Diğer Keşif Araçları

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

Web siteleri hakkında bilgi toplanabilecek daha birçok araç vardır. Bu bölümde bir kısmına daha değineceğiz.

| Araç | Tür | Öne çıkan bilgi |
|---|---|---|
| **theHarvester** | Komut satırı | E-posta adresleri, alt alan adları, IP adresleri, kişiler |
| **Netcraft Site Report** | Web tabanlı | Teknolojiler, SSL sertifikası, hosting sağlayıcısı |
| **viewdns.info** | Web tabanlı | DNS kayıtları, IP lokasyonu, ters DNS, WHOIS |
| **mxtoolbox.com** | Web tabanlı | MX kayıtları, DNS, blacklist, SSL/TLS kontrolü |

## 1. theHarvester
**theHarvester**, açık kaynak istihbaratı (**OSINT**) toplama aracıdır. **E-posta adresleri**, **alt alan isimleri**, **IP adresleri** ve **kişiler** gibi hedefle ilgili bilgileri toplamak için çeşitli kaynaklardan (arama motorları, sertifika kayıtları, DNS veri tabanları vb.) yararlanır.

```text
root@workstation:~# theharvester --domain kali.org -b all
*******************************************************************
*  _   _                                            _             *
* | |_| |__   ___    /\  /\__ _ _ ____   _____  ___| |_ ___ _ __  *
* | __|  _ \ / _ \  / /_/ / _` | '__\ \ / / _ \/ __| __/ _ \ '__| *
* | |_| | | |  __/ / __  / (_| | |   \ V /  __/\__ \ ||  __/ |    *
*  \__|_| |_|\___| \/ /_/ \__,_|_|    \_/ \___||___/\__\___|_|    *
*                                                                 *
* theHarvester 4.6.0                                              *
* Coded by Christian Martorella                                   *
* Edge-Security Research                                          *
* cmartorella@edge-security.com                                   *
*                                                                 *
*******************************************************************

[*] Target: kali.org

<SNIP>

[*] Hosts found: 286
---------------------
*.kali.org
10cake.kali.org
10year.kali.org
2Fdocs.kali.org
2Ftools.kali.org
API count exceeded - Increase Quota with Membershipmail2.kali.org:52.44.83.41
aphrodite.kali.org
apollo.kali.org
apollo.kali.org:23.239.31.82
ar.docs.kali.org
ar.docs.kali.org:50.116.58.136
archive-11.kali.org
archive-2.kali.org
archive-3.kali.org
archive-4.kali.org

<SNIP>
```

| Parametre | Açıklama |
|---|---|
| `--domain` (`-d`) | Hedef alan adı |
| `-b` | Kullanılacak kaynak(lar); `all` tüm kaynakları dener. Tek kaynak için ör. `-b crtsh`, birden fazla için `-b crtsh,dnsdumpster` |
| `-l` | Kaynak başına alınacak sonuç sınırı |
| `-f` | Sonuçları dosyaya kaydeder (XML/JSON) |

Çıktıyı okurken:
- `apollo.kali.org:23.239.31.82` gibi satırlarda alt alan adı ile **IP adresi** birlikte verilir; IP'siz satırlar yalnızca adın bulunduğunu gösterir.
- `2Fdocs.kali.org` gibi adlar URL kodlamasından (`%2F` = `/`) kalan **hatalı sonuçlardır**; gerçek ad `docs.kali.org`'dur.
- `API count exceeded - Increase Quota with Membership` bir kaynağın **API kotasının dolduğunu** bildiren hata mesajıdır ve bir alt alan adıyla (`mail2.kali.org`) aynı satıra karışmıştır.

> [!TIP]
> Bazı kaynaklar (Shodan, Hunter, SecurityTrails vb.) **API anahtarı** ister. Anahtarlar theHarvester'ın `api-keys.yaml` dosyasına eklenince daha fazla sonuç gelir. Anahtarsız kaynaklar kotaya takılabilir.

> [!NOTE]
> theHarvester bilgiyi hedeften değil üçüncü parti kaynaklardan topladığı için büyük ölçüde **pasif** çalışır. Bulunan alt alan adlarını tek tek doğrulamak için: [Bölüm 7 - DNS Enumeration](07_DNS_Enumeration.md). Diğer OSINT araçları için: [OSINT Framework](../OSINT/09_OSINT_Framework.md)

## 2. Netcraft - Site Report
**Netcraft Site Report**, bir web sitesinin kullandığı teknolojiler, **SSL sertifikası** bilgileri, **hosting sağlayıcısı** ve diğer alanlarla ilgili detaylı bilgiler sunan çevrimiçi bir araçtır.

Bağlantı: [sitereport.netcraft.com](https://sitereport.netcraft.com/)

> [!TIP]
> Netcraft'ın **site geçmişi** (hosting history) bölümü sitenin zaman içinde hangi IP'lerde ve sağlayıcılarda barındırıldığını gösterir. CDN arkasındaki bir sitenin eski, doğrudan IP adresi burada görünebilir.

## 3. viewdns.info
**viewdns.info**; DNS kayıtları, IP lokasyonu, ters DNS sorgulamaları, WHOIS sorgulamaları ve daha birçok DNS bilgisine ulaşmayı sağlayan kapsamlı bir **çevrimiçi DNS araçları koleksiyonudur**.

Bağlantı: [viewdns.info](https://viewdns.info/)

> [!TIP]
> Öne çıkan araçlarından **Reverse IP Lookup**, aynı IP adresinde barındırılan diğer siteleri listeler. Paylaşımlı hostingde aynı sunucudaki komşu siteleri görmek için kullanılır.

## 4. mxtoolbox.com
**mxtoolbox.com**; başta **MX kayıtları** olmak üzere DNS sorgulamaları, **blacklist** kontrolü, **SSL/TLS** sertifika durumu sorgulamaları ve daha fazlasını yapabilen çevrimiçi bir araçtır.

Bağlantı: [mxtoolbox.com/SuperTool](https://mxtoolbox.com/SuperTool.aspx)

> [!TIP]
> SuperTool kutusuna `mx:hedef.com`, `spf:hedef.com`, `txt:hedef.com` gibi önekler yazarak kayıt türü seçilebilir. SPF ve DMARC kontrolleri, [Bölüm 7](07_DNS_Enumeration.md)'deki TXT kayıtlarının e-posta güvenliği açısından yorumlanmasını kolaylaştırır.

```mermaid
flowchart LR
    D["Hedef domain"] --> H["theHarvester<br/>e-posta, alt alan, IP"]
    D --> N["Netcraft<br/>teknoloji, SSL, hosting"]
    D --> V["viewdns.info<br/>DNS, ters IP, WHOIS"]
    D --> M["mxtoolbox<br/>MX, SPF, blacklist"]
    H --> R["Saldırı yüzeyi haritası"]
    N --> R
    V --> R
    M --> R
```

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 7](07_DNS_Enumeration.md) · ➡️ [Bölüm 9](09_Subdomain_Enumeration.md)
