---
title: "Bölüm 6 - Intruder"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Intruder
  - Intruder
  - Sniper
  - Battering Ram
  - Pitchfork
  - Cluster Bomb
tags:
  - siber-guvenlik
  - web
  - burp-suite
  - brute-force
  - fuzzing
---

# Bölüm 6 - Intruder

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Intruder Nedir?
**Intruder**, özelleştirilmiş saldırılar oluşturarak güvenlik zafiyetlerini **otomatik olarak** test etmek için tasarlanmıştır. Özellikle form veya parametre alanlarında **payload denemeleri**, **fuzzing** ve **brute-force** saldırıları için kullanılır.

> [!WARNING]
> **Community** sürümünde Intruder bilerek **yavaşlatılmıştır** (istekler arasında gecikme vardır). Bu yüzden büyük listelerde performansı düşüktür. Binlerce denemelik işlerde Community kullanıyorsan `ffuf` veya `hydra` gibi araçlar çok daha hızlıdır: [Dizin Tarama - Ffuf](../Dizin_Tarama/06_Ffuf.md)

### 1.1 İsteği Intruder'a Gönderme
- **Site map** veya **HTTP history** gibi isteklerin listelendiği yerlerde isteğe **sağ tık → Send to Intruder**
- **Proxy → Intercept**'te yakalanan istekte boş bir yere **sağ tık → Send to Intruder**
- Kısayol: **Ctrl+I**

```mermaid
flowchart LR
    R["İstek<br/>(Proxy / HTTP history)"] -->|"Send to Intruder"| P["Positions<br/>§ hedef alanlar §<br/>+ Attack type"]
    P --> L["Payloads<br/>liste yükle"]
    L --> A["Start attack"]
    A --> S["Sonuçlar<br/>durum kodu, uzunluk"]
```

## 2. Positions
**Positions** bölümü, saldırının yapılacağı ve verilerin değiştirileceği **alanları** belirler. Hangi parametrelerin veya veri noktalarının hedef olarak kullanılacağı burada tanımlanır. Intruder'a gönderilen istek bu bölümde görünür.

> [!NOTE]
> Yeni Burp sürümlerinde Positions ve Payloads ayrı sekmeler yerine **tek ekranda** bulunur: İstek solda, payload ayarları sağdaki panelde. Kavramlar aynıdır.

### 2.1 Attack Type (Saldırı Tipi)
Bu bölümde payload'ların pozisyonlara **nasıl dağıtılacağını** belirleyen saldırı tipi seçilir:

| Saldırı tipi | Payload listesi | Nasıl çalışır? | Ne zaman? |
|---|---|---|---|
| **Sniper** | 1 | Pozisyonları **sırayla** tek tek dener; biri denenirken diğerleri orijinal değerinde kalır | Tek bir parametreyi (kullanıcı adı, URL parametresi) test etmek |
| **Battering Ram** | 1 | Listedeki **aynı** payload'ı **tüm** pozisyonlara **aynı anda** koyar | Aynı değerin birden fazla yerde kullanılması gerektiğinde (ör. XSS payload'ını birçok girdiye aynı anda koymak) |
| **Pitchfork** | Pozisyon başına 1 | Listeleri **paralel** ilerletir: 1. istek → liste1[1] + liste2[1], 2. istek → liste1[2] + liste2[2]... **Çaprazlama yok** | Eşleşmiş veri çiftleri (ör. sızdırılmış kullanıcı adı ↔ parola çiftleri) |
| **Cluster Bomb** | Pozisyon başına 1 | **Tüm kombinasyonları** dener (kartezyen çarpım): her kullanıcı adı × her parola | Kullanıcı adı da parola da bilinmiyorsa |

> [!CAUTION]
> Kaynak metinde **Pitchfork** ve **Cluster Bomb** açıklamaları **ters** yazılmış (Pitchfork'a "çapraz deneme", Cluster Bomb'a "çaprazlama yok" denmiş). Doğrusu yukarıdaki tablodaki gibidir: **Pitchfork eşleştirir, Cluster Bomb çaprazlar.**

**Örnek:** 3 kullanıcı adı (`admin`, `user`, `test`) ve 3 parolalık (`123`, `qwerty`, `lifehack`) iki liste:

