---
title: "Server-Side Template Injection (SSTI) (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-26
aliases:
  - SSTI
  - Server-Side Template Injection
  - Sunucu Taraflı Şablon Enjeksiyonu
tags:
  - siber-guvenlik
  - web
  - ssti
  - moc
---

# Server-Side Template Injection (SSTI)

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> Server-Side Template Injection (SSTI) dersi notları. Bölümler geldikçe eklenir.
> Kaynak: [Siber Vatan Atölye](https://atolye.sibervatan.org/trainings/server-side-template-injection-ssti)

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında dene.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_SSTI_Giri%C5%9F.md) | SSTI nedir, şablon motorları, etkileri, temel kavramlar (template expression, payload, sandbox) |
| 2 | [Zafiyetin Tespiti ve Tanımlanması](02_SSTI_Tespit_ve_Tan%C4%B1mlama.md) | `{{7*7}}` ile tespit, olası yanıtlar, şablon motorunu tanımlama akışı ve payload tablosu, SSTI aranacak yerler |
| 3 | [Zafiyetin Sömürülmesi](03_SSTI_S%C3%B6m%C3%BCr%C3%BC.md) | Bağlamı inceleme, `config` ve `SECRET_KEY` okuma, metot çağırma, sandbox'tan kaçış ve dosya okuma |
| 4 | [Uzaktan Kod Çalıştırmaya (RCE) Yükseltme](04_SSTI_RCE.md) | Jinja2, Twig, Freemarker, Razor ve Pug ile komut çalıştırma, SSTI üzerinden reverse shell alma |
| 5 | [Zafiyetli Kod Örnekleri](05_SSTI_Zafiyetli_Kod_%C3%96rnekleri.md) | Flask/Jinja2 ve Twig için zafiyetli ve güvenli kod, zafiyetin sebebi |
| 6 | [Araçlar ve Kaynaklar](06_SSTI_Ara%C3%A7lar_ve_Kaynaklar.md) | Tplmap, SSTImap, Burp Suite, PayloadsAllTheThings, Template Injection Table |
| 7 | [Önleme ve Korunma Yöntemleri](07_SSTI_Korunma_Y%C3%B6ntemleri.md) | Veriyi şablondan ayırma, sandbox (Twig örneği), logic-less motorlar, girdi doğrulama |

## İlgili Notlar
- Injection kategorisi: [OWASP A05 Injection](../OWASP_Top_10/06_A05_Injection.md)
- Sunucuda komut çalıştırma: [Command Injection](../Command_Injection/00_Command_Injection_%C4%B0ndeks.md)
- Tarayıcı tarafındaki enjeksiyon: [Cross-Site Scripting (XSS)](../XSS/00_XSS_%C4%B0ndeks.md)
- İstekleri yakalayıp değiştirmek: [Burp Suite - Repeater](../Burp_Suite/07_Repeater.md)
