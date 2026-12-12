---
title: "Bölüm 9 - Subdomain Enumeration"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-12
aliases:
  - Subdomain Enumeration
  - Alt Alan Adı Keşfi
  - Gobuster dns
  - Gobuster vhost
  - Vhost Fuzzing
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - gobuster
  - subdomain
---

# Bölüm 9 - Subdomain Enumeration

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Giriş
**Subdomain enumeration** (alt alan adı keşfi); güvenlik açıklarını bulmak, ağ yapılandırmasını anlamak ve web uygulamalarının kapsamını genişletmek için kritik önem taşır.

Subdomain taraması için **gobuster**, **ffuf** gibi birçok araç vardır. Bu bölümde **Gobuster** ile nasıl subdomain taranacağını inceleyeceğiz.

> [!NOTE]
> Önceki bölümlerdeki pasif yöntemler (DNSdumpster, theHarvester, arşiv) alt alan adlarını **bilinen kayıtlardan** bulur. Gobuster ise kelime listesindeki adları **tek tek deneyerek** (brute force) bulur; bu yüzden hiçbir yerde kaydı olmayan adları da yakalayabilir. Pasif yöntemler için: [Bölüm 7 - DNS Enumeration](07_DNS_Enumeration.md), [Bölüm 8 - Diğer Keşif Araçları](08_Di%C4%9Fer_Ke%C5%9Fif_Ara%C3%A7lar%C4%B1.md)

## 2. Gobuster
**Gobuster** ile web sunucularında gizli **dizinleri**, **dosyaları**, **subdomainleri** ve çok daha fazlasını keşfedebiliriz. Bu bölümde subdomain için kullanılan iki modu ele alacağız:

| Mod | Ne dener? | Neyi bulur? |
|---|---|---|
| `dns` | Kelime + domain adlarını **DNS'te** çözümler | DNS kaydı olan alt alan adları |
| `vhost` | Kelime + domain adlarını **HTTP Host başlığında** gönderir | Aynı sunucuda barındırılan sanal hostlar (DNS kaydı olmasa bile) |

> [!NOTE]
> Gobuster'ın dizin ve dosya taraması yapan `dir` modu için: [Dizin Tarama - Gobuster](../Dizin_Tarama/03_Gobuster.md)

## 3. dns Modu
**DNS modu**, belirli bir domain altında bulunan alt alan adlarını keşfetmek için tasarlanmıştır. Hedef domain için olası alt alan adlarını dener ve bunların **aktif olup olmadığını** belirler.

DNS modu için bir **wordlist** ve **hedef domain** gerekir. Gobuster, kelime listesindeki her kelimeyi hedef domainle birleştirerek DNS sorgusu yapar (`www` + `example.com` → `www.example.com`) ve sonuçlara göre hangi alt alan adlarının **çözümlenebildiğini** belirler.

### 3.1 Syntax

```text
gobuster dns -d example.com -w /path/to/wordlist
```

| Parametre | Açıklama |
|---|---|
| `-d` | Hedef domain |
| `-w` | Kelime listesi |

### 3.2 Uygulama

```text
root@workstation:~# gobuster dns -w /root/Desktop/misc/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -d facebook.com
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Domain:     facebook.com
[+] Threads:    10
[+] Timeout:    1s
[+] Wordlist:   /root/Desktop/misc/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
===============================================================
Starting gobuster in DNS enumeration mode
===============================================================
Found: www.facebook.com
Found: m.facebook.com
Found: arena.facebook.com
Found: safety.facebook.com
Found: monster.facebook.com
Found: solutions.facebook.com
Found: touch.facebook.com
Found: polaris.facebook.com
Found: vs.facebook.com
Found: gl.facebook.com
Found: east.facebook.com
Found: comet.facebook.com
Found: tcs.facebook.com
Found: michael.facebook.com
Found: m.dev.facebook.com
Found: sia.facebook.com
<SNIP>
Found: housing.facebook.com
Found: impact.facebook.com
Found: ais.facebook.com
Found: ja.facebook.com
Found: ig.facebook.com
Found: apex.facebook.com
Found: lds.facebook.com
Found: extern.facebook.com
Found: imc.facebook.com
Found: opensource.facebook.com
Found: ibm.facebook.com
Found: sanantonio.facebook.com
Found: bloom.facebook.com
Found: www.hr.facebook.com
Found: faith.facebook.com
Found: move.facebook.com
Found: betty.facebook.com
Progress: 4989 / 4990 (99.98%)
===============================================================
Finished
===============================================================
```

5000 kelimelik listede denenen adlardan DNS'te çözümlenenler `Found:` ile listelendi. `m.dev.facebook.com` gibi **geliştirme (dev)** ortamlarına ait adlar özellikle incelenmeye değerdir.

> [!TIP]
> - `-i` (`--show-ips`): Bulunan adların **IP adreslerini** de gösterir.
> - `-t`: İş parçacığı (thread) sayısı, varsayılan `10`.
> - **Wildcard DNS**: Bazı domainler var olmayan her ada da cevap verir (`*.hedef.com`). Bu durumda her kelime "bulunmuş" görünür; Gobuster bunu tespit edip uyarır. Bu hedeflerde vhost moduna veya pasif yöntemlere geçilir.

