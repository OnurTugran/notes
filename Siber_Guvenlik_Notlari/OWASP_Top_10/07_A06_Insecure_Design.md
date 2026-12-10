---
title: "A06:2025 Insecure Design"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A06 Insecure Design
  - Insecure Design
  - Threat Modeling
  - İş Mantığı Zafiyeti
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - insecure-design
  - threat-modeling
  - business-logic
---

# A06:2025 Insecure Design

> ◀ [A05:2025 Injection](06_A05_Injection.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A07:2025 Authentication Failures](08_A07_Authentication_Failures.md) ▶

Güvenlik kontrolünün **tasarım aşamasında hiç düşünülmemesi veya yanlış tasarlanmasıdır**. [OWASP A06](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) sayfası bu kategoriyi implementation bug'dan ayırır: güvensiz tasarım, **kusursuz kodlansa bile** güvenli olmayan bir akış üretir.

Özellikle şu alanlarda önemlidir:
- İş mantığı
- Finansal işlem
- Çok kiracılı (multi-tenant) mimari
- Kullanıcı rolleri
- Rate limit ve abuse prevention
- State transition

Bir endpoint parametreli query kullanıyor, authentication doğru çalışıyor ve kod hatasız görünüyor olabilir; ancak sistem şunları **tasarım gereği** engellemiyorsa problem implementation değil **design** seviyesindedir:
- Kullanıcının indirim kuponunu sınırsız kullanması
- Fiyatı client'tan göndermesi
- Bir işlemi yanlış sırayla tamamlaması

---

## Kök Neden

- **Threat modeling** yapılmaması
- **Abuse case / misuse case** yazılmaması
- İş mantığı limitlerinin tanımlanmaması
- Güvenlik gereksinimlerinin **user story** içine girmemesi
- Kritik işlemlerde **state machine**'in açıkça tasarlanmaması
- Multi-tenant, ödeme, iade, kupon, rezervasyon gibi akışların yalnızca **mutlu yol** üzerinden düşünülmesi

---

## Implementation Bug ile Tasarım Hatası Farkı

**Implementation bug:**

```text
Gereksinim: Her kullanıcı yalnızca kendi faturasını görebilir.
Hata: Endpoint owner_id kontrolünü unutmuş.
Kategori: A01 Broken Access Control
```

**Tasarım hatası:**

```text
Gereksinim: Kampanya kodu kullanıcı başına sınırsız kullanılabilir.
Sonuç: Kullanıcı aynı kuponu binlerce kez kullanıp finansal zarar oluşturabiliyor.
Kategori: A06 Insecure Design
```

> [!NOTE]
> İlk örnekte **doğru bir güvenlik gereksinimi** vardır ama kod yanlış uygulanmıştır. İkinci örnekte **kontrol hiç tasarlanmamıştır.**
> Bkz. [A01 Broken Access Control](02_A01_Broken_Access_Control.md)

---

## İş Mantığı Saldırısı Örneği

Bir e-ticaret sistemi ödeme adımını şu sırayla işler:

```text
1. Sepet toplamını client hesaplar
2. Backend client'tan gelen total_amount değerini kabul eder
3. Ödeme sağlayıcısına bu tutar gönderilir
4. Sipariş onaylanır
```

Saldırgan request'i değiştirir:

```http
POST /checkout HTTP/1.1
Host: vulnerable-app.example
Content-Type: application/json

{
  "cart_id": "cart_8841",
  "total_amount": 1.00,
  "currency": "USD"
}
```

> [!WARNING]
> Backend sepet toplamını tekrar hesaplamıyorsa bu bir **tasarım problemidir.** Kod "doğru" çalışıyor olabilir, ancak güvenlik kontrolü **yanlış yere** konmuştur.

---

## Güvenli Tasarım Yaklaşımı

Güvenli tasarım şu sorularla başlar:

- Bu akışı **kim kötüye kullanabilir**?
- Kullanıcı **hangi değerleri değiştirebilir**?
- Hangi kararlar **client tarafına** bırakılmış?
- Hangi **state geçişleri yasak** olmalı?
- İşlem **yarıda kesilirse** sistem nasıl davranmalı?
- **Rate limit ve abuse detection** nerede uygulanmalı?
- **Tenant, rol ve sahiplik** sınırları nerede kontrol edilmeli?

---

## Threat Modeling Mini Örneği

```text
Varlık: Payment transaction
Saldırgan: Standart kullanıcı
Hedef: Ürünleri gerçek tutardan düşük ödemek
Trust boundary: Browser -> Backend API
Tehdit: Client total_amount manipülasyonu
Kontrol: Backend sepet fiyatını ürün kataloğundan tekrar hesaplar
Test: Request total_amount değiştirilir, backend sonucu reddeder
```

---

## Savunma Kontrolleri

- Güvenlik gereksinimlerini **tasarım aşamasında** yaz.
- **Threat modeling**'i kritik akışlar için zorunlu hale getir.
- **Abuse case**'leri user story'lere ekle.
- Client'tan gelen **business-critical değerlere güvenme.**
- **State machine** ve allowed transition kurallarını açıkça tanımla.
- Unit ve integration testleri **misuse case**'leri kapsayacak şekilde yaz.
- **Secure design pattern** ve **paved road** bileşenleri kullan.

> [!TIP]
> **Sonuç**
> Insecure Design bulguları scanner ile kolay bulunmaz. Bu kategori, test uzmanının **iş mantığını, rol modelini ve sistemin beklenen güvenli davranışını** anlamasını gerektirir.

---
> ◀ [A05:2025 Injection](06_A05_Injection.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A07:2025 Authentication Failures](08_A07_Authentication_Failures.md) ▶
