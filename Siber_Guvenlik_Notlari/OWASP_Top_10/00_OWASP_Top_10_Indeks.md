---
title: "OWASP Top 10 (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-09
aliases:
  - OWASP Top 10
  - OWASP
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - moc
---

# OWASP Top 10

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> OWASP Top 10:2025 kategorileri, her biri ayrı bölümde: risk, kök neden, örnek HTTP davranışı, test kanıtları ve savunma kontrolleri.

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli laboratuvar ve hedeflerde uygula.

| Not                                                                             | İçerik                                                                                  |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| [Giriş: OWASP ve Top 10](01_Giris_OWASP_Top_10.md)                              | OWASP nedir, Top 10 geçmişi, 2025 listesi ve değişiklikler, temel kavramlar             |
| [A01: Broken Access Control](02_A01_Broken_Access_Control.md)                   | IDOR, tenant isolation, SSRF'in A01'e dahil olması, test yaklaşımı, savunma kontrolleri |
| [A02: Security Misconfiguration](03_A02_Security_Misconfiguration.md)           | Debug modu, default hesaplar, security header'lar, IaC, hardening                       |
| [A03: Software Supply Chain Failures](04_A03_Software_Supply_Chain_Failures.md) | Dependency, CI/CD, SBOM, artifact imzalama, tedarik zinciri riskleri                    |
| [A04: Cryptographic Failures](05_A04_Cryptographic_Failures.md)                 | Password hashing, TLS, key yönetimi, veri sınıflandırması                               |
| [A05: Injection](06_A05_Injection.md)                                           | SQL, command injection, XSS, parametreli sorgu, output encoding                         |
| [A06: Insecure Design](07_A06_Insecure_Design.md)                               | İş mantığı, threat modeling, abuse case, state machine                                  |
| [A07: Authentication Failures](08_A07_Authentication_Failures.md)               | Credential stuffing, username enumeration, session fixation, MFA                        |
| [A08: Software or Data Integrity Failures](09_A08_Software_or_Data_Integrity_Failures.md) | Insecure deserialization, client-side state, SRI, imza doğrulama |
| [A09: Security Logging and Alerting Failures](10_A09_Security_Logging_and_Alerting_Failures.md) | Güvenlik logu, log injection, alerting, audit trail |
| [A10: Mishandling of Exceptional Conditions](11_A10_Mishandling_of_Exceptional_Conditions.md) | Fail open / fail closed, verbose hata, transaction rollback, exception handling |

## 2025 Kategorileri

| Kod | Kategori |
|---|---|
| A01 | [Broken Access Control](02_A01_Broken_Access_Control.md) |
| A02 | [Security Misconfiguration](03_A02_Security_Misconfiguration.md) |
| A03 | [Software Supply Chain Failures](04_A03_Software_Supply_Chain_Failures.md) |
| A04 | [Cryptographic Failures](05_A04_Cryptographic_Failures.md) |
| A05 | [Injection](06_A05_Injection.md) |
| A06 | [Insecure Design](07_A06_Insecure_Design.md) |
| A07 | [Authentication Failures](08_A07_Authentication_Failures.md) |
| A08 | [Software or Data Integrity Failures](09_A08_Software_or_Data_Integrity_Failures.md) |
| A09 | [Security Logging and Alerting Failures](10_A09_Security_Logging_and_Alerting_Failures.md) |
| A10 | [Mishandling of Exceptional Conditions](11_A10_Mishandling_of_Exceptional_Conditions.md) |
