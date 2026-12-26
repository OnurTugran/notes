---
title: "Bölüm 1 - File Inclusion Giriş"
ana-not: "[[00_File_Inclusion_İndeks]]"
tarih: 2026-12-26
aliases:
  - File Inclusion Giriş
  - Dosya Dahil Etme Zafiyeti
tags:
  - siber-guvenlik
  - web
  - file-inclusion
---

# Bölüm 1 - File Inclusion Giriş

> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md)

File Inclusion zafiyetleri, web uygulamalarında oldukça yaygın olarak bulunabilen ve tehlikeli güvenlik açıklarından biridir. Bu zafiyetler, bir web uygulamasının kullanıcı girdilerini uygun şekilde doğrulamadığında ortaya çıkar ve saldırganların sunucu üzerindeki dosyalara erişmesine veya uzaktan zararlı dosyalar dahil etmesine olanak tanır.

File Inclusion zafiyetleri iki ana kategoriye ayrılır.

## 1. Local File Inclusion (LFI)
Saldırganların sunucu üzerindeki yerel dosyalara erişim sağlamasına olanak tanır. Bu yöntemle, saldırganlar sunucu üzerindeki hassas dosyaları okuyabilir ve sunucunun işleyişi hakkında kritik bilgilere erişebilir.

## 2. Remote File Inclusion (RFI)
Saldırganların uzaktaki bir sunucudan dosya dahil ederek zararlı kod çalıştırmasına olanak tanır. Bu yöntem, saldırganların kendi sunucularındaki zararlı dosyaları dahil etmesine ve sunucunun kontrolünü ele geçirmesine olanak tanır.

## File Inclusion Zafiyetlerinin Nedenleri
File Inclusion zafiyetleri, genellikle geliştiricilerin kullanıcı girdilerini yetersiz şekilde doğrulaması veya filtrelemesi sonucu ortaya çıkar. Web uygulamaları, dinamik olarak belirli dosyaları dahil etmek için kullanıcıdan dosya adı veya yol bilgisi alabilir. Eğer bu girdiler uygun şekilde kontrol edilmezse, saldırganlar bu girdileri manipüle ederek istenmeyen dosyalara erişebilir veya zararlı dosyaları sunucuya dahil edebilir.

### Örnek
PHP ile yazılmış bir web uygulamasının aşağıdaki gibi bir dosya dahil etme işlemi gerçekleştirdiğini varsayalım:

```php
<?php
    $file = $_GET['page'];
    include($file);
?>
```

Bu örnekte, kullanıcıdan alınan `page` parametresi doğrudan `include` fonksiyonuna aktarılıyor. Eğer kullanıcı `page=../../../etc/passwd` gibi bir değer gönderirse, uygulama sunucu üzerindeki `passwd` dosyasını dahil edebilir. Bu, saldırganın sunucunun yapılandırma dosyalarına ve diğer hassas bilgilerine erişim sağlamasına olanak tanır.

## File Inclusion Saldırılarının Riskleri
File Inclusion zafiyetleri, birçok ciddi güvenlik riskine yol açabilir:

* **Bilgi Sızması:** Saldırganlar, sunucunun yapılandırma dosyaları, kullanıcı veritabanları ve diğer hassas bilgileri okuyabilir.
* **Yetkisiz Erişim:** Saldırganlar, sunucunun dosya sistemine yetkisiz erişim sağlayarak kritik dosyalara müdahale edebilir.
* **Zararlı Kod Çalıştırma:** Özellikle RFI zafiyetlerinde, saldırganlar zararlı kodları sunucuya dahil ederek sunucunun kontrolünü ele geçirebilirler.
* **Servis Kesintisi:** Saldırganlar, sunucunun işleyişini bozarak hizmetin kesintiye uğramasına neden olabilirler.

## File Inclusion Zafiyetlerinden Korunma
File Inclusion zafiyetlerinden korunmanın en etkili yolu, kullanıcı girdilerini doğru şekilde doğrulamak ve filtrelemektir. Bunun yanı sıra, aşağıdaki güvenlik önlemleri de alınmalıdır:

* **Girdi Doğrulama ve Filtreleme:** Kullanıcı girdilerini sıkı bir şekilde doğrulamak ve potansiyel zararlı girdileri filtrelemek önemlidir.
* **Dosya Yolunu Sabitleme:** Dahil edilecek dosyaların yollarını sabitlemek ve sadece belirli dizinler içerisindeki dosyaların dahil edilmesine izin vermek.
* **Güvenlik Duvarları ve WAF Kullanımı:** Web Uygulama Güvenlik Duvarı (WAF) gibi araçlar kullanarak zararlı istekleri tespit etmek ve engellemek.
* **Güvenlik Güncellemeleri:** Web uygulamalarını ve sunucu yazılımlarını düzenli olarak güncelleyerek bilinen güvenlik açıklarını kapatmak.

File Inclusion zafiyetleri, doğru güvenlik önlemleri alındığında büyük ölçüde önlenebilir.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **`include` dosyayı yalnızca okumaz, çalıştırır:** Dahil edilen dosyanın içinde PHP kodu varsa uzantısı `.txt` ya da `.jpg` olsa bile çalışır. `readfile()` gibi fonksiyonlar ise dosyayı sadece ekrana basar. LFI'nin basit dizin geçişinden (path traversal) daha tehlikeli olmasının sebebi budur.
> - **RFI günümüzde daha nadirdir:** Çalışması için PHP'de `allow_url_include` ayarının açık olması gerekir, bu ayar varsayılan olarak kapalıdır.
> - **En sağlam korunma, beyaz liste:** Kullanıcıdan dosya yolu değil, yalnızca bir sayfa adı alınır. Listede olmayan her değer ana sayfaya gider:
>
>   ```php
>   $sayfalar = ['anasayfa' => 'home.php', 'iletisim' => 'contact.php'];
>   include $sayfalar[$_GET['page'] ?? ''] ?? 'home.php';
>   ```

---
> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md) · ➡️ [Bölüm 2](02_Local_File_Inclusion_LFI.md)
