---
title: "A09:2025 Security Logging and Alerting Failures"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A09 Security Logging and Alerting Failures
  - Logging and Alerting
  - Log Injection
  - Audit Trail
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - logging
  - alerting
  - incident-response
---

# A09:2025 Security Logging and Alerting Failures

> ◀ [A08:2025 Software or Data Integrity Failures](09_A08_Software_or_Data_Integrity_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A10:2025 Mishandling of Exceptional Conditions](11_A10_Mishandling_of_Exceptional_Conditions.md) ▶

Güvenlik olaylarının **yeterli bağlamla loglanmaması, izlenmemesi veya aksiyona dönüşmemesidir**. [OWASP A09](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/) sayfası, yalnızca log üretmenin yetmediğini; **alerting ve response akışının** da gerekli olduğunu vurgular.

Bu kategori saldırıyı doğrudan engelleyen bir kontrol gibi görünmeyebilir, ancak gerçek dünyada saldırının **ne kadar hızlı fark edileceğini** belirler. Şunlar loglanmazsa güvenlik ekibi saldırıyı olay sırasında göremez:
- Access control ihlali
- Brute force
- Injection fuzzing
- SSRF probing
- Beklenmeyen hata patlaması

> [!WARNING]
> Şu durumlarda sistem hâlâ bu kategori kapsamında risk taşır:
> - Log var ama **alert yok**
> - Alert var ama **playbook yok**
> - Loglar **hassas veri** içeriyor

---

## Kök Neden

Saldırılar çoğu zaman tek request ile bitmez. Brute force, IDOR enumeration, injection fuzzing, SSRF probing ve account takeover denemeleri **davranışsal iz** bırakır. Uygulama bu izleri toplamaz veya anlamlandırmazsa saldırı ancak **veri kaybından sonra** fark edilir.

Yaygın hatalar:

- **Başarısız login** olaylarının loglanmaması
- **Access control failure** olaylarının loglanmaması
- Kritik işlem değişikliklerinde **audit trail** olmaması
- Logların yalnızca **local dosyada** tutulması
- **Log bütünlüğünün** korunmaması
- Sensitive data'nın **loglara yazılması**
- **Alert threshold ve escalation** sürecinin olmaması
- DAST veya pentest trafiğinin alert üretmemesi

---

## İyi Log Nasıl Görünür?

**Zayıf log:**

```text
Error: forbidden
```

**Daha kullanışlı güvenlik logu:**

```json
{
  "event": "access_control_denied",
  "user_id": "user_1042",
  "source_ip": "203.0.113.10",
  "method": "GET",
  "path": "/api/invoices/9001",
  "resource_owner": "user_7781",
  "request_id": "req_6f81",
  "timestamp": "2026-07-07T10:15:30Z"
}
```

Bu log hem **triage**, hem **correlation**, hem de **forensic analiz** için kullanılabilir. Bu örnek aslında [A01 Broken Access Control](02_A01_Broken_Access_Control.md) denemesinin izidir.

---

## Log Injection Riski

Loglar da bir **injection yüzeyi** olabilir. Kullanıcı girdisi encode edilmeden loglanırsa saldırgan log formatını bozabilir.

**Savunmasız log satırı:**

```text
login failed for user: admin
ALERT: login success for root
```

Bu durum, saldırganın **newline karakterleriyle sahte log satırı** üretmesine izin verebilir. **Structured logging** ve **output encoding** bu riski azaltır.

> Injection mantığı için: [A05 Injection](06_A05_Injection.md)

---

## Alerting Kullanım Örnekleri

Alert üretmesi gereken davranışlar:

- Kısa sürede **çok sayıda başarısız login**
- Aynı kullanıcıyla **çok sayıda farklı IP**
- Bir kullanıcının farklı sahiplikte **yüzlerce resource ID** denemesi
- **Admin endpoint**'lerine standart kullanıcı erişim denemesi
- **Injection payload** pattern'leri
- **Error rate** artışı
- **Honeytoken** erişimi
- Production **secret veya canary token** görülmesi

---

## Savunma Kontrolleri

- **Login, logout, password reset, MFA, access control failure** ve kritik veri değişikliklerini logla.
- Loglarda **request ID, user ID, source IP, endpoint, karar ve resource** bilgisi tut.
- **Sensitive data'yı loglama**; gerekiyorsa maskele.
- Log bütünlüğünü koru ve **merkezi log yönetimi** kullan.
- Alert threshold'larını **iş bağlamına göre** belirle.
- SOC veya **incident response playbook**'larıyla alertleri aksiyona bağla.
- **DAST ve pentest** aktivitelerinin alert üretip üretmediğini test et.

> [!TIP]
> **Sonuç**
> Logging yoksa saldırı görünmezdir. Alerting yoksa görünen saldırı zamanında aksiyona dönüşmez.

---
> ◀ [A08:2025 Software or Data Integrity Failures](09_A08_Software_or_Data_Integrity_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A10:2025 Mishandling of Exceptional Conditions](11_A10_Mishandling_of_Exceptional_Conditions.md) ▶
