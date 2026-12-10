---
title: "Giriş: OWASP ve Top 10"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - OWASP Top 10 Giriş
  - OWASP Nedir
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - temel
---

# Giriş: OWASP ve Top 10

> 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A01:2025 Broken Access Control](02_A01_Broken_Access_Control.md) ▶

OWASP Top 10, web uygulamalarında en kritik güvenlik risklerini anlamak için kullanılan en yaygın referanslardan biridir.

> [!WARNING]
> **Sınırı**
> Liste tek başına bir test metodolojisi, yasal uyumluluk standardı veya eksiksiz güvenlik kontrol listesi **değildir**.

Doğru kullanıldığında geliştiricilere, güvenlik ekiplerine ve yöneticilere **ortak bir risk dili** sağlar: Bir zafiyetin yalnızca teknik adını değil, hangi kök nedene dayandığını ve nasıl önceliklendirileceğini açıklamaya yardımcı olur.

---

## OWASP Nedir?

**OWASP** = *Open Worldwide Application Security Project*. Yazılım güvenliğini iyileştirmeye odaklanan açık ve topluluk temelli bir güvenlik ekosistemidir. OWASP Foundation; geliştiriciler, güvenlik araştırmacıları, denetçiler, eğitmenler ve kurumların katkılarıyla ücretsiz doküman, standart, araç ve eğitim kaynakları üretir. Misyonu: uygulama güvenliğini daha görünür, anlaşılır ve uygulanabilir hale getirmek.

### İsim değişikliği
Uzun süre **Open Web Application Security Project** olarak biliniyordu; bu, projenin erken döneminde web uygulaması güvenliğinin merkezde olmasını yansıtıyordu. Zamanla ekosistem şunları da kapsayacak şekilde genişledi:

- API'ler
- Mobil uygulamalar
- Software supply chain güvenliği
- Cloud-native yapılar
- LLM uygulamaları
- Genel application security pratikleri

Bu yüzden güncel resmi kullanım **Open Worldwide Application Security Project**'tir. Buna rağmen OWASP Top 10 projesi hâlâ **web application security** risklerine odaklanan özel bir listedir.

### Top 10 dışındaki OWASP projeleri
Resmi OWASP Projects sayfasında farklı olgunluk seviyelerinde birçok proje bulunur:

| Proje | Ne işe yarar |
|---|---|
| **ASVS** | Modern web uygulamaları ve servisleri için doğrulanabilir güvenlik gereksinimleri |
| **SAMM** | Kurumların yazılım güvenliği olgunluğunu ölçmesi |
| **Cheat Sheet Series** | Geliştiriciler ve savunucular için uygulanabilir güvenli kodlama rehberleri |

### OWASP açık kaynak araçları

| Araç | Kullanım |
|---|---|
| **OWASP ZAP** | Web uygulamalarında proxy tabanlı dinamik güvenlik testi |
| **Dependency-Check** | Projelerdeki bilinen zafiyetli bileşenleri tespit |
| **Amass** | Attack surface ve asset discovery |
| **WebGoat / Juice Shop** | Güvenlik eğitimi için kasıtlı olarak zafiyetli uygulamalar |
| **CycloneDX** | SBOM (Software Bill of Materials) ve tedarik zinciri görünürlüğü için standart / araç ekosistemi |

> [!TIP]
> **Amaç**
> Zafiyet adı ezberlemek değil; güvenli tasarım, güvenli geliştirme, test, operasyon ve incident response arasında bağlantı kurmak.

---

## OWASP Top 10'un Kısa Geçmişi

- Web uygulama güvenliğinde en yaygın bilinen OWASP çalışmalarından biri.
- Resmi sayfada güncel yayın **OWASP Top Ten 2025**; önceki sürümler arasında **2021** ve **2017** var.
- İlk olarak **2003**'te, uygulama güvenliği risklerine pratik bir başlangıç noktası sağlamak için ortaya çıktı; zamanla geliştiriciler, güvenlik ekipleri, denetçiler, eğitim kurumları ve araç sağlayıcıları için ortak referans oldu.
- Düzenli ama **katı bir takvime bağlı olmayan** aralıklarla güncellenir.

Yeni sürüm hazırlanırken yalnızca "en çok görülen zafiyetler" sayılmaz. Şunlardan yararlanılır:
- Katkı verileri
- CVE/CWE eşlemeleri
- Exploitability ve impact değerlendirmeleri
- Uygulama güvenliği topluluğunun sahada gördüğü riskler

Yani geçmiş veriye dayanır ama yalnızca geçmişe bakmaz; pratik farkındalık sağlamayı amaçlar.

---

## OWASP Top 10 Nasıl Okunmalı?

Listeyi ezberlenecek on başlık olarak değil, gerçek web uygulamalarında karşılaşılan hataları **sınıflandırmak ve düzeltmek** için pratik bir çerçeve olarak ele al.

Kategoriler tek bir zafiyeti değil, **benzer kök nedenlere sahip zafiyet ailelerini** temsil eder:

- **A05:2025 Injection** yalnızca SQL Injection değildir; OS command injection, NoSQL injection, LDAP injection, XSS ve benzeri interpreter tabanlı problemleri de kapsar.
- **A01:2025 Broken Access Control**; IDOR, yetki yükseltme, CORS hataları, SSRF ve eksik API yetkilendirme gibi birçok farklı görünümde çıkar.

### 2025 Listesi

