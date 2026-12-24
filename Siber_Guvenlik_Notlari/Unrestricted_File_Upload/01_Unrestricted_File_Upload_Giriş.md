---
title: "Bölüm 1 - Unrestricted File Upload Giriş"
ana-not: "[[00_Unrestricted_File_Upload_İndeks]]"
tarih: 2026-12-24
aliases:
  - Unrestricted File Upload Giriş
  - Kısıtlamasız Dosya Yükleme
  - Web Shell
tags:
  - siber-guvenlik
  - web
  - file-upload
---

# Bölüm 1 - Unrestricted File Upload Giriş

> 📚 [İndeks](00_Unrestricted_File_Upload_%C4%B0ndeks.md)

## Unrestricted File Upload (Kısıtlamasız Dosya Yükleme) Nedir?
Unrestricted File Upload (Kısıtlamasız Dosya Yükleme) zafiyetleri, web uygulamalarında dosya yükleme işlevlerinin güvensiz bir şekilde geliştirilmesi durumunda ortaya çıkan güvenlik zafiyetlerindendir. Modern web uygulamalarında dosya yükleme, kullanıcıların dosya eklemelerine veya profil resimlerini değiştirmelerine olanak tanıyan önemli bir işlevdir. Ancak, bu işlevsellik yeterince güvenli bir şekilde geliştirilmediğinde, **Remote Code Execution (Uzaktan Kod Çalıştırma)** ile sonuçlanan ciddi güvenlik riskleri oluşturmaktadır.

## File Upload Zafiyetlerinin Çalışma Mekanizması
Unrestricted file upload zafiyetleri, bir uygulamanın kullanıcı tarafından yüklenen dosyaları yeterli güvenlik kontrolleri olmadan kabul etmesi durumunda ortaya çıkan bir güvenlik zafiyetidir. Bu tür zafiyetler genellikle dosya türü, boyutu, adı veya içeriği doğrulanmadığında ortaya çıkar.

1. **Kullanıcı Dosya Yüklemesi:** Kullanıcı, bir dosya yükler (örneğin, profil resmi yükleme formu aracılığıyla).
2. **Yetersiz Doğrulama:** Yüklenen dosya, türü, boyutu veya içeriği açısından yeterince doğrulanmaz.
3. **Dosyanın Kabulü:** Sunucu, dosyayı kabul eder ve belirli bir dizine kaydeder.
4. **Saldırgan Kontrolü:** Saldırgan, kötü amaçlı bir dosya yükleyerek sunucuda rastgele kod çalıştırabilir veya hassas verilere erişebilir.

Bu durum, saldırganın sunucu üzerinde rastgele dosyalar yüklemesine ve potansiyel olarak sunucunun kontrolünü ele geçirmesine olanak tanır.

## Unrestricted File Upload Saldırılarının Etkileri
Unrestricted file upload saldırılarının etkileri oldukça ciddidir ve genellikle sistemin tamamen ele geçirilmesine yol açar. Bu saldırılar şu sonuçlara yol açabilir:

* **Yetkisiz Erişim:** Saldırgan, sunucudaki hassas dosyalara ve verilere erişebilir.
* **Veri Manipülasyonu:** Saldırgan, verileri değiştirebilir, silebilir veya yeni veriler ekleyebilir.
* **Hizmet (Servis) Kesintisi:** Saldırgan, sunucudaki kritik hizmetlerin durdurulmasına veya engellenmesine neden olabilir.
* **Backdoor (Arka Kapı) Yükleme:** Saldırgan, sunucuda arka kapılar oluşturarak gelecekteki saldırılara zemin hazırlayabilir.

## Temel Kavramlar
Zafiyetin tespit ve istismar aşamalarını daha iyi anlamak için bazı temel kavramları ve teknik terimleri bilmek önemlidir:

