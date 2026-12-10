---
title: "A10:2025 Mishandling of Exceptional Conditions"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A10 Mishandling of Exceptional Conditions
  - Exceptional Conditions
  - Fail Open
  - Fail Closed
  - Error Handling
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - error-handling
  - fail-open
  - fail-closed
---

# A10:2025 Mishandling of Exceptional Conditions

> ◀ [A09:2025 Security Logging and Alerting Failures](10_A09_Security_Logging_and_Alerting_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md)

OWASP Top 10 ile gelen **yeni kategorilerden biridir**. Resmi [OWASP A10](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/) sayfası bu kategoriyi şu durumların güvenlik açığına dönüşmesi olarak açıklar:
- Abnormal condition
- Improper error handling
- Logical error
- **Failing open**

Uygulama yalnızca normal akışta değil, **hata ve beklenmeyen durumlarda da güvenli davranmalıdır.** Şu durumlarda sistemin ne yapacağı bir **güvenlik kararıdır**:
- Database bağlantısı kesildiğinde
- Yetki servisi cevap vermediğinde
- Ödeme işlemi yarıda kaldığında
- Dosya upload işlemi exception ürettiğinde
- Eksik parametre geldiğinde

> [!WARNING]
> Yanlış karar verildiğinde şunlar oluşabilir: bilgi sızıntısı, **fail open authorization**, transaction tutarsızlığı veya denial of service.

---

## Kök Neden

Uygulama beklenmeyen durumla karşılaştığında **güvenli, tutarlı ve izlenebilir** şekilde davranmalıdır. Mishandling şu durumlarda oluşur:

- Exception yakalanmaz ve uygulama **bilinmeyen state**'e geçer
- Hata kullanıcıya **stack trace** olarak döner
- Yetki kontrol servisi hata verdiğinde işlem **izinli sayılır**
- Transaction yarıda kalır ve **rollback** yapılmaz
- Resource cleanup yapılmaz ve **DoS** oluşur
- Missing parameter durumunda **güvenli olmayan default** değer kullanılır
- Error rate artışı loglanmaz veya alert üretmez

---

## Failing Open Örneği

**Savunmasız authorization wrapper:**

```python
def can_access(user, resource):
    try:
        return policy_service.check(user.id, resource.id)
    except Exception:
        return True
```

Policy servisi hata verdiğinde erişim izni vermek **fail open** davranışıdır. Güvenli varsayılan **fail closed** olmalıdır:

```python
def can_access(user, resource):
    try:
        return policy_service.check(user.id, resource.id)
    except Exception:
        log_security_event("policy_check_failed", user.id, resource.id)
        return False
```

> Yetki kontrolünün kendisi için: [A01 Broken Access Control](02_A01_Broken_Access_Control.md)

---

## Verbose Error Disclosure

**Savunmasız response:**

```http
HTTP/1.1 500 Internal Server Error
Content-Type: text/plain

DatabaseError: password authentication failed for user "billing_admin"
Connection string: postgresql://billing_admin:secret@10.0.3.20/billing
```

**Güvenli response:**

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "error": "request_failed",
  "request_id": "req_91ab"
}
```

Detaylı hata **server tarafında güvenli loglanmalı**, kullanıcıya ise **request ID ile genel mesaj** dönmelidir. (Debug çıktısı sızıntısı için bkz. [A02 Security Misconfiguration](03_A02_Security_Misconfiguration.md).)

---

## Transaction Hatası

Finansal işlemde üç adım olduğunu düşünelim:

```text
1. Kaynak hesaptan para düş
2. Hedef hesaba para ekle
3. İşlem kaydını oluştur
```

İkinci adım başarısız olduğunda birinci adım **rollback edilmezse** sistem tutarsız state'e geçer. Saldırgan network kesintisi, timeout veya paralel isteklerle bu **abnormal state**'i tetiklemeye çalışabilir.

---

## Savunma Kontrolleri

- Kritik akışlarda **fail closed** davranışını varsayılan yap.
- **Centralized exception handling** kullan.
- Kullanıcıya **genel hata mesajı ve request ID** dön.
- Detaylı hata bilgisini **güvenli logla.**
- **Transaction boundary ve rollback** davranışını açıkça tanımla.
- Resource cleanup için `finally` / `defer` benzeri mekanizmalar kullan.
- **Rate limit, quota ve timeout** değerleriyle resource exhaustion riskini azalt.
- **Error spike** ve repeated exception durumlarında alert üret. Bkz. [A09 Logging and Alerting](10_A09_Security_Logging_and_Alerting_Failures.md)

> [!TIP]
> **Sonuç**
> Bu kategori "hata olduğunda ne olur?" sorusunu güvenlik sorusu haline getirir. Güvenli sistem yalnızca normal akışta değil, **beklenmeyen durumda da** doğru davranmalıdır.

---
> ◀ [A09:2025 Security Logging and Alerting Failures](10_A09_Security_Logging_and_Alerting_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md)
