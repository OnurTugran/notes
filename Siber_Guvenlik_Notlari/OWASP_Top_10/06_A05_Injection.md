---
title: "A05:2025 Injection"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A05 Injection
  - Injection
  - XSS
  - Command Injection
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - injection
  - sqli
  - xss
---

# A05:2025 Injection

> ◀ [A04:2025 Cryptographic Failures](05_A04_Cryptographic_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A06:2025 Insecure Design](07_A06_Insecure_Design.md) ▶

Güvenilmeyen girdinin bir **interpreter** tarafından komut, sorgu veya aktif içerik olarak çalıştırılmasıdır. [OWASP A05](https://owasp.org/Top10/2025/A05_2025-Injection/) sayfası şu türleri bu kategori altında ele alır: SQL, NoSQL, OS command, ORM, LDAP, Expression Language ve XSS.

Temel tehlike: uygulamanın **"veri"** olarak aldığı içeriğin downstream sistem tarafından **"talimat"** olarak yorumlanmasıdır. Downstream sistem şunlardan biri olabilir:
- Veritabanı
- Shell
- Browser
- Template engine
- LDAP server
- XML parser
- Expression language

> [!NOTE]
> Saldırgan çoğu zaman tek bir özel karakterle değil, uygulamanın girdiyi **hangi bağlamda** kullandığını anlayarak saldırır. Bu yüzden savunma karakter engellemekten çok **veri ile komut yapısını kesin biçimde ayırmaya** dayanır.

---

## Kök Neden

Veri ile komutun birbirinden ayrılmaması. Uygulama kullanıcı girdisini **string concatenation** ile sorguya, komuta, template'e veya HTML'e eklediğinde interpreter girdinin bir kısmını **yapı olarak** yorumlayabilir.

---

## SQL Injection Örneği

**Savunmasız sorgu:**

```python
query = "SELECT * FROM accounts WHERE customer_id = '" + request.args["id"] + "'"
rows = db.execute(query)
```

**Saldırı request'i:**

```http
GET /accounts?id=' OR '1'='1 HTTP/1.1
Host: vulnerable-app.example
Cookie: session=user_session
```

Bu payload sorgu mantığını değiştirir ve yetkisiz kayıtların dönmesine neden olabilir.

**Parametreli güvenli yaklaşım:**

```python
query = "SELECT * FROM accounts WHERE customer_id = ?"
rows = db.execute(query, [request.args["id"]])
```

> Detaylı SQLi teknikleri için: [SQL Injection Temelleri](../Web_Hack%C4%B1ng/01_SQL_Injection_Temelleri.md)

---

## Command Injection Örneği

**Savunmasız kod:**

```python
domain = request.args["domain"]
os.system("nslookup " + domain)
```

**Saldırı request'i:**

```http
GET /lookup?domain=example.com;id HTTP/1.1
Host: vulnerable-app.example
```

**Güvenli yaklaşım:** shell'e string vermek yerine **allowlist ve argüman listesi** kullanmak:

```python
domain = validate_domain(request.args["domain"])
subprocess.run(["nslookup", domain], shell=False, check=True)
```

---

## XSS de Injection'dır

XSS, **tarayıcının HTML/JavaScript interpreter olarak kullanılmasıdır**. Kullanıcı girdisi context-aware encoding yapılmadan HTML'e yazılırsa tarayıcı bunu script olarak çalıştırabilir.

**Savunmasız çıktı:**

```html
<p>Search result for: <script>alert(1)</script></p>
```

**Savunmalı çıktı:**

```html
<p>Search result for: &lt;script&gt;alert(1)&lt;/script&gt;</p>
```

---

## Detection Yaklaşımı

Tek bir payload yeterli değildir. Girdinin **hangi interpreter'a gittiği** anlaşılmalıdır. İpuçları:

- SQL error veya response farkı
- Time-based gecikme
- Boolean response farkı
- Command output veya timing
- HTML context değişimi
- Template error
- LDAP filter davranışı
- JSON veya XML parser hatası

---

## Savunma Kontrolleri

- Sorgu ve komutlarda **parametreli API** kullan.
- **Shell string concatenation** yapma.
- **Context-aware output encoding** uygula.
- **Positive input validation** kullan.
- ORM kullanılsa bile **dynamic query concatenation**'dan kaçın.
- Stored procedure içinde dynamic SQL oluştururken **parametreleme** kullan.
- **SAST, DAST, IAST ve fuzzing**'i CI/CD içine ekle.

> [!TIP]
> **Sonuç**
> Blacklist tabanlı karakter engelleme tek başına güvenilir değildir. Asıl hedef, verinin interpreter tarafından **yapı olarak yorumlanmasını engellemektir.**

---
> ◀ [A04:2025 Cryptographic Failures](05_A04_Cryptographic_Failures.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A06:2025 Insecure Design](07_A06_Insecure_Design.md) ▶
