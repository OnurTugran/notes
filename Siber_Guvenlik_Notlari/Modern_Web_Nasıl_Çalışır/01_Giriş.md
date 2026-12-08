---
title: "Giriş"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - Modern Web Giriş
  - WWW ve Internet
tags:
  - siber-guvenlik
  - web
  - www
  - internet
  - web-sitesi
---

# Giriş

> 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [İstemci ve Sunucu Modeli](02_%C4%B0stemci_ve_Sunucu_Modeli.md) ▶

## 🌐 World Wide Web (WWW)
World Wide Web (WWW) veya kısaca **Web**, 1989 yılında **Tim Berners-Lee** tarafından İsviçre'deki **CERN** laboratuvarlarında bir bilgi paylaşım sistemi olarak tasarlandı.

- **Amaç:** Farklı bilgisayar sistemlerinde saklanan bilgileri kolayca erişilebilir ve yönetilebilir hale getirmek.
- **Yapı:** Hiper metin (hypertext) tabanlı bir sistemdir.
- **Sunum:** Bilgi **web sayfaları** aracılığıyla sunulur.
- **Adresleme:** Sayfalar **URL** (Uniform Resource Locator) ile adreslenir.
- İlk **web tarayıcısı** ve **web sunucusu** da Berners-Lee tarafından geliştirildi.

Bu sayede kullanıcılar, metin tabanlı bilgilere **hiper bağlantılar** üzerinden gezinerek ulaşabilir hale geldi.

---

## 🛰️ Internet
Internet, 1960'ların sonlarında **ABD Savunma Bakanlığı**'nın desteklediği **ARPANET** projesiyle başladı.

- **Başlangıç amacı:** Bir nükleer saldırı durumunda bile iletişimin sürdürülebileceği bir bilgisayar ağı kurmak.
- **Evrim:** ARPANET → akademik ve araştırma kurumları arasında bilgi paylaşımı → ticari kuruluşların katılımı → bugünkü **küresel internet**.
- **Bugün:** Dünya genelinde milyarlarca cihazı birbirine bağlayan bir **altyapı**dır.
- **Sunduğu hizmetler:** Web sayfaları, e-posta, dosya aktarımı, anlık mesajlaşma vb.

---

## ⚖️ Internet ve Web Arasındaki Farklar
Bu iki terim sıkça karıştırılır ama aynı şey değildir.

| | Internet | Web |
|---|---|---|
| **Nedir?** | Bilgisayarların birbirine bağlanıp veri alışverişi yapmasını sağlayan küresel **ağ** | Internet üzerinde çalışan, hiper metin dokümanları ve multimedya içeriklerinden oluşan bir **hizmet** |
| **Rolü** | İletişim **altyapısı** | Bu altyapı üzerinde çalışan **uygulamalardan biri** |
| **Erişim** | Birçok protokol/hizmet (e-posta, FTP, mesajlaşma, web...) | Web tarayıcıları aracılığıyla |
| **Bağımlılık** | Web olmadan da var olabilir | Internet olmadan **var olamaz** |

> [!TIP]
> **Kısaca**
> Internet = yol ağı, Web = o yollarda çalışan hizmetlerden biri.

```mermaid
flowchart TB
    I["🛰️ Internet (altyapı)"] --> W["🌐 Web (HTTP/HTML)"]
    I --> E["📧 E-posta"]
    I --> F["📁 Dosya aktarımı"]
    I --> M["💬 Anlık mesajlaşma"]
```

---

## 🖥️ Web Sitesi
Web siteleri internetin temel taşlarındandır. Şu teknolojilerle oluşturulan **web sayfalarının bir araya gelmesiyle** meydana gelir:

- **HTML** (HyperText Markup Language): Sayfanın yapısı/içeriği
- **CSS** (Cascading Style Sheets): Görünüm ve stil
- **JavaScript**: Etkileşim ve dinamik davranış

**Kullanım amaçları:** Bilgi edinme, alışveriş, sosyal medya etkileşimleri ve daha birçok işlev.

> [!NOTE]
> **İlk web sitesi**
> 1991 yılında Tim Berners-Lee tarafından yayımlandı ve World Wide Web Projesi hakkında bilgi veriyordu.

Günümüzde web siteleri çok daha karmaşık işlevlere ve **dinamik içeriklere** sahiptir; kullanıcı etkileşimini ve deneyimini zenginleştiren çeşitli teknolojilerle desteklenir.

---

## 🚀 Modern Web
Modern web, bu tarihsel gelişimin bir sonucudur. Berners-Lee'nin vizyonu:

- Bilgiye erişimi **demokratikleştirdi**,
- Dünya çapında bilgi alışverişini **kolaylaştırdı**,
- **Dijital ekonominin** gelişimini sağladı.

Web, kullanıcı ihtiyaçlarına yanıt vermek ve teknolojik yenilikleri entegre etmek için evrilmeye devam ediyor. Teknolojiler sürekli değişse de **webin temel amacı ve yapı taşları büyük ölçüde aynı kalmaktadır.**

---

## 🗓️ Zaman Çizelgesi

```mermaid
timeline
    1960'ların sonu : ARPANET (ABD Savunma Bakanlığı)
    1989 : Tim Berners-Lee, CERN'de WWW'yi tasarlar
    1991 : İlk web sitesi yayımlanır
    Günümüz : Küresel internet ve modern web
```
