---
title: "Bölüm 3 - Result-based Command Injection"
ana-not: "[[00_Command_Injection_İndeks]]"
tarih: 2026-12-26
aliases:
  - Result-based Command Injection
  - escapeshellarg
tags:
  - siber-guvenlik
  - web
  - command-injection
---

# Bölüm 3 - Result-based Command Injection

> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Command_Injection_Shell_Temelleri.md)

> [!WARNING]
> **Yasal uyarı**
> Payload'ları yalnızca kendi lab ortamında veya izinli hedeflerde dene.

Result-based Command Injection, bir uygulamanın kullanıcı girdisini doğrulamadan işletim sistemi komutu olarak çalıştırmasıyla ortaya çıkan zafiyettir. Bu tür saldırılarda saldırgan, komut çıktısını, sonucunu doğrudan görebilir ve işlemin sonucunu doğrulayabilir.

## Örnek Senaryo
```php
<?php

$user_command = $_GET['cmd'];

system($user_command);
?>
```

Bu PHP kodu, bir web isteği üzerinden `cmd` parametresi ile gönderilen kullanıcı komutunu doğrudan `system` fonksiyonu aracılığıyla işletim sistemine iletir ve çalıştırır, bu da potansiyel olarak güvenlik açıklarına yol açabilir.

Saldırgan URL'ye `?cmd=ls` eklerse, sunucudaki dosyaların listesini görebilir. Daha tehlikeli komutlarla sistemde yetkisiz işlemler yapabilir.

## Result-based Command Injection Saldırısı Örneği

### Uygulamanın İncelenmesi
DNS kayıtlarını sorgulayan ve sonucu ekrana bastıran DNS Lookup uygulaması incelenmektedir. DNS kayıtlarını sorgulamak için işletim sisteminde kurulu olan bir aracın (`dig`, `nslookup` vb.) kullanılma ihtimali düşünülerek Command Injection zafiyetinin varlığı değerlendirilmektedir.

Öncelikle uygulamanın işleyişini görmek amacıyla `google.com` adresi sorgulanmıştır. Sonucun sayfa içerisinde bastırıldığı görülmektedir.

```
┌─[root@workstation]─[~]
└──╼ #nslookup google.com
Server:		172.20.3.1
Address:	172.20.3.1#53

Name:	google.com
Address: 142.250.181.238
Name:	google.com
Address: 2a00:1450:4001:82f::200e
```

Merak edilip Linux işletim sisteminde bulunan DNS kayıt sorgulama araçları ile aynı adres sorgulandığında `nslookup` aracı ile benzer bir sonuca ulaşıldığı görülmektedir. Bu durum potansiyel bir Command Injection zafiyetinin varlığına işaret etmektedir.

### Zafiyetin Tespit Edilmesi
Adres girişinde shell komutu barındıran `; whoami` payload ile bir deneme yapılmıştır. Burada `;` ile uygulama içerisinde bulunan sistem komutlarının çalışmasının ardından payload içerisindeki komutun çalışması sağlanmıştır. `whoami` ise uygulamanın çalıştığı kullanıcının adını gösterir. Burada `www-data` olduğu görülmektedir.

`www-data`, genellikle web sunucusu yazılımlarının çalıştırdığı işlemlere ayrılmış, sınırlı izinlerle yapılandırılmış bir kullanıcıdır ve bu sayede web uygulamalarında güvenlik amacıyla kullanılır.

Bu aşamada birçok payload çeşidi denenebilir: `; whoami`, `google.com; whoami`, `| whoami`, `&& whoami`, `|| whoami`

İncelemelerin ardından yapılan tahminlere göre uygulamanın işletim sisteminde çalıştırdığı komut muhtemel olarak şu şekilde gözükecektir: `nslookup ; whoami`

Burada da `; ls` payload'u içerisinde bulunan `ls` komutu kullanılmıştır. Bulunulan dizin içerisindeki dosya ve dizinler listelenmiştir.

Bu aşamada Command Injection zafiyetinin varlığı kesinlikle doğrulanmış olunup işletim sistemi üzerinde izin verilen yetkiler ile istenilen işlemin yapılabileceği görülmektedir.

