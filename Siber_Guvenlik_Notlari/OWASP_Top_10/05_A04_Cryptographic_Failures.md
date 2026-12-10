---
title: "A04:2025 Cryptographic Failures"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A04 Cryptographic Failures
  - Cryptographic Failures
  - Password Storage
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - cryptography
  - tls
---

# A04:2025 Cryptographic Failures

> ◀ [A03:2025 Software Supply Chain Failures](04_A03_Software_Supply_Chain_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A05:2025 Injection](06_A05_Injection.md) ▶

Hassas verinin **eksik, zayıf veya yanlış cryptography** ile korunmasıdır. [OWASP A04](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/) sayfası bu kategorinin hassas veri ifşasına veya sistem compromise'a yol açabileceğini vurgular.

Kategori yalnızca "şifreleme kullanıldı mı?" sorusuyla sınırlı değildir. Birlikte değerlendirilenler:
- Hangi veri **hassas**?
- Veri **nerede saklanıyor**?
- Hangi **kanaldan** taşınıyor?
- Hangi **key** ile korunuyor, key nasıl **döndürülüyor**?
- Password'ler nasıl saklanıyor?
- Log/cache gibi **ikincil yüzeylerde** hassas veri kalıyor mu?

> [!WARNING]
> **Sessiz hata**
> Yanlış cryptography uygulaması çoğu zaman uygulamanın çalışmasını bozmaz; sistem normal görünürken veri sessizce korunmasız kalabilir.

---

## Kök Neden

Genellikle algoritmanın bilinmemesinden değil, **yanlış yerde, yanlış amaçla veya eksik uygulanmasından** kaynaklanır. Yaygın hatalar:

- Hassas veriyi **plaintext** saklamak
- Password'leri encryption veya **hızlı hash** ile saklamak
- **MD5 veya SHA1** gibi zayıf hash kullanmak
- TLS'i yanlış yapılandırmak veya **HTTP fallback** bırakmak
- Secret key'i **source code içine** koymak
- Aynı key'i tüm ortam ve tenant'larda kullanmak
- Random değerler için **CSPRNG yerine tahmin edilebilir PRNG** kullanmak
- Encryption yapıp **integrity doğrulaması** yapmamak
- Cache veya log içinde hassas veri bırakmak

---

## Password Storage Hatası

**Savunmasız örnek:**

```python
password_hash = hashlib.sha256(password.encode()).hexdigest()
db.save_user(username, password_hash)
```

Bu yaklaşım hızlıdır ve **offline brute-force** saldırılarına karşı zayıftır. Password saklama için **salt ve work factor** içeren adaptive algoritmalar kullanılmalıdır.

**Savunmalı yaklaşım:**

```python
from argon2 import PasswordHasher

ph = PasswordHasher()
password_hash = ph.hash(password)
db.save_user(username, password_hash)
```

---

## Sensitive Data Kararı

Her veri aynı seviyede korunmaz. Önce **veri sınıflandırması** yapılmalıdır:

- Kimlik bilgileri ve session token
- Password ve recovery token
- Kredi kartı veya ödeme bilgisi
- Sağlık verisi
- Kişisel veri
- Ticari sır
- API key ve signing key

> [!NOTE]
> Sınıflandırma yapılmadan "encrypt everything" demek pratikte yetersizdir. Şunlar ayrı ayrı belirlenmelidir:
> - Hangi veri **saklanmamalı**
> - Hangisi **tokenization** ile tutulmalı
> - Hangisi **at-rest encryption** gerektirir
> - Hangisi sadece **memory içinde kısa süreli** bulunmalı

---

## TLS ve Transport Güvenliği

Tüm hassas trafik TLS ile korunmalıdır, ancak TLS'in varlığı tek başına yeterli değildir:

- Eski protokol ve zayıf cipher desteği kapatılmalı
- **HSTS** uygulanmalı
- Certificate chain doğrulanmalı
- Internal **service-to-service** trafik de korunmalı
- Sensitive response **cache edilmemeli**

Örnek güvenli header:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Pragma: no-cache
```

---

## Test Yaklaşımı

Cryptographic failure testinde şu sorular sorulur:

- Hassas veri **nerede saklanıyor** ve nasıl korunuyor?
- Password hash algoritması **adaptive** mi?
- **Key management** nasıl yapılıyor?
- Secret değerleri repository, image, log veya **crash dump** içinde var mı?
- TLS konfigürasyonu güncel mi?
- Encryption yanında **integrity** kontrolü var mı?
- Token ve reset linkleri yeterli **entropy**'ye sahip mi?

---

## Savunma Kontrolleri

- Hassas veriyi **gerekmiyorsa saklama.**
- Password için **Argon2, scrypt, bcrypt veya PBKDF2** gibi adaptive hashing kullan.
- Secret değerlerini **secret manager** içinde tut.
- **Key rotation** ve environment separation uygula.
- At-rest ve in-transit encryption gereksinimlerini **veri sınıfına göre** belirle.
- **Authenticated encryption** kullan.
- Sensitive response'larda **cache'i kapat.**

> [!TIP]
> **Sonuç**
> Cryptography hataları çoğu zaman sessizdir. Uygulama çalışıyor gibi görünür, ancak veri çalındığında veya token tahmin edildiğinde gerçek etki ortaya çıkar.

---
> ◀ [A03:2025 Software Supply Chain Failures](04_A03_Software_Supply_Chain_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A05:2025 Injection](06_A05_Injection.md) ▶
