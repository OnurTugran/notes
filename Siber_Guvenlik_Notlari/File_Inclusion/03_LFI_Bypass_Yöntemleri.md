---
title: "Bölüm 3 - LFI Bypass Yöntemleri"
ana-not: "[[00_File_Inclusion_İndeks]]"
tarih: 2026-12-26
aliases:
  - LFI Bypass
  - LFI Filtre Atlatma
  - Path Traversal Bypass
tags:
  - siber-guvenlik
  - web
  - file-inclusion
  - lfi
  - filtre-atlatma
---

# Bölüm 3 - Bypass Yöntemleri

> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Local_File_Inclusion_LFI.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

Local File Inclusion (LFI) zafiyetlerine karşı birçok web uygulaması çeşitli koruma mekanizmaları uygular. Ancak, bu korumalar genellikle yeterli değildir ve çeşitli bypass teknikleri kullanılarak aşılabilir.

## 1. Dizin Geçişi Filtreleri (Path Traversal Filters)
Bazı web uygulamaları, dizin geçişlerini (`../`) engellemek için basit bir arama ve değiştirme filtresi kullanır. Bu filtreler, `../` alt dizelerini kaldırarak dizin geçiş saldırılarını önlemeyi amaçlar.

**Örnek Kod Parçacığı**

```php
$language = str_replace('../', '', $_GET['language']);
```

Bu kod, `../` alt dizelerini kaldırarak dizin geçişini engellemeyi hedefler. Ancak, bu filtreler genellikle yetersizdir çünkü girdiyi sadece bir kez işler ve çıktıya yeniden filtre uygulamaz. Bu nedenle, `....//` gibi girdiler kullanarak filtreyi aşmak mümkündür.

**Bypass Yöntemi**

```
https://example.com/index.php?language=....//....//....//....//etc/passwd
```

* **Gönderdiğimiz Payload:** `....//....//....//....//etc/passwd`
* **Filtrelendikten Sonraki Hali:** `../../../../etc/passwd`

Bu şekilde, `../` alt dizeleri kaldırıldıktan sonra hala dizin geçişi gerçekleştirebiliriz. Benzer şekilde, `..././` gibi alt dizeler de kullanılabilir; filtre içteki `../` parçasını sildikten sonra geriye yine `../` kalır.

## 2. Kodlama (Encoding)
Bazı web uygulamaları, LFI ile ilgili karakterleri içeren girdileri engelleyen filtreler kullanır. Ancak, bu filtreler URL kodlama kullanılarak aşılabilir. URL kodlama, kötü karakterleri içermeyen ancak yine de çözülerek dizin geçişi sağlayacak bir giriş sağlar.

Örneğin, `.` ve `/` karakterlerini içeren girdiler engelleniyorsa, `../` dizesini `%2e%2e%2f` olarak URL kodlayabiliriz.

```
https://example.com/index.php?language=%2e%2e%2f%2e%2e%2f%2e%2e%2f%2e%2e%2f%65%74%63%2f%70%61%73%73%77%64
```

Bu yöntem, filtrenin istek çözülmeden önce ham URL üzerinde çalıştığı durumlarda (ör. WAF veya web sunucusu kuralları) işe yarar: filtre `../` görmez, değer daha sonra çözülür ve `/etc/passwd` dosyası okunur. PHP, `$_GET` değerlerini uygulama koduna ulaşmadan önce bir kez çözer; bu nedenle uygulama kodundaki bir filtre (ör. yukarıdaki `str_replace`) tek URL kodlamasıyla aşılamaz.

**Not:** URL encoding ve decoding işlemleri için kullanılabilecek birçok çevrimiçi site vardır, buralardan yararlanılabilir.

## 3. İzin Verilen Yollar (Approved Paths)
Bazı web uygulamaları, dosyanın belirli bir dizin altında olmasını sağlamak için düzenli ifadeler (regex) kullanır.

**Örnek**

```php
if(preg_match('/^\.\/languages\/.+$/', $_GET['language'])) {
    include($_GET['language']);
} else {
    echo 'Invalid path specified!';
}
```

Yukarıdaki kod parçacığında, kullanıcıdan gelen GET parametresinin `./languages/` ile başlayıp başlamadığı kontrol ediliyor. Bu filtreyi aşmak için, sunucu tarafından izin verilen yol ile başlamalı ve ardından `../` kullanarak kök dizine dönmeliyiz:

```
https://example.com/index.php?language=./languages/../../../../etc/passwd
```

Bu yöntem, izin verilen yolu kullanarak filtreyi aşar ve dizin geçişi gerçekleştirir.

## 4. Null Byte Enjeksiyonu
Bazı web uygulamaları, girdi dizesine belirli bir uzantı ekleyerek (örneğin `.php`) dosya dahil etme işlemini sınırlar:

```php
include($_GET['language'] . '.php');
```

PHP 5.3.4'ten eski sürümlerde bu sınırlama null byte (`%00`) enjeksiyonu kullanılarak aşılabilir. PHP 5.3.4 ve sonrasında null byte içeren dosya yolları reddedildiği için bu yöntem güncel sürümlerde çalışmaz.

Null byte, dizeyi sonlandırır ve sonraki karakterleri yok sayar.

**Null Byte Karakteri:** `%00`

```
https://example.com/index.php?language=/etc/passwd%00
```

Bu şekilde, `.php` uzantısı yok sayılır ve `/etc/passwd` dosyası dahil edilir.

## 5. Çift Kodlama (Double Encoding)
Bazı durumlarda, tek bir URL kodlama yeterli olmaz ve daha güçlü filtreler uygulanır. Bu tür filtreleri aşmak için, çift kodlama kullanabiliriz. Çift kodlama, girdinin iki kez URL encoding ile kodlanması anlamına gelir ve filtrelerin aşılmasını sağlar.

```
https://example.com/index.php?language=%252e%252e%252f%252e%252e%252f%252e%252e%252f%252e%252e%252f%65%74%63%252f%70%61%73%73%77%64
```

Bu örnekte `%25`, `%` işaretinin kodlanmış hâlidir. İlk çözmede `%252e` → `%2e` olur ve filtre `../` görmez. Uygulama değeri filtreden sonra ikinci kez çözüyorsa (ör. `urldecode()` ile) `../` ortaya çıkar ve dizin geçişi gerçekleşir.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> **Hangi durumda hangisi denenir:**
>
> | Belirti | Denenecek yöntem |
> |---|---|
> | Hata mesajındaki yolda `../` parçaları silinmiş | `....//` veya `..././` |
> | İstek uygulamaya ulaşmadan engelleniyor (WAF) | URL kodlama, olmazsa çift kodlama |
> | "Invalid path" gibi bir uyarı geliyor | İzin verilen klasörle başlayıp `../` ile çıkmak |
> | Hata mesajında sona `.php` eklendiği görülüyor | Güncel PHP'de null byte çalışmaz, [Bölüm 2](02_Local_File_Inclusion_LFI.md)'deki `php://filter` denenir |
>
> **Savunma tarafı:** `../` silmek yerine, dosya yolu `realpath()` ile çözülüp sonucun izin verilen klasörün içinde olup olmadığına bakılmalı ya da [Bölüm 1](01_File_Inclusion_Giri%C5%9F.md)'deki gibi beyaz liste kullanılmalıdır.

---
> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Local_File_Inclusion_LFI.md) · ➡️ [Bölüm 4](04_Remote_File_Inclusion_RFI.md)
