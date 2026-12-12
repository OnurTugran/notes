---
title: "Bölüm 1 - Giriş"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Suite Giriş
  - Burp Suite Sürümleri
  - Burp Suite Araçları
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 1 - Giriş

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Burp Suite Nedir?
**PortSwigger** tarafından geliştirilen ve **Java** ile yazılan **Burp Suite**, 2003 yılında **Burp v1.0** olarak piyasaya sürüldü. Web uygulamalarındaki güvenlik açıklarını tespit etmek için kullanılan bu araç, on binlerce kurum ve uzman tarafından tercih edilen en popüler araçlardan biri oldu.

Grafik arayüzün yanı sıra terminal üzerinden erişim imkânı da sunar. Temel işlevi, **web tarayıcısı ile sunucu arasındaki HTTP/HTTPS trafiğini yakalamak ve değiştirmektir**. Bu yöntem web uygulaması güvenlik testlerinde sıklıkla kullanılır. Burp Suite, güvenlik açıklarının **tespit edilmesinden sömürülmesine** kadar olan süreci destekler.

```mermaid
flowchart LR
    T["Tarayıcı"] -->|"istek"| B["Burp Suite<br/>(proxy)"]
    B -->|"istek (gerekirse değiştirilmiş)"| S["Sunucu"]
    S -->|"yanıt"| B
    B -->|"yanıt"| T
```

> [!NOTE]
> Burp'ün yakalayıp değiştirdiği istek ve yanıtların yapısı (method, başlık, gövde, durum kodu) için: [Hypertext Transfer Protocol (HTTP)](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/04_Hypertext_Transfer_Protocol_HTTP.md)

## 2. Sürümler
PortSwigger, ihtiyaca göre üç farklı Burp Suite sürümü sunar: **Community**, **Professional** ve **Enterprise**. Community sürümü diğer ikisine göre daha az özelliğe sahiptir ve güvenlik testine yeni başlayanlar için uygun bir başlangıç noktasıdır.

| | Community | Professional | Enterprise (Burp Suite DAST) |
|---|---|---|---|
| **Ücret** | Ücretsiz | Ücretli | Ücretli |
| **Kimin için?** | Yeni başlayanlar | Deneyimli kullanıcılar, sızma testçileri | Büyük ölçekli kuruluşlar |
| **Temel araçlar** (Proxy, Repeater, Decoder...) | ✅ | ✅ | ✅ |
| **Otomatik tarama (Scanner)** | ❌ | ✅ | ✅ |
| **Intruder** | Yavaşlatılmış | Tam hız | ✅ |
| **Collaborator** | ❌ | ✅ | ✅ |
| **Raporlama** | ❌ | ✅ | ✅ |
| **Planlı taramalar, çok kullanıcı, merkezi yönetim** | ❌ | ❌ | ✅ |

### 2.1 Burp Suite Community
Burp Suite'in **ücretsiz** sürümüdür ve temel güvenlik test araçlarına erişim sağlar. Otomatik tarama gibi ileri düzey özellikler sunmasa da güvenlik testine yeni başlayanlar için önerilir.

Bu sürüm; Target, Proxy, Intruder, Repeater, Sequencer, Decoder, Comparer, Logger, Organizer ve Extensions gibi araçları içerir.

> [!CAUTION]
> Kaynak metin Collaborator'ı Community araçları arasında sayıyor, ama araç açıklamasında Professional gerektirdiğini söylüyor. Doğrusu ikincisi: **Collaborator Community sürümünde yoktur**, Professional gerektirir.

### 2.2 Burp Suite Professional
Daha deneyimli kullanıcılar için tasarlanmış **ücretli** sürümdür. Community'nin tüm özelliklerini kapsar; ek olarak **otomatik güvenlik taraması**, gelişmiş tarama motoru, detaylı analiz ve **raporlama** araçları ve Intruder'ın **tam erişimli** sürümünü sunar.

### 2.3 Burp Suite Enterprise
Büyük ölçekli kuruluşların ihtiyaçları için geliştirilmiş **ücretli** sürümdür. Professional'ın tüm özelliklerine ek olarak:
- Otomatik taramaların **planlanması**
- Birden fazla kullanıcı için **eş zamanlı tarama**
- Geniş çaplı testler için **merkezi yönetim arayüzü**

Bu özellikler, büyük ekiplerin ve organizasyonların güvenlik testlerini ölçeklendirme ve yönetme ihtiyacına cevap verir.

> [!NOTE]
> PortSwigger, Enterprise Edition'ın adını 2025'te **Burp Suite DAST** olarak değiştirdi. Ürün aynı; isim, bunun Professional'ın bir lisans seviyesi değil, ayrı bir otomatik tarama (DAST) platformu olduğunu daha net anlatmak için değiştirildi.

## 3. Araçların Özellikleri ve İşlevleri

| Araç | İşlevi | Not |
|---|---|---|
| **Target** | Web uygulamaları ve sunucuların hedef yapılandırmasını (kapsam, site haritası) yönetir ve düzenler | |
| **Proxy** | Tarayıcı ve sunucu arasındaki trafiği **durdurmak, incelemek ve değiştirmek** için kullanılır | Burp'ün kalbi |
| **Intruder** | Özelleştirilmiş saldırılarla zafiyetleri **otomatik** test eder; özellikle **fuzzing** ve **brute-force** için | Community'de yavaş |
| **Repeater** | Belirli istekleri **manuel olarak değiştirip tekrar göndererek** detaylı test yapılmasını sağlar | |
| **Collaborator** | Harici sistemlerle etkileşime geçerek zor tespit edilen açıkları (ör. out-of-band) belirler | Professional gerektirir |
| **Sequencer** | Oturum tokenleri gibi verilerin **rastgeleliğini** analiz eder | |
| **Decoder** | Kodlanmış verileri çözer, gerekirse yeniden kodlar (URL, Base64, HTML, Hex...) | |
| **Comparer** | İki parça veri veya trafik arasındaki **farkları** karşılaştırır | |
| **Logger** | Burp Suite üzerinden geçen tüm trafik ve olayları **kaydeder** | |
| **Organizer** | Proje içindeki bilgi ve verileri (ilginç istekler, notlar) düzenler ve yönetir | |
| **Extensions** | Burp'ün işlevselliğini **eklentilerle** genişletir (BApp Store) | |

> [!TIP]
> Collaborator'ın kullanıldığı out-of-band (OAST) testlere örnek: [Out-of-Band (OAST) SQL Injection](../Web_Hacking/01.5_Out-of-Band_OAST.md). Önceki konuda elle yapılan işlerin Burp karşılıkları: `curl -I` ile başlık okuma → **Proxy/Repeater**, `gobuster` ile brute force → **Intruder**, çerez değerini değiştirme → **Proxy/Repeater**.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ➡️ [Bölüm 2](02_Kurulum_ve_Ba%C5%9Flarken.md)
