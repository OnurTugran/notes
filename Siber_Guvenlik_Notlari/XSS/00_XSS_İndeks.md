---
title: "Cross-Site Scripting (XSS) (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-16
aliases:
  - XSS
  - Cross-Site Scripting
  - Siteler Arası Betik Çalıştırma
tags:
  - siber-guvenlik
  - web
  - xss
  - moc
---

# Cross-Site Scripting (XSS)

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> Cross-Site Scripting (XSS) notları. Bölümler geldikçe eklenir.

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında uygula.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_XSS_Giri%C5%9F.md) | XSS nedir, etkileri, türleri (Reflected, Stored, DOM-based), temel kavramlar (HTML, JS, DOM, payload, CSP), sık kullanılan JS fonksiyonları ve HTML etiketleri |
| 2 | [Reflected XSS](02_Reflected_XSS.md) | Reflected XSS nedir, uygulamanın incelenmesi, zafiyetin tespiti, HTML injection, zafiyetli ve güvenli PHP kodu (`htmlspecialchars`) |
| 3 | [Stored XSS](03_Stored_XSS.md) | Stored XSS nedir, Reflected ile farkı, mesajlaşma uygulaması örneği, zafiyetin tespiti, zafiyetli ve güvenli PHP kodu |
| 4 | [DOM-based XSS](04_DOM_Based_XSS.md) | Source ve sink, `eval()` ve `innerHTML`, DOM yapısı, dört DOM XSS örneği (düzeltilmiş payload'larla), üçgen alanı uygulaması ve doğru düzeltme |
| 5 | [Blind XSS](05_Blind_XSS.md) | Blind XSS nedir, neden alert işe yaramaz (callback), payload gönderilebilecek alanlar, HTTP header'larından XSS (User-Agent, Referer, X-Forwarded-For) |
| 6 | [Sık Kullanılan XSS Payload Listesi](06_S%C4%B1k_Kullan%C4%B1lan_XSS_Payload_Listesi.md) | 42 payload ve açıklaması (modern tarayıcıda çalışma durumuyla), payload grupları, hazır payload listeleri |
| 7 | [Oturum Ele Geçirme Saldırısı](07_Oturum_Ele_Ge%C3%A7irme.md) | Oturum kimliği ve türleri, yaygın oturum ele geçirme saldırıları, XSS ile çerez/JWT çalma, webhook.site ve Python HTTP sunucusuyla uygulama, HttpOnly ve aşılma yöntemleri |
| 8 | [XSS Zafiyeti Tarama Araçları](08_XSS_Zafiyeti_Tarama_Ara%C3%A7lar%C4%B1.md) | XSStrike, XSSCon ve BeEF: kurulum ve kullanım |

## İlgili Notlar
- XSS'in OWASP Top 10'daki yeri (Injection kategorisi): [A05 Injection](../OWASP_Top_10/06_A05_Injection.md)
- Tarayıcı tarafında çalışan kod (HTML, CSS, JavaScript): [Frontend ve Backend](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/05_Frontend_ve_Backend.md)
- İstekleri yakalayıp değiştirmek: [Burp Suite - Repeater](../Burp_Suite/07_Repeater.md), HTML kodlama: [Burp Suite - Decoder](../Burp_Suite/09_Decoder.md)
- Diğer enjeksiyon zafiyetleri: [Web Hacking / SQL Injection](../Web_Hacking/00_Web_Hacking_Index.md)
