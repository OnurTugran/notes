---
title: "Bölüm 6 - SSTI Araçlar ve Kaynaklar"
ana-not: "[[00_SSTI_İndeks]]"
tarih: 2026-12-26
aliases:
  - SSTI Araçları
  - Tplmap
  - SSTImap
tags:
  - siber-guvenlik
  - web
  - ssti
  - araclar
---

# Bölüm 6 - Araçlar ve Kaynaklar

> 📚 [İndeks](00_SSTI_%C4%B0ndeks.md) · ⬅️ [Bölüm 5](05_SSTI_Zafiyetli_Kod_%C3%96rnekleri.md)

> [!WARNING]
> **Yasal uyarı**
> Tarama araçlarını yalnızca kendi lab ortamında veya izinli hedeflerde çalıştır.

SSTI zafiyetlerini manuel olarak tespit etmek ve sömürmek, zafiyetin temelini anlamak için çok değerli olsa da, süreçleri hızlandırmak için kullanılabilecek çeşitli otomatize araçlar ve kaynaklar bulunmaktadır. Bu bölümde, en popüler araçlardan ve payload listelerinden bazılarını inceleyeceğiz.

## Otomatize Araçlar

### Tplmap
Tplmap, SSTI zafiyetlerini tespit etme ve sömürme konusunda uzmanlaşmış, açık kaynak kodlu bir araçtır. `sqlmap` aracına benzer bir mantıkla çalışır ve birçok farklı şablon motorunu tanıyabilir. Tespit edilen zafiyet üzerinden dosya okuma, dosya yazma ve komut çalıştırma gibi işlemleri otomatize eder.

* **Adres:** https://github.com/epinna/tplmap

**Örnek Kullanım:**

**Tplmap Kullanımı**

```bash
python tplmap.py -u "http://vulnerable-site.com/profile?name=Jules" -p name --os-shell
```

Bu komut, belirtilen URL'deki `name` parametresinde SSTI arar ve zafiyet bulursa sunucuda bir komut satırı (shell) oturumu açmaya çalışır.

Tplmap Python 2 ile yazılmıştır ve artık güncellenmemektedir. Python 3 ile çalışan devamı SSTImap (https://github.com/vladko312/SSTImap) benzer parametrelerle kullanılır (`-u`, `--os-shell`).

### Burp Suite
Burp Suite Professional, web uygulama güvenliği testleri için endüstri standardı bir araçtır. Aktif tarama (active scan) özelliği, bazı bariz SSTI zafiyetlerini otomatik olarak tespit edebilir. Ayrıca, Burp Suite'in Intruder ve Repeater gibi araçları, manuel test süreçlerini büyük ölçüde kolaylaştırır.

* **Adres:** https://portswigger.net/burp
* **Eklentiler:** Burp Suite'in BApp Store'unda, SSTI testlerini otomatize etmek veya kolaylaştırmak için geliştirilmiş çeşitli eklentiler de bulunmaktadır. (Örn: "SSTI Scanner")

## Payload Kaynakları ve Referanslar
SSTI sömürüsü, büyük ölçüde doğru payload'ı bilmeye dayanır. Farklı şablon motorları, farklı sandbox kaçış teknikleri ve farklı payload'lar gerektirir. Aşağıdaki kaynaklar, çeşitli motorlar için kapsamlı payload listeleri sunar.

### PayloadsAllTheThings
Bu GitHub reposu, web güvenliği ile ilgili hemen hemen her zafiyet türü için payload'lar içeren devasa bir koleksiyondur. SSTI bölümü, farklı şablon motorları için çok sayıda tespit, sömürü ve sandbox kaçış payload'ı içerir.

* **Adres:** https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Server%20Side%20Template%20Injection

### Template Injection Table
Bu GitHub reposu, şablon motorlarının test payload'larına verdiği yanıtları tek bir tabloda toplar. Hedefte hangi şablon motorunun çalıştığını belirlerken hızlıca göz atılabilecek bir kaynak olarak kullanışlıdır.

* **Adres:** https://github.com/Hackmanit/template-injection-table

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **SSTImap'te `-p` farklıdır:** Tplmap'te `-p` test edilecek parametreyi seçer, SSTImap'te ise proxy adresidir. SSTImap'te test noktası `*` işaretiyle gösterilir:
>
>   `python3 sstimap.py -u "http://vulnerable-site.com/profile?name=*" --os-shell`
> - **Burp Suite sürümü:** Aktif tarama yalnızca ücretli Professional sürümünde vardır. Ücretsiz Community sürümündeki [Repeater](../Burp_Suite/07_Repeater.md) elle test için yeterlidir.
> - Elle tespit adımları ve motor tanımlama tablosu: [Bölüm 2](02_SSTI_Tespit_ve_Tan%C4%B1mlama.md).

---
> 📚 [İndeks](00_SSTI_%C4%B0ndeks.md) · ⬅️ [Bölüm 5](05_SSTI_Zafiyetli_Kod_%C3%96rnekleri.md) · ➡️ [Bölüm 7](07_SSTI_Korunma_Y%C3%B6ntemleri.md)
