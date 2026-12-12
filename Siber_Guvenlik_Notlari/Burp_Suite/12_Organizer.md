---
title: "Bölüm 12 - Organizer"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Organizer
  - Organizer
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 12 - Organizer

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Organizer Nedir?
**Organizer**, test sürecinde elde edilen **bulguları, notları ve gözlemleri** düzenli bir şekilde saklamaya yardımcı olan bir araçtır. Test edilen uygulama veya sistemler hakkında toplanan bilgilerin **yönetilmesini** ve **raporlanmasını** kolaylaştırır.

> [!TIP]
> İlginç bir isteği Organizer'a almak için isteğe sağ tık → **Send to Organizer** (kısayol: **Ctrl+O**). Proxy, Repeater, Intruder sonuçları, Logger; her yerden gönderilebilir. Böylece yüzlerce satırlık HTTP history içinde kaybolmadan "sonra bakacağım" istekleri tek yerde toplarsın.

## 2. Organizer Kullanımı

### 2.1 Yeni Not Ekleme
1. **Not ekleme:** **Add note** butonuyla yeni bir not eklenir. Notlar; belirli bir bulgu hakkında ayrıntılar, uygulamanın belirli bir özelliği ya da potansiyel bir güvenlik açığı hakkında önemli bilgiler içerebilir.
2. **Detaylar:** Açılan pencerede not için bir **başlık** ve **ayrıntılar** eklenir. İstenirse not belirli bir **kategoriye** atanır; bu, sonradan notları filtrelemeyi ve yönetmeyi kolaylaştırır.

### 2.2 Sınıflandırma
Listedeki bir öğeye **sağ tıklanınca** çeşitli işlemler yapılabilir:

| İşlem | Açıklama |
|---|---|
| **Highlight** | Satırı renklendirir (ör. kırmızı = doğrulanmış açık, sarı = şüpheli) |
| **Status** | Öğeye durum atar: **New** (Yeni), **In progress** (İşlemde), **Done** (Tamamlandı) |

```mermaid
flowchart LR
    H["HTTP history / Repeater / Intruder"] -->|"Ctrl+O"| O["Organizer"]
    O --> N["New"]
    N --> P["In progress<br/>(Repeater'da test ediliyor)"]
    P --> D["Done<br/>(doğrulandı ya da elendi)"]
    D --> R["Rapor"]
```

> [!TIP]
> Organizer'ı bir yapılacaklar listesi gibi kullan: Keşif sırasında şüpheli her isteği **New** olarak gönder, test ederken **In progress** yap, sonuca göre notunu yazıp **Done**'a al. Rapor yazarken notları ve isteklerin kendisi hazır olur.

> [!NOTE]
> Community sürümünde proje kaydedilemediği için Organizer içeriği de Burp kapanınca silinir ([Bölüm 2](02_Kurulum_ve_Ba%C5%9Flarken.md)). Önemli bulguların notlarını ve isteklerini ayrıca dışarıya (ör. bu Obsidian kasasına) kaydetmek gerekir.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 11](11_Logger.md) · ➡️ [Bölüm 13](13_Extensions.md)
