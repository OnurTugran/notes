---
title: "A02:2025 Security Misconfiguration"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A02 Security Misconfiguration
  - Security Misconfiguration
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - security-misconfiguration
---

# A02:2025 Security Misconfiguration

> ◀ [A01:2025 Broken Access Control](02_A01_Broken_Access_Control.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A03:2025 Software Supply Chain Failures](04_A03_Software_Supply_Chain_Failures.md) ▶

Uygulama, framework, server, container, cloud, database veya güvenlik başlıklarının **güvenli olmayan şekilde yapılandırılmasıdır**. OWASP'ın A02 sayfası, bu kategorinin 2025 sürümünde üst sıralara çıktığını ve modern uygulamaların giderek daha fazla konfigürasyonla yönetildiğini belirtir.

Günümüz web uygulamaları yalnızca uygulama kodundan oluşmaz. Güvenlik yüzeyini birlikte oluşturanlar:
- Reverse proxy
- API gateway
- Object storage
- Container runtime
- Kubernetes manifestleri
- Framework ayarları
- Secret yönetimi
- HTTP security header'ları
- Cloud IAM politikaları

> [!WARNING]
> **Kod güvenli olsa bile**
> Production'da debug modunun açık kalması, default hesapların kapatılmaması veya cloud bucket'ın public bırakılması saldırgan için doğrudan giriş noktasıdır.

---

## Kök Neden

Çoğunlukla kod hatasından değil, **güvenli varsayımların eksik olmasından** kaynaklanır. Örnekler:

- Production ortamında **debug modunun açık kalması**
- **Default admin hesabı** veya default password kullanılması
- Gereksiz servis, port, endpoint veya sample uygulamaların açık bırakılması
- **Directory listing**'in açık olması
- Güvenlik header'larının eksik veya yanlış olması
- Cloud storage bucket'larının **herkese açık** olması
- XML parser'ın **XXE**'ye izin verecek şekilde yapılandırılması
- Error message'ların **stack trace, path veya secret** bilgisi sızdırması

---

## HTTP Header Örneği

**Güvenli olmayan response:**

```http
HTTP/1.1 200 OK
Server: Apache/2.4.49
X-Powered-By: Express
Content-Type: text/html
```

**Daha güvenli response:**

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Content-Security-Policy: default-src 'self'
Referrer-Policy: no-referrer
Permissions-Policy: geolocation=()
```

> [!NOTE]
> Bu header'lar tek başına uygulamayı güvenli yapmaz; ancak tarayıcı tarafındaki riskleri azaltır ve güvenli varsayılan davranış oluşturur.

---

## Debug Modu Senaryosu

**Savunmasız davranış:**

```http
GET /api/profile?debug=true HTTP/1.1
Host: vulnerable-app.example

HTTP/1.1 500 Internal Server Error
Traceback (most recent call last):
  File "/srv/app/profile.py", line 42, in get_profile
DatabaseError: relation "users_private" does not exist
DB_HOST=10.0.2.15
DB_USER=app_readonly
```

Bu response saldırgana şunlar hakkında bilgi verir:
- Teknoloji stack'i
- İç IP
- Dosya yolu
- Veri yapısı

Bu bilgi sonraki **injection veya access control** testlerini kolaylaştırır.

---

## Güvenli Konfigürasyon Yaklaşımı

Konfigürasyon güvenliği manuel checklist ile sınırlı kalmamalıdır. Modern uygulamalarda şu şekilde yönetilmelidir:

- **Infrastructure as Code** dosyaları review sürecinden geçmeli
- Production ve staging aynı **güvenlik baseline'ını** kullanmalı
- Secret değerleri **repository veya image içinde tutulmamalı**
- Container image'ları **minimum paketle** oluşturulmalı
- Default hesaplar ve sample uygulamalar kaldırılmalı
- Security header'lar reverse proxy veya uygulama katmanında **merkezi** uygulanmalı
- **Config drift** otomatik kontrol edilmeli

---

## Test Yaklaşımı

Security misconfiguration testi şu alanları kapsamalıdır:

- HTTP response **header** kontrolleri
- **Directory listing** ve backup dosya taraması
- **Default credential** denemeleri
- Cloud object storage **permission** kontrolü
- **Verb tampering** ve gereksiz method kontrolü
- **Error handling** ve debug output kontrolü
- **TLS** protokol ve cipher kontrolü
- **Admin panel, actuator, metrics ve health** endpoint erişimi

---

## Savunma Kontrolleri

- Her ortam için **tekrarlanabilir hardening** süreci oluştur.
- Gereksiz özellikleri, servisleri, paketleri ve sample dosyaları kaldır.
- Güvenli baseline'ı **otomasyonla** uygula ve doğrula.
- Production **debug çıktısını kapat**.
- **Centralized error handling** kullan.
- Secret yönetimi için platform **secret manager veya vault** kullan.
- Cloud IAM ve bucket policy ayarlarını **least privilege** ile sınırla.

> [!TIP]
> **Sonuç**
> Security misconfiguration genellikle "küçük ayar" gibi görünür, ancak saldırgan için **keşif ve yetki genişletme zincirinin ilk adımı** olabilir.

---
> ◀ [A01:2025 Broken Access Control](02_A01_Broken_Access_Control.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A03:2025 Software Supply Chain Failures](04_A03_Software_Supply_Chain_Failures.md) ▶
