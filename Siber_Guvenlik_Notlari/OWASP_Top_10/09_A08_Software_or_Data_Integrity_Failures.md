---
title: "A08:2025 Software or Data Integrity Failures"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A08 Software or Data Integrity Failures
  - Integrity Failures
  - Insecure Deserialization
  - SRI
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - integrity
  - deserialization
  - sri
---

# A08:2025 Software or Data Integrity Failures

> ◀ [A07:2025 Authentication Failures](08_A07_Authentication_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A09:2025 Security Logging and Alerting Failures](10_A09_Security_Logging_and_Alerting_Failures.md) ▶

Kodun, güncellemelerin, serialized verinin veya kritik verinin **bütünlüğünün doğrulanmadan güvenilir kabul edilmesidir**. [OWASP A08](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/) sayfası bu kategoriyi, [A03 supply chain](04_A03_Software_Supply_Chain_Failures.md) riskinden daha düşük seviyedeki **trust boundary ve integrity doğrulama hataları** olarak açıklar.

Odak soru "kaynak güvenilir mi?" değil, şudur:

> [!NOTE]
> **Bu veri veya yazılım parçası beklenen kaynaktan geldi mi ve değiştirilmediği doğrulandı mı?**

Şunlar imza, hash, server-side lookup veya başka bir integrity kontrolü olmadan güvenilir kabul edildiğinde saldırgan sistemin güven kararlarını **veri manipülasyonu** ile değiştirebilir:
- Client-side state
- Serialized object
- Update paketi
- CDN script'i
- Plugin
- Cookie
- Build artifact'ı

---

## Kök Neden

Kategori şu varsayımlardan doğar:

- "Bu update güvenilir kaynaktan geliyordur."
- "Bu serialized object kullanıcı tarafından değiştirilemez."
- "Bu CDN script'i her zaman aynı içeriktedir."
- "Bu cookie client tarafında değişse bile önemli değildir."
- "Bu artifact doğru build'den gelmiştir."

> [!WARNING]
> Güvenlikte trust, doğrulama olmadan **varsayılmaz.**

---

## Insecure Deserialization

Uygulama kullanıcıdan gelen serialized state'i doğrulamadan işlerse saldırgan **object graph'i** değiştirebilir.

**Savunmasız akış:**

```http
POST /cart/restore HTTP/1.1
Host: vulnerable-app.example
Content-Type: application/json

{
  "state": "rO0ABXNyABFjb20uZXhhbXBsZS5DYXJ0..."
}
```

Backend bu veriyi **imza veya bütünlük kontrolü olmadan** deserialize ederse şunlar oluşabilir:
- Yetkisiz state değişimi
- Privilege escalation
- Bazı platformlarda **remote code execution**

---

## Client-Side State Manipülasyonu

**Savunmasız cookie:**

```http
Cookie: user={"id":42,"role":"user","discount":10}
```

**Saldırgan cookie'yi değiştirir:**

```http
Cookie: user={"id":42,"role":"admin","discount":90}
```

Backend bu değeri imza, session lookup veya server-side state ile doğrulamıyorsa **data integrity failure** oluşur.

---

## Güvenli Yaklaşım

Kritik state mümkünse **server tarafında** tutulmalıdır. Client tarafında tutulması gerekiyorsa **imzalanmalı ve kapsamı dar** olmalıdır.

```http
Set-Cookie: session=opaque_random_id; HttpOnly; Secure; SameSite=Lax
```

Server, `opaque_random_id` ile state'i kendi veritabanından okur. Client `role`, `discount` veya `permission` gibi kritik değerleri **belirleyemez.**

---

## Third-Party Script Riski

Harici script güvenilir kabul edildiğinde, o script'in compromise olması **kullanıcı oturumlarını** etkileyebilir. Kritik sayfalarda üçüncü taraf script kullanımı sınırlanmalı; **Subresource Integrity (SRI)** ve **Content Security Policy (CSP)** gibi kontroller değerlendirilmelidir.

```html
<script
  src="https://cdn.example/library.min.js"
  integrity="sha384-EXAMPLE_HASH"
  crossorigin="anonymous">
</script>
```

---

## Savunma Kontrolleri

- Yazılım ve veri artifact'larını **digital signature veya integrity check** ile doğrula.
- **Unsigned serialized data**'yı trust boundary dışından kabul etme.
- Client tarafında **kritik state tutma.**
- CI/CD pipeline ve artifact promotion akışını bütünlük kontrolleriyle koru.
- Third-party script kullanımını azalt ve **CSP** uygula.
- Auto-update mekanizmalarında **imza doğrulaması** yap.
- Cookie, JWT ve token içeriklerinde **scope, expiry ve signature** kontrollerini zorunlu kıl.

> [!TIP]
> **Sonuç**
> Bu kategori şu soruyu merkeze alır: **"Veri nereden geldi ve gerçekten değiştirilmediğini nereden biliyoruz?"**

---
> ◀ [A07:2025 Authentication Failures](08_A07_Authentication_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A09:2025 Security Logging and Alerting Failures](10_A09_Security_Logging_and_Alerting_Failures.md) ▶