| Kod | Kategori | Kısa Anlamı |
|---|---|---|
| A01 | Broken Access Control | Kullanıcının kendi yetkisi dışındaki veri veya işlevlere erişebilmesi |
| A02 | Security Misconfiguration | Uygulama, framework, cloud, server veya güvenlik başlıklarının yanlış yapılandırılması |
| A03 | Software Supply Chain Failures | Dependency, build, artifact, CI/CD veya dağıtım zincirindeki güven sorunları |
| A04 | Cryptographic Failures | Hassas verinin zayıf, eksik veya yanlış cryptography ile korunması |
| A05 | Injection | Güvenilmeyen girdinin interpreter tarafından komut veya sorgu olarak çalıştırılması |
| A06 | Insecure Design | Güvenlik kontrolünün tasarım aşamasında hiç oluşturulmaması veya yanlış tasarlanması |
| A07 | Authentication Failures | Kimlik doğrulama, credential recovery, MFA veya session yönetimi hataları |
| A08 | Software or Data Integrity Failures | Kod, güncelleme, serialized data veya critical data bütünlüğünün doğrulanmaması |
| A09 | Security Logging and Alerting Failures | Güvenlik olaylarının loglanmaması, izlenmemesi veya aksiyona dönüşmemesi |
| A10 | Mishandling of Exceptional Conditions | Hata, abnormal state, fail open ve exception yönetimi kusurları |

---

## 2025 Sürümünde Öne Çıkan Değişiklikler

Önceki sürümlere göre **root cause odaklı** sınıflandırma daha belirgin. OWASP 2025 Introduction sayfasına göre bu sürümde **iki yeni kategori ve bir konsolidasyon** var:

- **A03:2025 Software Supply Chain Failures**: Önceki "Vulnerable and Outdated Components" kapsamını genişletir; dependency, build pipeline, artifact repository, package registry ve dağıtım altyapısını da kapsar.
- **A10:2025 Mishandling of Exceptional Conditions**: Hatalı exception handling, failing open, mantık hataları ve abnormal state yönetimini ayrı kategori yapar.
- **SSRF** artık ayrı bir kategori değil; **A01:2025 Broken Access Control** kapsamına alındı (2021'de ayrıydı).
- **A09:2025 Security Logging and Alerting Failures**: Yalnızca log üretmeyi değil, aksiyon alınabilir alerting ve incident response bağlantısını da vurgular.

---

## Eğitimde Kullanılacak Yaklaşım

Her kategori ayrı bölümde ele alınır. Her bölümde:
1. Riskin ne olduğu
2. Neden ortaya çıktığı
3. Saldırganın bunu nasıl fark edebileceği
4. Örnek HTTP request/response davranışı
5. Test sırasında toplanacak kanıtlar
6. Uygulanabilecek savunma kontrolleri

### İyi bir bulgunun kanıtları
Bir web zafiyetini değerlendirirken yalnızca "payload çalıştı mı?" sorusu yeterli değildir. Bulgunun kalitesi şunlarla güçlenir:

- Etkilenen **endpoint ve HTTP method**
- **Yetki seviyesi** ve saldırgan ön koşulu
- **Başarılı ve başarısız request** karşılaştırması
- **Veri etkisi**: okuma, değiştirme, silme, finansal işlem, hesap ele geçirme
- **Savunma eksikliği**: kontrol yokluğu, yanlış kontrol yeri, yanlış trust boundary
- **Tekrarlanabilirlik ve iş etkisi**

---

## Temel Kavramlar

> [!NOTE]
> **Trust boundary**
> Güvenilen ve güvenilmeyen alanların ayrıldığı mantıksal sınır. Kullanıcı tarayıcısı, mobil uygulama, reverse proxy, backend servis, veritabanı ve üçüncü taraf servisler farklı trust boundary'lere sahip olabilir.

> [!NOTE]
> **Server-side enforcement**
> Güvenlik kararının saldırgan tarafından değiştirilemeyen **sunucu tarafında** verilmesi. Frontend'de buton gizlemek, route saklamak veya JavaScript kontrolü yapmak güvenlik kontrolü sayılmaz.

> [!NOTE]
> **Fail closed**
> Sistem hata aldığında daha güvenli varsayılan duruma geçmesi. Örn. yetki kontrol servisi cevap vermiyorsa ödeme onayı vermek yerine işlemi reddetmek.

> [!NOTE]
> **Positive validation**
> Beklenen formatın açıkça tanımlanması (allowlist). "Tehlikeli karakterleri engelle" yaklaşımından daha güvenilirdir, çünkü uygulamanın hangi girdiyi kabul ettiği netleşir.

---

## Basit Bir Risk Okuma Örneği

Aşağıdaki request tek başına zafiyet kanıtı olmayabilir, ancak test yaklaşımını gösterir. Saldırgan kendi hesabına ait olmayan bir kaydı `id` parametresiyle talep eder:

```http
GET /api/orders/78391 HTTP/1.1
Host: vulnerable-app.example
Cookie: session=standard_user_session
```

- Uygulama yalnızca `id` değerine bakıp kaydın oturumdaki kullanıcıya ait olup olmadığını kontrol etmiyorsa → **A01:2025 Broken Access Control**
- Aynı endpoint hata durumunda stack trace döndürüyorsa → **A10:2025 Mishandling of Exceptional Conditions**
- Bu erişim denemesi loglanmıyor ve alert üretmiyorsa → **A09:2025 Security Logging and Alerting Failures**

> [!TIP]
> **Sonuç**
> Kategoriler pratikte birbirinden tamamen izole değildir. Bir bulgunun **birincil kategorisi** olur, ama **ikincil riskleri** de gösterebilir.

---
> 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A01:2025 Broken Access Control](02_A01_Broken_Access_Control.md) ▶
