---
title: "Giriş: Dizin Tarama, İçerik Keşfi ve Fuzzing"
ana-not: "[[00_Dizin_Tarama_Indeks]]"
tarih: 2026-12-09
aliases:
  - Dizin Tarama Giriş
  - Gobuster
  - ffuf
  - dirb
  - feroxbuster
  - Wordlist
  - SecLists
tags:
  - siber-guvenlik
  - dizin-tarama
  - web-hacking
  - fuzzing
  - gobuster
  - ffuf
  - feroxbuster
  - temel
---

# Giriş: Dizin Tarama, İçerik Keşfi ve Fuzzing

> 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Manuel Keşif](02_Manuel_Kesif.md) ▶

Dizin tarama, sızma testi süreçlerinde önemli veriler sunabilir; bir sisteme erişim sağlamanın yolu buradan geçiyor bile olabilir. Güvenlik uzmanlarının web uygulamalarında **gizli veya unutulmuş dosyaları, dizinleri ve zafiyet içeren konfigürasyon hatalarını** keşfetmesini sağlar. Çoğu zaman ihlal edilebilir noktaları belirlemek için **ilk adımlardan biridir.**

Bu bölümde dizin tarama, içerik keşfi ve fuzzing terminolojisine değinip gerekli araç ve tekniklere bakacağız.

---

## Temel Kavramlar

### Dizin Tarama
Bir web sitesinin **dizin yapısını keşfetmeye** yönelik tekniktir. Güvenlik açıklarını tespit etmek amacıyla yapılır, genellikle hackerlar tarafından zararlı amaçlarla da kullanılır. Web uygulamalarındaki gizli dosya ve dizinleri ortaya çıkarır.

### İçerik Keşfi
Web uygulamalarında **bilgi toplama sürecinin** bir parçasıdır. Belirli bir hedefe yönelik olarak gizli veya unutulmuş sayfaları, dosyaları ve diğer kaynakları keşfetmeye yöneliktir.

### Fuzzing
Yazılımdaki zafiyetleri bulma tekniğidir. **Beklenmedik veya hatalı verilerin** bir program veya sisteme gönderilmesine dayanır. Uygulamanın nasıl davrandığını ve potansiyel güvenlik açıklarının nerede olabileceğini gösterir.

Örnekler:
- Sık kullanılan dosya adlarından oluşan listeyi sırayla deneyip hangilerinin sitede bulunduğunu kontrol etmek
- Bir giriş formuna rastgele girdilerle fuzzing yaparak uygulamanın davranışını görmek

Yazılıma çok sayıda farklı girdi (kelime listesindeki değerler ya da rastgele üretilmiş veriler) gönderilir, ardından **yazılımın bu girdilere nasıl tepki verdiği gözlemlenir.**

---

## Wordlist

Dizin ve sayfa taramasında yaygın kelimelerden oluşan **wordlist**'ler kullanılır. Yaklaşım, parola **sözlük saldırılarına (dictionary attack)** benzer.

> [!NOTE]
> **Sınırı**
> Bu listeler rastgele karakterlerden oluşan veya benzersiz isimli sayfa/dizinleri bulmada başarısız olur, ama genellikle bir sitenin dizin yapısının **büyük çoğunluğunu** ortaya çıkarır.

Listeleri sıfırdan oluşturmak yerine yayınlanmış kapsamlı wordlist'ler kullanılır. En popülerleri GitHub'daki **SecLists** deposunda toplanmıştır. Depo fuzzing türlerine göre düzenlenmiş listeler barındırır, yaygın parolaları da içerir.

**Çalışma makinesinde yol:**

```text
/root/Desktop/misc/SecLists
```

Başlangıç için önerilen liste:

```text
/root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt
```

Yaklaşık **4.700 satırlık** bu liste en sık karşılaşılan dizin ve dosya adlarını içerir, tarama kısa sürer. Eğitimdeki örnekler ve sınav soruları da bu listeyle çözülebilir.

---

## Thread Sayısı

Gobuster, ffuf ve feroxbuster aynı anda birden fazla istek (thread) gönderir.

- Araçların **varsayılan değerleri** laboratuvarlar için yeterlidir.
- `-t` ile artırmak taramayı çoğu zaman hızlandırmaz; hedef yavaşlar ve fazla istekler **`429 Too Many Requests`** ile geri çevrilebilir.
- Bu yüzden örneklerde thread sayısı değiştirilmiyor.

