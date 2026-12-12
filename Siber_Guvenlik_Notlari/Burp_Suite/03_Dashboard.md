---
title: "Bölüm 3 - Dashboard"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Dashboard
  - Burp Suite Dashboard
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 3 - Dashboard

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Dashboard Nedir?
**Dashboard**, Burp Suite'in **ana sayfasıdır** ve güncel çalışmalar hakkında hızlı bir genel bakış sağlar. Temel özellikleri:

| Özellik | Açıklama | Sürüm |
|---|---|---|
| **Güvenlik açığı tarama** | Tarama başlatma veya duraklatma; mevcut taramaları yönetme. **New scan** butonuyla yeni tarama başlatılır | Professional |
| **Görev listesi** (Tasks) | Aktif ve tamamlanmış görevlerin listesi; yapılandırma detayları ve durum bilgileriyle görüntülenir | Tüm sürümler |
| **Güvenlik uyarıları** (Issue activity) | Taramalarda tespit edilen zafiyetler ve uyarılar; her birinin açıklaması, etkilenen alanı ve önerilen çözümü | Taramalar Professional'da |

> [!NOTE]
> Community sürümünde otomatik tarama (Scanner) olmadığı için **New scan** butonu çalışmaz ve **Issue activity** bölümü çoğunlukla boş kalır. Community'de Dashboard'un asıl kullanılan kısımları görev listesi ve **Event log**'dur (Burp'ün kendi hata ve bilgi mesajları, ör. proxy portu açılamadı).

## 2. Görev Yönetimi
Dashboard üzerinden yeni görevler eklenebilir, mevcut görevlerin durumu kontrol edilebilir ve görevler arasında geçiş yapılabilir.

- **Yeni görev ekleme:** Dashboard'daki **New live task** butonuna tıklanır ve gerekli bilgiler girilerek yeni görev eklenir.
- **Görev durumunu kontrol etme:** Her görevin yanında, görevin **aktif**, **tamamlanmış** ya da **duraklatılmış** olduğunu gösteren bir simge bulunur.

> [!TIP]
> Burp açıldığında hazır gelen **Live passive crawl from Proxy** görevi, Proxy'den geçen trafiği izleyip bulduğu sayfaları **Target → Site map**'e ekler. Tarayıcıda siteyi gezdikçe site haritası kendiliğinden dolar. Bu görev Community'de de çalışır.

## 3. Güvenlik Uyarıları ve Bilgilendirme
Güvenlik uyarıları, web uygulamalarında bulunan potansiyel zafiyetler hakkında bilgi verir. Her uyarı şunları içerir:

| Bilgi | Açıklama |
|---|---|
| **Zafiyet türü** | Tespit edilen güvenlik açığının türü (ör. SQL injection, XSS) |
| **Etkilenen alan** | Açığın tespit edildiği yer (URL, parametre) |
| **Açıklama ve öneriler** | Zafiyetin detaylı açıklaması ve nasıl giderileceğine dair öneriler |

> [!TIP]
> Uyarılar ayrıca bir **önem derecesi** (High / Medium / Low / Information) ve **güven derecesi** (Certain / Firm / Tentative) ile gelir. "Tentative" uyarılar yanlış pozitif olabilir; mutlaka elle (Repeater ile) doğrulanmalıdır.

## 4. Ayarlar ve Kişiselleştirme (Settings)
Dashboard'un sağ üst köşesindeki **Settings** yazısı ve ayarlar simgesi, Burp Suite ayarlarını kişiselleştirmeyi sağlar. Burada **proxy ayarları**, **tarama hızı** ve **otomatik güncellemeler** gibi önemli konfigürasyonlar yapılır.

> [!NOTE]
> Ayarları dosyaya kaydedip sonraki açılışlarda yükleme: [Bölüm 2 - Konfigürasyon Arayüzü](02_Kurulum_ve_Ba%C5%9Flarken.md)

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Kurulum_ve_Ba%C5%9Flarken.md) · ➡️ [Bölüm 4](04_Target.md)
