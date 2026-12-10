---
title: "A03:2025 Software Supply Chain Failures"
ana-not: "[[00_OWASP_Top_10_Indeks]]"
tarih: 2026-12-09
aliases:
  - A03 Software Supply Chain Failures
  - Supply Chain
  - Tedarik Zinciri
  - SBOM
tags:
  - siber-guvenlik
  - owasp
  - web-hacking
  - supply-chain
  - sbom
---

# A03:2025 Software Supply Chain Failures

> ◀ [A02:2025 Security Misconfiguration](03_A02_Security_Misconfiguration.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A04:2025 Cryptographic Failures](05_A04_Cryptographic_Failures.md) ▶

2025 sürümünün **en önemli genişlemelerinden biridir**. OWASP'ın A03 sayfasına göre risk yalnızca "vulnerable component" kullanımından ibaret değildir; şunları da kapsar:

- Dependency
- Build sistemi
- CI/CD pipeline
- Artifact repository
- Developer tooling
- Dağıtım altyapısı

Modern web uygulamaları çoğu zaman kendi yazdığımız koddan daha fazla **üçüncü taraf kod, package, container image ve build aracına** dayanır. Bu yüzden saldırganın hedefi her zaman production endpoint'i olmayabilir:

- npm paketi
- GitHub Action
- CI runner
- Container registry
- IDE extension
- Vendor update mekanizması

> [!WARNING]
> **Perimeter'ı aşar**
> Kötü amaçlı kod, geliştiricinin güvendiği kanaldan geldiği için klasik perimeter kontrollerini aşabilir.

---

## Kök Neden

Modern web uygulamaları binlerce doğrudan ve **transitive** dependency kullanabilir. Uygulamanın güvenliği yalnızca kendi koduna değil, şu zincire de bağlıdır:

- Package registry
- Open-source library
- Build tool
- CI/CD runner
- Container image
- Artifact registry
- IDE extension
- Deployment script
- Third-party SaaS entegrasyonu

Zincirdeki herhangi bir parça kötü amaçlı değişirse veya zafiyetli kalırsa uygulama güvenliği etkilenir.

---

## Tipik Riskler

- Zafiyetli ve eski dependency kullanımı
- **Unmaintained** package kullanımı
- **Transitive dependency** görünürlüğünün olmaması
- **Package confusion** veya **typosquatting**
- **CI/CD secret** sızıntısı
- Build artifact'ının **imzalanmaması**
- Developer workstation veya **IDE extension** üzerinden compromise
- **SBOM** olmaması
- Vendor güncellemesinin kontrolsüz şekilde tüm ortamlara yayılması

---

## Savunmasız Dependency Akışı

```text
Developer laptop
  -> npm install unknown-helper
  -> package runs postinstall script
  -> CI token is read from environment
  -> malicious package publishes modified build artifact
  -> production deploys compromised artifact
```

Bu senaryoda uygulama kodunda klasik bir SQL Injection olmayabilir. Yine de üretime kötü amaçlı kod girdiği için etki çok daha büyük olabilir.

---

## SBOM ve Dependency Kontrolü

**Software Bill of Materials (SBOM)**, uygulamanın hangi bileşenlerden oluştuğunu gösteren **envanterdir**. Tek başına savunma değildir; ancak şunlar için gereklidir:

- Vulnerability management
- Lisans kontrolü
- Incident response
- Tedarik zinciri görünürlüğü

Örnek dependency kontrol komutları:

```bash
npm audit --production
pip-audit
osv-scanner --recursive .
```

> [!NOTE]
> Komut çıktısı tek başına karar değildir. Bir CVE'nin gerçekten **exploitable** olup olmadığı; kullanılan versiyon, çağrılan fonksiyon, exposed endpoint ve compensating control ile birlikte değerlendirilmelidir.

---

## Güvenli CI/CD Prensipleri

- **Branch protection** ve zorunlu code review kullan.
- CI/CD secret'larını **environment scope** ile sınırla.
- **Build ve deploy yetkilerini ayır.**
- Artifact'ları yeniden build etmek yerine **imzalı artifact promote et.**
- **Package lock** dosyalarını review et.
- Build log'larında **secret maskeleme** uygula.
- Dependency güncellemelerini **staged rollout** ile dağıt.
- Container image'larını düzenli scan et ve **minimal base image** kullan.

---

## Test Yaklaşımı

Supply chain testi yalnızca `npm audit` çalıştırmak değildir. İncelenmesi gereken alanlar:

- Dependency manifest ve **lock dosyaları**
- **Transitive** dependency riski
- Build pipeline **permission modeli**
- Artifact **signing ve provenance**
- **Registry** kaynakları
- **Secret exposure**
- **Release approval** süreci
- **Vendor update** süreçleri

---

## Savunma Kontrolleri

- **SBOM üret** ve merkezi takip et.
- Güvenilir package registry ve **pinned version** kullan.
- Dependency update sürecini **risk bazlı** işlet.
- CI/CD pipeline'ını **production kadar kritik** kabul et.
- Build artifact'larını **imzala** ve deploy öncesi doğrula.
- Developer tooling ve workstation güvenliğini supply chain kapsamına dahil et.

> [!TIP]
> **Sonuç**
> Bu kategori, web güvenliğinin artık yalnızca HTTP endpoint testi olmadığını gösterir. Uygulama nereden build ediliyor, hangi kod üretime gidiyor ve bu kodun **bütünlüğü nasıl doğrulanıyor** soruları da güvenlik testinin parçasıdır.

---
> ◀ [A02:2025 Security Misconfiguration](03_A02_Security_Misconfiguration.md) · 📚 [İndeks](00_OWASP_Top_10_Indeks.md) · [A04:2025 Cryptographic Failures](05_A04_Cryptographic_Failures.md) ▶
