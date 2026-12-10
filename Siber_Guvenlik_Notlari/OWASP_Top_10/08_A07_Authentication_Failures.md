---
title: "A07:2025 Authentication Failures"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A07 Authentication Failures
  - Authentication Failures
  - Credential Stuffing
  - Session Fixation
  - Username Enumeration
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - authentication
  - session
  - mfa
---

# A07:2025 Authentication Failures

> ◀ [A06:2025 Insecure Design](07_A06_Insecure_Design.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A08:2025 Software or Data Integrity Failures](09_A08_Software_or_Data_Integrity_Failures.md) ▶

Sistemin **geçersiz veya yanlış kullanıcıyı meşru kullanıcı gibi kabul etmesine** neden olan kimlik doğrulama hatalarını kapsar. [OWASP A07](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) sayfasına göre kategori şunları içerir:
- Credential stuffing
- Brute force
- Zayıf parola
- Hatalı recovery
- MFA eksikliği
- Session yönetimi hataları

Authentication, kullanıcının kim olduğunu kanıtladığı noktadır; bu yüzden hatalar yalnızca login ekranıyla sınırlı değildir. Authentication güvenliğinin parçaları:
- Registration
- Password reset
- MFA enrollment
- Session rotation
- Remember-me token
- API token
- SSO callback
- Logout akışları

> [!NOTE]
> Saldırgan çoğu zaman parolayı "kırmak" yerine **zayıf recovery akışını, token ömrünü, kullanıcı adı ayrımını veya otomasyona açık login endpoint'ini** hedefler.

---

## Kök Neden

- **Default veya zayıf credential** kullanımı
- **Brute force ve credential stuffing** koruması olmaması
- **MFA**'nın kritik işlemlerde zorunlu olmaması
- **Password reset** akışının zayıf olması
- **Session ID**'nin login sonrası yenilenmemesi
- Session token'ın **URL veya client tarafından erişilebilir** alanda taşınması
- **Logout sonrası** token'ın geçerli kalması
- JWT `aud`, `iss`, expiry veya scope kontrollerinin eksik olması

---

## Credential Stuffing Senaryosu

Saldırgan daha önce sızmış credential listesini login endpoint'ine dener:

```http
POST /login HTTP/1.1
Host: vulnerable-app.example
Content-Type: application/json

{
  "username": "alex@example.com",
  "password": "Winter2026!"
}
```

> [!WARNING]
> Uygulama **rate limit, breached password kontrolü, MFA veya bot detection** uygulamıyorsa saldırgan geçerli kombinasyonları bulabilir.

---

## Username Enumeration

**Savunmasız response'lar:**

```http
POST /login
username=unknown@example.com&password=test

HTTP/1.1 401 Unauthorized
Message: User does not exist
```

```http
POST /login
username=valid@example.com&password=test

HTTP/1.1 401 Unauthorized
Message: Invalid password
```

Bu fark saldırgana **geçerli kullanıcı adlarını** verir. Güvenli response her durumda aynı mesajı döndürmelidir:

```http
HTTP/1.1 401 Unauthorized
Message: Invalid username or password
```

---

## Session Fixation Örneği

Login öncesi **bilinen bir session ID'nin login sonrasında da geçerli kalmasıdır.**

```text
1. Saldırgan victim'a bilinen session_id içeren link gönderir
2. Victim login olur
3. Uygulama login sonrası session_id'yi yenilemez
4. Saldırgan aynı session_id ile victim hesabına erişir
```

> [!TIP]
> Login başarılı olduğunda session ID **mutlaka yenilenmelidir.**

---

## Savunma Kontrolleri

- **MFA**'yı kritik hesaplar ve hassas işlemler için zorunlu hale getir.
- **Default credential** ile deploy etmeyi engelle.
- **Breached password** listelerine karşı kontrol yap.
- **Rate limit, exponential backoff ve bot detection** uygula.
- Login, reset ve registration response'larını **enumeration'a karşı eşitle.**
- Password reset token'larını **kısa ömürlü, tek kullanımlık ve yüksek entropy'li** yap.
- Session ID'yi **login sonrası yenile.**
- `Secure`, `HttpOnly`, `SameSite` cookie ayarlarını kullan.
- Logout ve idle timeout sonrası **token invalidation** uygula.
- **JWT claim** kontrollerini merkezi doğrula.

> [!TIP]
> **Sonuç**
> Authentication güvenliği yalnızca parola karmaşıklığı değildir. Güvenli session yönetimi, recovery akışı, otomasyon koruması ve MFA **birlikte** düşünülmelidir.

---
> ◀ [A06:2025 Insecure Design](07_A06_Insecure_Design.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A08:2025 Software or Data Integrity Failures](09_A08_Software_or_Data_Integrity_Failures.md) ▶