| Saldırı tipi | Denenen çiftler | İstek sayısı |
|---|---|---|
| **Pitchfork** | admin:123, user:qwerty, test:lifehack | 3 (kısa listenin uzunluğu) |
| **Cluster Bomb** | admin:123, admin:qwerty, admin:lifehack, user:123, ... test:lifehack | 9 (3 × 3) |

> [!TIP]
> Cluster Bomb'da istek sayısı listelerin **çarpımıdır**; 1000 kullanıcı × 10.000 parola = 10 milyon istek. Community'nin yavaş Intruder'ında bu pratikte bitmez. Önce kullanıcı adını bulup sonra yalnızca parolayı Sniper ile denemek çok daha verimlidir.

### 2.2 Pozisyonların Belirlenmesi

| Yöntem | Açıklama |
|---|---|
| **Otomatik** | Intruder isteği analiz eder ve muhtemel değişkenler için pozisyon önerir. Otomatik seçilenleri silmek için **Clear §** butonu kullanılır |
| **Manuel** | Pozisyonlar `§` işaretleri arasına alınarak belirlenir. Hedef değer fareyle seçilip **Add §** butonuna basılır |

### 2.3 Örnek: Giriş Formu
Bir giriş formundaki `username` ve `password` parametreleri hedef alınmıştır. `password` parametresindeki `test` değeri pozisyon olarak seçilmiş, amaç **`admin`** kullanıcısının parolasını bulmaktır. Tek parametre için tek liste kullanılacağından **Sniper** seçilmiştir:

```text
POST /login HTTP/1.1
Host: hedef
Content-Type: application/x-www-form-urlencoded

username=admin&password=§test§
```

## 3. Payloads
**Payloads** bölümü, saldırıda kullanılacak **veri setleridir**. XSS, SQL injection gibi açıklar için payload listeleri, dizin listeleri, kullanıcı adı ve parola listeleri buradan yüklenir.

