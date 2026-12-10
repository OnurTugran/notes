---
title: "A01:2025 Broken Access Control"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A01 Broken Access Control
  - Broken Access Control
  - IDOR
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - broken-access-control
  - idor
---

# A01:2025 Broken Access Control

> ◀ [Giriş: OWASP ve Top 10](01_Giris_OWASP_Top_10.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A02:2025 Security Misconfiguration](03_A02_Security_Misconfiguration.md) ▶

OWASP Top 10 listesinde **ilk sıradadır**. Resmi OWASP A01 sayfası bu kategoriyi, kullanıcıların **amaçlanan izinleri dışında** veri veya işlevlere erişebilmesi olarak açıklar.

Modern sistemlerde veri çoğunlukla şunlar üzerinden korunur, bu yüzden kategori çok kritiktir:
- API endpoint'leri
- Object ID'leri
- Tenant sınırları
- Rol kontrolleri
- Servisler arası istekler

> [!NOTE]
> **Temel fikir**
> Kullanıcı login olmuş olsa bile her kaynağa erişmeye yetkili değildir. Asıl güvenlik kararı, kullanıcının o kaynak üzerinde hangi işlemi yapabileceğinin **server-side** doğrulanmasıdır.

Genellikle basit görünen ama etkisi yüksek hatalarla ortaya çıkar:
- Başka kullanıcının faturasını görüntülemek
- Standart kullanıcıyken admin endpoint'ine istek atmak
- `tenant_id` değiştirerek farklı müşterinin verisine erişmek
- Backend'in iç ağa yaptığı isteği manipüle etmek

> [!TIP]
> **SSRF neden burada?**
> 2025 sürümünde SSRF de bu kategori altındadır; çoğu SSRF vakasında uygulama, saldırganın doğrudan erişememesi gereken iç kaynaklara sunucu üzerinden erişim sağlar.

---

## Kök Neden

Access control, kullanıcının hangi kaynağa hangi işlemle erişebileceğini belirleyen **politikadır**. Bu kontrol client tarafında değil, güvenilen **server-side** kodda uygulanmalıdır. Genellikle şu nedenlerle bozulur:

- Endpoint'in **login kontrolü yapması ama authorization kontrolü yapmaması**
- Kullanıcıya ait olmayan `id`, `account_id`, `tenant_id` veya `file_id` değerlerinin kabul edilmesi
- Admin işlevlerinin yalnızca **UI'da gizlenmesi**
- API method'larının farklı yetki kontrolleri kullanması
- JWT, cookie, hidden field veya request header içindeki **rol bilgisinin doğrulanmadan kabul edilmesi**
- Multi-tenant uygulamalarda **tenant isolation** uygulanmaması

---

## Tipik Saldırı Senaryosu

Kullanıcı kendi siparişini görüntüler:

```http
GET /api/orders/1001 HTTP/1.1
Host: vulnerable-app.example
Cookie: session=user_a_session
```

Saldırgan aynı endpoint'te başka bir sipariş numarasını dener:

```http
GET /api/orders/1002 HTTP/1.1
Host: vulnerable-app.example
Cookie: session=user_a_session
```

Uygulama 1002 numaralı siparişin `user_a` kullanıcısına ait olup olmadığını kontrol etmeden veri döndürürse bu bir **IDOR** (Insecure Direct Object Reference) örneğidir.

---

## Savunmasız Kod

Uygulama yalnızca `order_id` değerine göre kayıt çeker. Oturumdaki kullanıcı ile kayıt sahibi arasında **ilişki kontrolü yoktur**.

```python
@app.get("/api/orders/<order_id>")
def get_order(order_id):
    order = db.query("SELECT * FROM orders WHERE id = ?", [order_id])
    return jsonify(order)
```

## Savunmalı Kod

Kayıt, hem `order_id` hem de oturumdaki **kullanıcı kimliğiyle** filtrelenir. Admin gibi özel roller de merkezi policy üzerinden açıkça tanımlanır.

```python
@app.get("/api/orders/<order_id>")
def get_order(order_id):
    user = current_user()
    order = db.query(
        "SELECT * FROM orders WHERE id = ? AND owner_id = ?",
        [order_id, user.id]
    )
    if not order:
        abort(404)
    return jsonify(order)
```

---

## Test Yaklaşımı

Yalnızca tek kullanıcıyla deneme yapmak yeterli değildir. En az iki farklı yetki seviyesine sahip hesap gerekir:

1. Anonim kullanıcı
2. Standart kullanıcı
3. Farklı standart kullanıcı
4. Yetkili kullanıcı
5. Admin veya tenant owner

Her role ait session ile **aynı endpoint'ler karşılaştırılır**. Özellikle `GET`, `POST`, `PUT`, `PATCH`, `DELETE` method'ları ayrı ayrı denenmelidir.

> [!WARNING]
> **Method tuzağı**
> Bir uygulama `GET` için kontrol yaparken `DELETE` için aynı kontrolü unutabilir.

---

## Savunma Kontrolleri

- Varsayılan olarak **deny-by-default** yaklaşımı kullan.
- Authorization kararını **merkezi middleware veya policy katmanında** uygula.
- Kaynak sahipliği kontrolünü **domain model içinde zorunlu** hale getir.
- Tenant isolation kontrollerini **veritabanı sorgularına ve servis katmanına** yerleştir.
- Client tarafındaki rol, fiyat, limit veya owner bilgisine güvenme.
- CORS'u yalnızca güvenilir origin'lerle sınırla.
- Access control failure olaylarını logla ve tekrarlı denemelerde alert üret.

---

## Raporlama Notu

İyi bir access control bulgusu yalnızca "başka kullanıcının verisi görülüyor" demez. Şunları açıkça gösterir:

- Hangi **rol** ile hangi **kaynağa** erişildiği
- **Beklenen** davranış
- **Actual response**
- Etkilenen **veri tipi**
- Önerilen **server-side ownership kontrolü**

---
> ◀ [Giriş: OWASP ve Top 10](01_Giris_OWASP_Top_10.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A02:2025 Security Misconfiguration](03_A02_Security_Misconfiguration.md) ▶