* **Backdoor (Arka Kapı):** Saldırganın, sistemde sürekli erişim sağlamak için yüklediği gizli komut dosyaları veya yazılımlar. Bu arka kapılar, saldırganların ileride sisteme yeniden erişim sağlamasına olanak tanır.
* **File Extension (Dosya Uzantısı):** Dosya türünü belirten dosya adı son eki. Saldırganlar, güvenlik kontrollerini atlatmak için dosya uzantılarını değiştirebilirler (örneğin, engellenen `.php` yerine `.phtml` ya da `.php5` kullanmak).
* **Whitelist/Blacklist (Beyaz Liste/Kara Liste):** İzin verilen (beyaz liste) veya yasaklanan (kara liste) dosya türlerini belirleyen güvenlik politikaları. Saldırganlar, bu listeleri atlatmak için farklı teknikler kullanabilirler.
* **Web Shell (Web Kabuğu):** Saldırganın sunucu üzerinde komut çalıştırabilmesi için yüklediği bir komut dosyası. Genellikle PHP, ASP veya diğer sunucu tarafı dillerinde yazılır.
* **MIME Type (Çok Amaçlı İnternet Posta Uzantıları Türü):** Dosyanın türünü belirten ve sunucuya dosyanın nasıl işleneceğini söyleyen bir internet standardı. Saldırganlar, yanlış MIME türleri belirterek güvenlik kontrollerini atlatabilirler. Örnek: `image/jpeg`, `image/png`, `text/html`, `application/json`
* **File Inclusion (Dosya Dahil Etme):** Bir dosyanın içeriğini başka bir dosyaya dahil etme işlemi. Saldırganlar, dosya yükleme zafiyetlerini kullanarak kötü amaçlı dosyaları dahil edebilirler.
* **Directory Traversal (Dizin Geçişi):** Dosya sisteminde izinsiz erişim sağlamak için kullanılan bir teknik. Saldırganlar, dosya yollarını manipüle ederek dizin yapısında gezinebilirler.
* **File Size Limit (Dosya Boyutu Limiti):** Yüklenen dosyanın maksimum boyutunu belirleyen kural. Saldırganlar, dosya boyutu limitlerini aşmak için dosya sıkıştırma veya parçalama tekniklerini kullanabilirler.

Bu terimler, kısıtlamasız dosya yükleme zafiyetlerinin tespit edilmesi ve istismar edilmesi sırasında sıkça kullanılır ve bu zafiyetlerin nasıl çalıştığını ve nasıl önlenebileceğini anlamak için önemlidir.

## Örnek Senaryolar
Dosya yükleme zafiyetleri, çeşitli uygulamalarda ve sistemlerde bulunabilir. Yaygın olarak görüldüğü yerler şunlardır:

* **Web Uygulamaları:** Özellikle kullanıcıların dosya yüklemesine izin veren formlar veya işlevler.
* **İçerik Yönetim Sistemleri (CMS):** Kullanıcıların dosya yükleyebildiği içerik yönetim sistemleri.
* **Dosya Paylaşım Platformları:** Kullanıcıların dosya yükleyebildiği ve paylaşabildiği platformlar.
* **İşletim Sistemi Betikleri:** Kullanıcıların yüklediği dosyaları işleyen betikler.

**Profil Resmi Yükleme Senaryosu:** Sosyal medya platformunda kullanıcılar profil resimlerini güncellerken, zararlı bir dosya resim dosyası olarak yüklenip sunucuda çalıştırılıyor, böylece saldırgan sunucuda komut çalıştırabiliyor.

**CV Yükleme Senaryosu:** İş başvuru portalında kullanıcılar özgeçmişlerini yüklerken, zararlı bir dosya PDF dosyası görünümünde yüklenip sunucuda çalıştırılıyor, bu da saldırganın sunucuda kontrol elde etmesine yol açıyor.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> `.phtml` veya `.php5` gibi uzantılar yalnızca sunucu onları PHP olarak çalıştıracak şekilde ayarlıysa işe yarar. Sunucu ayarının etkisi için: [Web Sunucusu](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/08_Web_Sunucusu.md).

---
> 📚 [İndeks](00_Unrestricted_File_Upload_%C4%B0ndeks.md) · ➡️ [Bölüm 2](02_Shell_Temelleri.md)