Ekstra olarak farklı bir payload ile de deneme yapılmıştır. Burada da önceki komut başarılı ise diğerini çalıştır anlamına gelen operatör `&&` kullanılmıştır. Önce `google.com` için DNS sorgulaması yaparak sonrasında `ls` komutunu çalıştırmıştır.

```bash
google.com && ls
```

Burada ise `||` kullanarak zafiyet tetiklenmeye çalışılmıştır. `||` dan önceki komut girdi verilmediği için başarısız olduğundan dolayı, ikinci komut çalıştırılmıştır.

```bash
|| whoami
```

## Kaynak Kod Analizi
Zafiyetin temel sebebi, kullanıcı tarafından gönderilen bir değeri doğrudan `nslookup` komutunda kullanmaktadır. Bu kod parçası, kullanıcı girdisini doğrudan ve kontrolsüz bir şekilde işletim sistemi komutlarına eklediği için Command Injection saldırılarına açık bir yapıdadır.

### Zafiyetli Kod Örneği
```php
<?php
  if (isset($_POST['query'])) {
    $query = $_POST['query'];

    $command = "nslookup $query"; // Vulnerable
    exec($command, $output); // Vulnerable

    if (!empty($output)) {
      echo '<div class="mt-3 mb-5 p-4" style="background-color:#f7f7f9;border-radius:13px;">';

      foreach ($output as $line) {
        echo '<code>' . htmlspecialchars($line) . '</code><br>';
      }

      echo '</div>';
    }
  }
?>
```

```php
  $command = "nslookup $query"; // Vulnerable
  exec($command, $output); // Vulnerable
```

Bu kodda, POST metodu ile alınan `query` parametresi, herhangi bir güvenlik önlemi alınmadan doğrudan `nslookup` komutunda kullanılıyor. Eğer "`query`" parametresi olarak `google.com; whoami` gibi bir komut gönderilirse, bu komut sunucunun işletim sisteminde çalıştırılabilir, bu da sistemin zarar görmesine neden olabilir.

### Güvenli Kod Örneği
```php
<?php
  if (isset($_POST['query'])) {
    $query = $_POST['query'];

    $safe_query = escapeshellarg($query); // Protection

    $command = "nslookup $safe_query";
    exec($command, $output);

    if (!empty($output)) {
      echo '<div class="mt-3 mb-5 p-4" style="background-color:#f7f7f9;border-radius:13px;">';

      foreach ($output as $line) {
        echo '<code>' . htmlspecialchars($line) . '</code><br>';
      }

      echo '</div>';
    }
  }
?>
```

```php
  $safe_query = escapeshellarg($query); // Protection

  $command = "nslookup $safe_query";
  exec($command, $output);
```

Bu kodda, `escapeshellarg()` fonksiyonu kullanılarak kullanıcı girdisi işletim sistemi komutları içinde güvenli bir şekilde kullanılmaktadır. Bu fonksiyon, alınan girdiyi bir komut argümanı olarak kullanılmak üzere uygun şekilde kaçış işlemi uygular, "`query`" parametresi içindeki potansiyel zararlı girdiler, zararsız hale getirilerek Command Injection saldırıları engellenmiş olur.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **`escapeshellarg()` ne yapar:** Girdiyi tek tırnak içine alır. `google.com; whoami` girdisi `nslookup 'google.com; whoami'` hâline gelir ve `;` ayırıcı olmaktan çıkar.
> - **Neyi engellemez:** Girdi `-` ile başlıyorsa program onu yine seçenek (parametre) olarak yorumlayabilir. Bu yüzden girdinin geçerli bir alan adı olduğu ayrıca beyaz listeyle doğrulanmalıdır.
> - **Daha sağlam çözüm:** DNS sorgusu için shell komutu yerine PHP'nin kendi fonksiyonu `dns_get_record()` kullanılabilir. Böylece girdi shell'e hiç gitmez.
> - **Çıktı boş gelirse:** `exec()` yalnızca standart çıktıyı döndürür, hata mesajları görünmez. Hataları da görmek için komutun sonuna `2>&1` eklenir.

---
> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Command_Injection_Shell_Temelleri.md) · ➡️ [Bölüm 4](04_Blind_Command_Injection.md)
