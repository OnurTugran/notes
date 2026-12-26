---
title: "Bölüm 3 - Zafiyeti Tespit Etmek"
ana-not: "[[00_Unrestricted_File_Upload_İndeks]]"
tarih: 2026-12-26
aliases:
  - File Upload Zafiyeti Tespiti
  - Güvenli Dosya Yükleme Kodu
tags:
  - siber-guvenlik
  - web
  - file-upload
  - web-shell
---

# Bölüm 3 - Zafiyeti Tespit Etmek

> 📚 [İndeks](00_Unrestricted_File_Upload_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Shell_Temelleri.md)

> [!WARNING]
> **Yasal uyarı**
> Bu testleri yalnızca kendi lab ortamında veya izinli hedeflerde yap.

Unrestricted File Upload zafiyetini tespit etmenin ilk adımı, dosya yükleme işleminin doğru şekilde sınırlandırılıp sınırlandırılmadığını kontrol etmektir. Aşağıdaki belirtiler, bir dosya yükleme işlevinin güvenli olmadığını gösterebilir:

* Dosya türü kontrolü yapılmıyor veya yetersiz yapılıyor.
* Yüklenen dosya adlarında ve yollarında tehlikeli karakterler bulunabiliyor.
* Dosya boyutu kontrolleri eksik veya tamamen yok.
* Yüklenen dosyalar doğrudan erişilebilir ve çalıştırılabilir durumda.

## Test Yöntemleri
Zafiyeti tespit etmek için çeşitli test yöntemleri kullanılabilir:

### Dosya Türü Kontrolü
* Farklı türde dosyalar yüklemeyi denemek (örneğin, `.jpg`, `.php`, `.asp`, `.exe`).
* Sunucunun bu dosyaları kabul edip etmediğini kontrol etmek

### Dosya İçeriği Kontrolü
* Dosya içeriğini değiştirerek (örneğin, bir `.gif` dosyasının içine PHP kodu ekleyerek) yüklemeyi denemek.
* Yüklenen dosyanın içeriğinin sunucuda nasıl işlendiğini kontrol etmek.

### MIME Türü Kontrolü
* Dosyanın MIME türünü değiştirerek yüklemeyi denemek (örneğin, `.php` dosyasının MIME türünü `image/jpeg` olarak ayarlamak).
* Sunucunun bu dosyayı kabul edip etmediğini kontrol etmek.

### Dosya Adı ve Yol Kontrolü
* Dosya adlarında ve yollarında tehlikeli karakterler kullanarak yüklemeyi denemek. (örneğin, `../../` gibi dizin geçiş karakterleri).
* Sunucunun bu dosyaları kabul edip etmediğini ve doğru dizinde saklayıp saklamadığını kontrol etmek.

### Dosya Boyutu Kontrolü
* Çok büyük dosyalar yüklemeyi denemek.
* Sunucunun dosya boyutu limitlerini nasıl kontrol ettiğini ve büyük dosyaları kabul edip etmediğini kontrol etmek.

## Unrestricted File Upload Saldırısı Örneği

### Uygulamanın İncelenmesi
Dosya yöneticisi (File Manager) isimli bir uygulama incelenmektedir. Sayfada yer alan bir uyarı kutusu ile yüklenmesine izin verilen dosya formatlarının `gif`, `jpg`, `jpeg`, `png` olduğu görülmektedir. Fakat arka planda yapılan kontrollerde bir güvenlik zafiyeti olabileceği ve bu sebeple Unrestricted File Upload zafiyetinin varlığı değerlendirilmektedir.

Uygulamanın işleyişini takip etmek amacıyla png uzantılı bir görsel dosyası yüklenmiştir. Başarıyla yüklendiği görülmektedir.

### Zafiyetin Tespit Edilmesi
Zafiyetin varlığının tespit edilmesi ve istismar edilmesi aşamasında sistemde izinsiz işlem yapmaya neden olabilecek php uzantılı web shell gibi zararlı dosyalar yüklenmeye çalışılacaktır.

Hedef sistem php dili ile yazıldığından dolayı php dili kullanılarak `cmd.php` isimli bir web shell dosyası hazırlanmıştır. Aşağıda kaynak kodu verilmiştir:

```php
<?php
    if (isset($_GET['cmd'])) {
        system($_GET['cmd']);
    }
?>
```

Shell dosyasının başarılı bir şekilde sisteme yüklendiği ve herhangi bir filtrelemenin olmadığı görülmektedir. Burada Unrestricted File Upload zafiyetinin varlığından söz edilebilir. Yüklenen dosyanın yolunu ekranda vermektedir. O halde izin verilen yetkiler ile istenilen shell komutu işletim sistemi üzerinde çalıştırılabilecektir.

Uygulamanın işletim sisteminde hangi kullanıcının yetkileriyle çalıştığını gösteren `whoami` komutu çalıştırılmıştır.

Mevcut çalışma dizinini gösteren `pwd` komutu çalıştırılmıştır.

Dizinin içeriğini gösteren `ls` komutu çalıştırılmıştır.

