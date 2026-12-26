---
title: "Bölüm 5 - LFI Uygulama"
ana-not: "[[00_File_Inclusion_İndeks]]"
tarih: 2026-12-26
aliases:
  - LFI Uygulama
  - LFI Lab Örneği
tags:
  - siber-guvenlik
  - web
  - file-inclusion
  - lfi
---

# Bölüm 5 - Uygulama

> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md) · ⬅️ [Bölüm 4](04_Remote_File_Inclusion_RFI.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

Şimdi öğrendiklerimiz ile ilgili uygulama yapalım. Uygulama için Local File Inclusion zafiyeti bulunan örnek bir web uygulaması kullanacağız.

## Genel Bakış
Uygulamaya ilk gittiğimizde bizi aşağıdaki sayfa karşılıyor.

Görselde de görüldüğü üzere bizi 404 - Page Not Found sayfası karşılıyor. Sayfayı incelediğimizde URL'deki `page` parametresi dikkatimizi çekiyor. Bu parametre `404.php` şeklinde bir değer alıyor.

Bu durumda aklımıza ilgili parametreyi manipüle ederek farklı dosyalara erişmek geliyor.

## Zafiyetin Tespiti
Öncelikle zafiyetin varlığını tespit etmek için parametredeki değeri silerek uygulamanın nasıl tepki verdiğine bakalım.

Evet gördüğünüz gibi parametreyi boş bıraktığımızda uygulama bize hata mesajı döndü. Hata mesajına baktığımızda ilgili dizinde index.php dosyasının bulunamadığını söylüyor.

## Zafiyetin İstismar Edilmesi
Zafiyetin varlığını tespit ettik ve şimdi sırada bu zafiyeti kullanarak sistemdeki hassas dosyalara ulaşmak var.

Amacımız `/etc/passwd` dosyasına erişmek. Bunun için şu payloadı kullanacağız: `../../../../etc/passwd`.

LFI zafiyetini tespit etmeyi ve istismar etmeyi başardık!

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **Payload nereye yazılır:** URL'deki `page` parametresinin değerine: `index.php?page=../../../../etc/passwd`
> - **Hata mesajı yolu ele verir:** Mesajda dosyanın arandığı dizin yazıyorsa kaç tane `../` gerektiği oradan sayılır. Örneğin `/var/www/html/pages/` için 4 tane yeter. Bu yüzden canlı ortamda PHP'nin `display_errors` ayarı kapalı olmalıdır.
> - **Çalışmazsa:** Filtre belirtileri ve denenecek yöntemler tablosu [Bölüm 3](03_LFI_Bypass_Y%C3%B6ntemleri.md)'te.

---
> 📚 [İndeks](00_File_Inclusion_%C4%B0ndeks.md) · ⬅️ [Bölüm 4](04_Remote_File_Inclusion_RFI.md) · ➡️ [Bölüm 6](06_File_Inclusion_%C3%96nleme_Y%C3%B6ntemleri.md)