## 4. vhost Modu
**Vhost modu**, aynı sunucu üzerinde **farklı isimler altında** barındırılan birden fazla web sitesini hedef alır. Birçok kuruluş kaynakları verimli kullanmak için tek bir sunucuda birden fazla siteyi **sanal hostlar** (virtual host) ile barındırır. Gobuster'ın vhost modu bu sanal hostları keşfetmek için tasarlanmıştır ve **gizli kalmış veya unutulmuş** web sitelerini ortaya çıkarabilir.

Vhost modu da bir hedef ve kelime listesi gerektirir. Ancak bu modda **HTTP Host başlığında fuzzing** yapılır. Böylece aynı IP adresi üzerinde barındırılan farklı sitelerin varlığı test edilir.

```mermaid
flowchart LR
    G["gobuster vhost"] -->|"Host: www.example.com"| S["Tek sunucu<br/>(aynı IP)"]
    G -->|"Host: dev.example.com"| S
    G -->|"Host: yok.example.com"| S
    S --> A["www → ana site"]
    S --> B["dev → farklı site (farklı boyut)"]
    S --> C["yok → varsayılan sayfa (hep aynı boyut)"]
```

> [!NOTE]
> Web sunucusunun Host başlığına göre hangi siteyi sunacağını nasıl seçtiği için (Apache VirtualHost, Nginx `server_name`): [Web Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/08_Web_Sunucusu.md)

### 4.1 Syntax

```text
gobuster vhost -u http://example.com -w /path/to/wordlist --append-domain
```

| Parametre | Açıklama |
|---|---|
| `-u` | Hedef URL |
| `-w` | Kelime listesi |
| `--append-domain` | Kelimeleri alan adıyla birleştirir (`www` → `www.example.com`) |
| `--exclude-length` | Belirtilen boyuttaki yanıtları eler |

### 4.2 Uygulama
**Gobuster 3.2 ve sonraki sürümler**, kelime listesindeki kelimeleri alan adıyla kendiliğinden birleştirmez. `--append-domain` eklenmezse Host başlığına yalnızca `www`, `mail` gibi kelimeler gider ve sunucu çoğunlukla **400 Bad Request** döner. Bu yanıtlar bir başarı değil, **hatadır**. Bu yüzden vhost taramasında `--append-domain` kullanılır:

```text
gobuster vhost -u http://example.com -w /root/Desktop/misc/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain
```

Var olmayan host adları için sunucu genellikle hep **aynı sayfayı**, yani aynı boyutta (`Size`) bir yanıtı döndürür. Gerçek bir sanal host ise **farklı bir sayfa** ve farklı bir yanıt boyutu döndürür. Bu yüzden ilk taramada tekrar eden boyut not edilir ve `--exclude-length` ile o boyuttaki yanıtlar elenir. Örneğin var olmayan hostlar **1542 baytlık** yanıt döndürüyorsa:

```text
gobuster vhost -u http://example.com -w /root/Desktop/misc/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 1542
```

Kalan sonuçlar **gerçek sanal host adaylarıdır**. Bunlar tarayıcıda ya da curl ile Host başlığı verilerek doğrulanır:

```text
curl -H "Host: <ad>.example.com" http://example.com
```

> [!TIP]
> Bulunan sanal hostu tarayıcıda açmak için DNS kaydı olmadığından adı `/etc/hosts` dosyasına eklemek gerekir: `echo "<sunucu-ip> dev.example.com" >> /etc/hosts`. Lab makinelerinde (HTB, THM) bu adım çok sık gerekir.

Bu yöntem, bir web sunucusunun barındırdığı birden fazla sanal hostu keşfetmek için özellikle yararlıdır. Vhost fuzzing, güvenlik araştırmacılarının ve sızma testçilerinin **geleneksel yöntemlerle bulunamayacak** gizli hizmetleri ve uygulamaları ortaya çıkarmasına olanak tanır. Bu teknik, özellikle büyük ve karmaşık web altyapılarında güvenlik açıklarını tespit etmek ve saldırı yüzeyini anlamak için kritik öneme sahiptir.

> [!WARNING]
> `dns` modu sorguları çözücüye gönderdiği için hedefte az iz bırakır; ancak `vhost` modu her kelime için **hedef web sunucusuna HTTP isteği** gönderir ve binlerce satır log oluşturur. Bu **aktif** bir taramadır; yalnızca izinli hedeflerde kullan.

> [!NOTE]
> Aynı işler ffuf ile de yapılabilir (Host başlığında fuzzing: `-H "Host: FUZZ.example.com"`, boyut eleme: `-fs`): [Dizin Tarama - Ffuf](../Dizin_Tarama/06_Ffuf.md)

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 8](08_Di%C4%9Fer_Ke%C5%9Fif_Ara%C3%A7lar%C4%B1.md) · ➡️ [Bölüm 10](10_Dosya_ve_Dizin_Tarama.md)