## Kaynak Kod Analizi
Unrestricted File Upload zafiyeti, dosya yükleme işlemi sırasında yeterli güvenlik kontrollerinin yapılmamasından kaynaklanır. Bu zafiyet, saldırganların zararlı dosyaları yükleyerek sunucuda komut çalıştırmasına veya hassas verilere erişmesine olanak tanır. Zafiyetin ortaya çıkış nedeni, dosya türü, boyutu, uzantısı ve içeriği gibi önemli doğrulamaların eksik olmasıdır.

### Zafiyetli Kod Örneği
Aşağıdaki PHP kodu, bir dosya yükleme işlemini gerçekleştirmektedir. Ancak, bu kodda dosya türü, boyutu veya içeriği ile ilgili herhangi bir güvenlik kontrolü bulunmamaktadır.

```php
<?php
    if( isset($_POST['submit']) ){

        $tmpName = $_FILES['input_image']['tmp_name'];
        $fileName = $_FILES['input_image']['name'];

        if(!empty($fileName)){
            if(!file_exists("uploads")){
                mkdir("uploads");
            }

            $uploadPath = "uploads/".$fileName;

            if( @move_uploaded_file($tmpName,$uploadPath) ){
                $status = "success";

            }else{
                $status = "unsuccess";
            }
        }else{
            $status = "empty";
        }
    }
?>
```

Bu kod, dosya türünü, MIME türünü veya dosya uzantısını doğrulamadan dosyayı yükler ve `uploads` dizinine kaydeder. Bu, zararlı dosyaların yüklenmesine ve sunucuda çalıştırılmasına olanak tanır.

### Güvenli Kod Örneği
Aşağıda, dosya yükleme işlemi sırasında gerekli güvenlik kontrollerinin yapıldığı güvenli bir kod örneği bulunmaktadır:

```php
<?php
    if( isset($_POST['submit']) ){

        $allowedTypes = ['image/jpeg', 'image/png', 'image/gif']; // PROTECTION
        $allowedExtensions = ['jpg', 'jpeg', 'png', 'gif']; // PROTECTION

        $fileType = mime_content_type($_FILES['input_image']['tmp_name']);
        $tmpName = $_FILES['input_image']['tmp_name'];
        $fileName = basename($_FILES['input_image']['name']);
        $fileExtension = strtolower(pathinfo($fileName, PATHINFO_EXTENSION));

        $uploadPath = "uploads/" . $fileName;

        // Check if file type and extension are allowed
        if (in_array($fileType, $allowedTypes) && in_array($fileExtension, $allowedExtensions)) {
            // Check if file already exists
            if (file_exists($uploadPath)) {
                $status = "file_exists";
            } else {
                // Create uploads directory if not exists
                if (!file_exists("uploads")) {
                    mkdir("uploads", 0755);
                }

                // Move uploaded file to the uploads directory
                if (@move_uploaded_file($tmpName, $uploadPath)) {
                    $status = "success";
                } else {
                    $status = "unsuccess";
                }
            }
        } else {
            $status = "invalid_type_or_extension";
        }
    }
?>
```

Bu güvenli kod örneğinde:

* **Dosya Türü Kontrolü:** `mime_content_type` fonksiyonu ile dosyanın MIME türü kontrol edilmekte ve sadece belirli türdeki dosyaların (JPEG, PNG, GIF) yüklenmesine izin verilmektedir.
* **Dosya Uzantısı Kontrolü:** `pathinfo` fonksiyonu ile dosyanın uzantısı kontrol edilmekte ve sadece belirli uzantıların (`jpg`, `jpeg`, `png`, `gif`) yüklenmesine izin verilmektedir.
* **Dosya Adı Kontrolü:** `basename` fonksiyonu ile dosya adı güvenli hale getirilmekte ve dizin geçiş saldırılarına karşı korunmaktadır.
* **Dizin Kontrolü:** `uploads` dizini yoksa oluşturulmakta ve dizin izinleri ayarlanmaktadır.
* **Dosya Varoluş Kontrolü:** Aynı isimde bir dosya varsa uyarı verilmekte ve işlem iptal edilmektedir.
* **Güvenli Dosya Taşıma:** `move_uploaded_file` fonksiyonu ile dosya güvenli bir şekilde belirtilen dizine taşınmaktadır.

Bu kontroller, zararlı dosyaların yüklenmesini ve sunucuda çalıştırılmasını önlemeye yardımcı olur.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **Komut çalıştırma:** Yüklenen shell'e komut, URL'deki `cmd` parametresiyle verilir. Örnek: `http://hedef/uploads/cmd.php?cmd=whoami`
> - **Güvenli kodda eksik kalanlar:** Örnekte dosya boyutu kontrolü yok, dosya kullanıcının verdiği isimle ve web'den erişilebilen bir dizine kaydediliyor. Daha sağlam bir çözüm için boyut sınırı koymak, dosyaya rastgele isim vermek ve `uploads` dizininde PHP çalıştırmayı kapatmak (ya da dosyaları web kök dizininin dışında tutmak) gerekir.
> - **MIME kontrolü tek başına yetmez:** İçine PHP kodu eklenmiş geçerli bir GIF, `mime_content_type` kontrolünden `image/gif` olarak geçebilir. Bu örnekte asıl engel uzantı beyaz listesidir.

---
> 📚 [İndeks](00_Unrestricted_File_Upload_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Shell_Temelleri.md) · ➡️ [Bölüm 4](04_Filtre_Atlatma_Teknikleri.md)