| Bölüm | Açıklama |
|---|---|
| **Payload Sets** | Farklı payload listelerini tanımlama ve yönetme; her pozisyon grubu için bir set (Pitchfork ve Cluster Bomb'da birden fazla) ve payload türü (Simple list, Numbers, Brute forcer...) |
| **Payload Settings** | Seçilen listenin yüklenmesi (**Load**), elle payload eklenmesi (**Add**) |
| **Payload Processing** | Payload'lar gönderilmeden önce uygulanacak kurallar: hash'leme, kodlama, ön ek / son ek ekleme vb. |
| **Payload Encoding** | Payload'ların nasıl kodlanacağı (URL kodlama, HTML kodlama vb.); farklı hedef ortamlarda doğru işlenmeleri için |

Örnekte **Load** butonuyla SecLists içindeki sık kullanılan parolalardan oluşan `10k-most-common.txt` listesi yüklenmiştir.

> [!TIP]
> **Payload Processing** örneği: Uygulama parolayı istemcide MD5'leyip gönderiyorsa listedeki her parolaya **Hash → MD5** kuralı eklenir. Parola Base64 kodlu bir çerezde taşınıyorsa **Encode → Base64-encode** kuralı eklenir.

## 4. Sık Tercih Edilen Parola Listeleri ve Diğer Kaynaklar
Saldırılarda başarı oranını artırmak için **doğru veri setini** kullanmak kritiktir. Sektör standardı haline gelmiş kaynaklar:

### 4.1 SecLists
Güvenlik testleri için **en kapsamlı arşivdir**: kullanıcı adları, parolalar, URL'ler, hassas veri kalıpları ve fuzzing payload'ları. Burp'te en sık kullanılan parola listeleri `Passwords/Common-Credentials` dizinindedir.

- **Ana depo:** [github.com/danielmiessler/SecLists](https://github.com/danielmiessler/SecLists)
- **Sık kullanılan parolalar dizini:** [Common-Credentials](https://github.com/danielmiessler/SecLists/tree/master/Passwords/Common-Credentials)

Gerçek veri sızıntılarından derlenmiş, Intruder saldırılarına başlamak için ideal popüler dosyalar:

| Dosya | Bağlantı |
|---|---|
| `10k-most-common.txt` | [GitHub](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Common-Credentials/10k-most-common.txt) |
| `darkweb2017_top-100.txt` | [GitHub](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Common-Credentials/darkweb2017_top-100.txt) |
| `darkweb2017_top-1000.txt` | [GitHub](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Common-Credentials/darkweb2017_top-1000.txt) |
| `darkweb2017_top-10000.txt` | [GitHub](https://github.com/danielmiessler/SecLists/blob/master/Passwords/Common-Credentials/darkweb2017_top-10000.txt) |

> [!NOTE]
> Kali'de SecLists `apt install seclists` ile kurulur ve `/usr/share/seclists/` altına gelir. Kali'de ayrıca `/usr/share/wordlists/rockyou.txt.gz` (14 milyon parola) hazır bulunur; `gunzip` ile açılır. Dizin ve subdomain taramasında kullanılan listeler de SecLists'tendir: [Web Bilgi Toplama - Subdomain Enumeration](../Web_Uygulamalar%C4%B1nda_Bilgi_Toplama/09_Subdomain_Enumeration.md)

### 4.2 Diğer Önemli Payload Kaynakları

| Kaynak | Açıklama | Bağlantı |
|---|---|---|
| **PayloadsAllTheThings** | Web uygulama güvenliği (SQLi, XSS, RCE vb.) için özelleşmiş payload listeleri | [GitHub](https://github.com/swisskyrepo/PayloadsAllTheThings) |
| **FuzzDB** | Uygulamalardaki hataları tetiklemek için kullanılan saldırı kalıpları | [GitHub](https://github.com/fuzzdb-project/fuzzdb) |
| **Assetnote Wordlists** | Otomatik taramalarla oluşturulan, sürekli güncellenen modern sözlükler | [wordlists.assetnote.io](https://wordlists.assetnote.io/) |

## 5. Resource Pool
Intruder saldırılarının **kaynak kullanımını** yönetir. Aynı anda yapılabilecek **istek sayısını** (eş zamanlı istek) ve istekler arası gecikmeyi, yani genel kaynak tüketimini kontrol etmek için tasarlanmıştır.

> [!TIP]
> Hedefte hız sınırı (rate limiting) veya hesap kilitleme varsa eş zamanlı istek sayısını düşürüp gecikme eklemek gerekir; aksi halde IP engellenebilir ya da hedef hesap kilitlenebilir.

## 6. Settings
Intruder saldırılarının çeşitli yönlerini özelleştirir: saldırının nasıl yapılacağı, zaman aşımı süreleri, HTTP başlıkları gibi ayrıntılar.

> [!TIP]
> En kullanışlı ayarlardan biri **Grep - Match**: Yanıtlarda aranacak bir metin (ör. `Invalid password`, `Hatalı parola`) eklenir; sonuç tablosunda her istek için bu metnin geçip geçmediğini gösteren bir sütun çıkar. Hata mesajını içermeyen satır, doğru parolayı gösterir.

## 7. Saldırının Başlatılması
**Positions** bölümünde hedef parametreler belirlenir, **Payloads** bölümünde veri seti yüklenir, gerekirse diğer bölümlerdeki ayarlar tamamlanır. Ardından sağ üstteki **Start attack** butonuyla saldırı başlatılır.

Saldırı penceresinde yapılan denemelerin **Request** ve **Response** bilgileri bulunur. Denenen payload'ların listesinde **HTTP durum kodu**, **yanıt boyutu (Length)** gibi bilgiler yer alır. Doğru payload'ı bulmak için yanıtlar incelenir.

Bu örnekte tüm denemeler aynı **200** durum kodunu döndürdüğü için durum kodu işe yaramamaktadır. **Yanıt boyutu farklı olan** deneme dikkat çekmiş ve doğru parola **`lifehack`** olarak tespit edilmiştir.

| Ayırt edici işaret | Neye bakılır? |
|---|---|
| **Status** | Başarılı girişte genelde `302` (yönlendirme), başarısızda `200` döner |
| **Length** | Başarılı girişin yanıtı farklı bir sayfa olduğu için boyutu diğerlerinden farklıdır |
| **Grep - Match** | Hata mesajını içermeyen yanıt |

> [!TIP]
> Sonuç tablosunda sütun başlığına (**Status** ya da **Length**) tıklayarak sıralama yapılır; farklı olan tek satır en üste ya da en alta gelir.

> [!WARNING]
> Brute-force, hedefte hesap kilitlenmesine ve hizmet aksamasına yol açabilir ve izinsiz yapıldığında suçtur. Yalnızca izinli lab ortamlarında uygula.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 5](05_Proxy.md) · ➡️ [Bölüm 7](07_Repeater.md)
