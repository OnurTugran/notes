---
title: "Bölüm 6 - File Inclusion Önleme Yöntemleri"
ana-not: "[[00_File_Inclusion_İndeks]]"
tarih: 2026-12-26
aliases:
  - File Inclusion Önleme
  - LFI Korunma
  - realpath
tags:
  - siber-guvenlik
  - web
  - file-inclusion
  - savunma
---

# Bölüm 6 - Önleme Yöntemleri

> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md) · ⬅️ [Bölüm 5](05_LFI_Uygulama.md)

File Inclusion zafiyetleri, özellikle web uygulamalarında ciddi güvenlik açıklarına neden olabilir. Bu zafiyetlerin önlenmesi için çeşitli yöntemler ve uygulamalar mevcuttur. Bu bölümde, File Inclusion zafiyetlerinden korunmak için alınabilecek önlemleri detaylı bir şekilde ele alacağız.

## 1. Input Validation (Girdi Doğrulama)
Girdi doğrulama, kullanıcı tarafından sağlanan verilerin güvenilir olup olmadığını kontrol etmeyi içerir. File Inclusion zafiyetlerini önlemek için aşağıdaki girdi doğrulama teknikleri uygulanabilir.

* **Beyaz Liste (Whitelist) Kullanımı:** Yalnızca belirli ve güvenli dosyaların dahil edilmesine izin verin. Beyaz liste, izin verilen dosya adlarını veya yollarını içerir.
* **Regex Kullanımı:** Dosya yollarını ve adlarını belirli bir desenle eşleştirerek doğrulayın.
* **Uzantı Kontrolü:** Dahil edilecek dosyanın uzantısını sabitleyin (örneğin, yalnızca `.php`) ve bunu tek başına yeterli saymayın.

## 2. Path Traversal Önleme
Path traversal saldırıları, dizin geçişi yaparak yetkisiz dosyalara erişim sağlar. Bu tür saldırıları önlemek için aşağıdaki önleme teknikleri uygulanabilir.

* **Gerçek Yol (Realpath) Kullanımı:** Dosya yolunu `realpath()` gibi fonksiyonlarla çözümleyin ve beklenen dizin içinde olup olmadığını kontrol edin.
* **Dizin Sabitleme (Chroot Jail):** Uygulamayı belirli bir dizinle sınırlayarak dışarıya erişimi engelleyin.

## 3. Dosya Dahil Etme Kısıtlamaları
Dosya dahil etme işlemlerini güvenli hale getirmek için aşağıdaki teknikler uygulanabilir.

* **Tam Yol (Full Path) Kullanımı:** Dosya adlarını tam yollarıyla belirtin ve dinamik girdi yerine sabit yollar kullanın.
* **Dış Kaynak Kısıtlamaları:** Dış kaynaklardan dosya dahil edilmesini engelleyin. Özellikle, URL tabanlı dosya dahil etme işlemlerine izin vermeyin.

## 4. Dosya İzinleri ve Güvenlik
Dosya izinleri ve güvenlik ayarları, dosya erişimlerini kontrol etmek için önemlidir.

* **Dosya İzinleri:** Yalnızca gerekli izinlere sahip dosyaların dahil edilmesini sağlayın. Dosya izinlerini `chmod` ile ayarlayın ve minimum izinleri kullanın.
* **Dosya Sahipliği:** Dosya sahibi ve grup sahipliğini kontrol edin ve sadece yetkili kullanıcıların dosya erişimini sağlayın.

## 5. Kod İnceleme ve Güvenlik Testleri
Düzenli kod incelemeleri ve güvenlik testleri, potansiyel zafiyetleri erken aşamada tespit etmeye yardımcı olur.

* **Kod İnceleme:** Manuel ve otomatik kod inceleme araçları kullanarak kod güvenliğini kontrol edin.
* **Sızma Testleri:** Düzenli sızma testleri yaparak file inclusion zafiyetlerini tespit edin ve düzeltin.

## 6. Güvenlik Duvarları ve WAF (Web Application Firewall)
Web uygulama güvenlik duvarları (WAF), file inclusion saldırılarını tespit edip engelleyebilir.

* **WAF Kullanımı:** ModSecurity gibi WAF araçları kullanarak file inclusion saldırılarını otomatik olarak engelleyin.
* **Güvenlik Kuralları:** Özelleştirilmiş güvenlik kuralları oluşturarak belirli saldırı türlerini hedefleyin ve engelleyin.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> **`realpath()` kontrolünün kodu:** Yalnızca `pages` klasöründeki dosyalar açılır, klasörün dışına çıkan her istek 404 alır.
>
> ```php
> $base = realpath(__DIR__ . '/pages');
> $path = realpath($base . '/' . ($_GET['page'] ?? ''));
> if ($path === false || !str_starts_with($path, $base . DIRECTORY_SEPARATOR)) {
>     http_response_code(404);
>     exit('Sayfa bulunamadi');
> }
> include $path;
> ```
>
> - **Sondaki ayırıcı önemli:** `DIRECTORY_SEPARATOR` yazılmazsa `pages_gizli` gibi adı aynı başlayan bir klasör de kontrolü geçer.
> - **PHP'de dizin sınırlamanın kolay yolu:** `open_basedir` ayarı, PHP'nin erişebileceği klasörleri sınırlar. Chroot kadar güçlü değildir, ek katman olarak kullanılır.
> - Beyaz listeli örnek: [Bölüm 1](01_File_Inclusion_Giri%C5%9F.md).

---
> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md) · ⬅️ [Bölüm 5](05_LFI_Uygulama.md)