> [!TIP]
> **Feroxbuster ve 429**
> Feroxbuster bulduğu dizinleri aynı anda taradığı için çıktıda 429 görürsek `--scan-limit 1` ile dizinleri **tek tek** taratabiliriz.

---

## Araçlar

### gobuster

Go dili ile yazılmış, komut satırı tabanlı bir dizin tarama aracıdır.

- **Avantajı:** Hızı ve iyi eşzamanlılık (birden fazla iş parçacığı) desteği.
- **Dezavantajı:** **Rekürsif** dizin taramasını desteklemez.

Brute-force ile şunları tespit etmek için kullanılır:
- Web sitelerindeki URI'ler (dizinler ve sayfalar)
- DNS alt alan adları (wildcard desteği var)
- Hedef web sunucularındaki sanal bilgisayar adları (vhost)
- Açık Amazon S3 bucket'ları
- Açık Google Cloud bucket'ları
- TFTP sunucuları

**Çalışma modları:**

| Mod | Açıklama |
|---|---|
| `dir` | Klasik dizin kaba kuvvet modu. Belirli dizin ve dosyaları hızlıca keşfeder. |
| `dns` | DNS alt alanları üzerinde kaba kuvvet. Hedef alan adı için potansiyel alt alanları belirler. |
| `s3` | Açık S3 bucket'larını enumerate etme, varlıkları ve bucket'ları kontrol etme. |
| `gcs` | Açık Google Cloud bucket'larını enumerate etme. |
| `vhost` | Sanal bilgisayar adları üzerinde brute-force. DNS brute-forcing'den farklı bir yaklaşımdır. |
| `fuzz` | Temel fuzzing işlemleri. `FUZZ` anahtar kelimesi ile belirli bir yerde tarama yapılabilir. |
| `tftp` | TFTP dosyaları üzerinde kaba kuvvet. |

```bash
gobuster [mode] [options]
```

### ffuf

**FFUF (Fuzz Faster U Fool)**, fuzzing işlemini otomatize eden, Go ile geliştirilmiş açık kaynaklı ve ücretsiz bir araçtır. Web uygulamalarındaki zafiyetleri bulmak için tasarlanmıştır.

- Çeşitli payload'lar içeren **büyük miktarda istek** gönderir.
- Gelen yanıtları analiz edip hangi yöntemlerin işe yaradığını bildirir.
- Hızlı ve esnektir; fuzzing girdilerini ve isteklerin parametrelerini belirlememize olanak tanır.

**Uygulama alanları:**
- Dizin keşfi
- Sanal bilgisayar (vhost) keşfi
- GET parametresine fuzzing
- POST verisine fuzzing

```bash
ffuf -u http://target.com/FUZZ -w <wordlist>
```

### dirb

Dosya, dizin ve sayfaları tarayan bir dizin tarama aracıdır. Çalışma makinesinde de bulunan, ücretsiz ve açık kaynaklı bir programdır.

- Yönetici sayfaları, yedek dosyalar ve yapılandırma dosyaları gibi **tipik web sunucu klasörlerini ve dosyalarını** tespit eder.
- Sunucuya HTTP sorguları gönderip yanıtları analiz ederek varlığı belirler.
- Dahili wordlist'i yaklaşık **4.600 kelime** içerir.

```bash
dirb <url_base> [<wordlist_file(s)>] [options]
```

### feroxbuster

Gizli dizin ve dosyaları keşfetmek için tasarlanmış, **Rust** ile yazılmış güçlü ve hızlı bir araçtır.

- Brute-force, **rekürsif tarama** ve wordlist tabanlı keşif tekniklerini kullanır.
- İş parçacığı sayısı, wordlist, user-agent ve çerez gibi seçenekler belirlenebilir.

```bash
feroxbuster -u <url> -w <wordlist>
```

---

## Araç Karşılaştırması

| Araç | Dil | Öne çıkan özellik |
|---|---|---|
| gobuster | Go | Hızlı, çok modlu (dir, dns, vhost, s3...); rekürsif **değil** |
| ffuf | Go | `FUZZ` ile esnek fuzzing (dizin, vhost, GET/POST parametresi) |
| dirb | C | Dahili ~4.600 kelimelik wordlist, basit kullanım |
| feroxbuster | Rust | Rekürsif tarama, hızlı |

---
> 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Manuel Keşif](02_Manuel_Kesif.md) ▶
