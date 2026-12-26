---
title: "Bölüm 2 - Shell Temelleri (Command Injection)"
ana-not: "[[00_Command_Injection_İndeks]]"
tarih: 2026-12-26
aliases:
  - Shell Operatörleri
  - Komut Ayırıcılar
tags:
  - siber-guvenlik
  - web
  - command-injection
  - shell
---

# Bölüm 2 - Shell Temelleri

> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 1](01_Command_Injection_Giri%C5%9F.md)

Command Injection saldırılarına karşı savunma ve istismar tekniklerini anlamak için farklı işletim sistemlerinde yaygın olarak kullanılan shell komutları ve operatörlerine hâkim olmak önemlidir. Hem Linux hem de Windows ortamlarında kullanılan komut ve operatörleri aşağıda anlatılmıştır.

## Linux'ta Sık Kullanılan Komutlar
| Komut | Açıklama |
|---|---|
| `whoami` | Geçerli kullanıcı hesabının adını gösterir. |
| `hostname` | Sistemin ana bilgisayar adını gösterir. |
| `ifconfig` | Ağ arabirimlerinin yapılandırmasını ve durumunu görüntüler. |
| `ping` | Belirli bir IP adresine veya ana bilgisayar adına veri gönderir. |
| `id` | Kullanıcı veya grup kimliği bilgilerini gösterir. |
| `uname` | İşletim sistemi ile ilgili bilgileri verir. |
| `ls` | Dizin içeriğini listeler. |
| `pwd` | Mevcut çalışma dizinini gösterir. |
| `cd` | Çalışma dizinini değiştirir. |
| `cat` | Dosyanın içeriğini ekrana basar. |
| `touch` | Boş bir dosya oluşturur veya bir dosyanın zaman damgasını günceller. |
| `rm` | Dosya veya dizinleri siler. |
| `grep` | Metin dosyasında belirli bir deseni arar. |
| `find` | Dizinlerde dosya veya dizin arar. |
| `wget` | Belirtilen URL'den dosya indirir. |
| `curl` | URL'lerden veri alır veya gönderir. |
| `echo` | Bir metin veya değişken içeriğini ekrana basar. |
| `chmod` | Dosya izinlerini değiştirir. |
| `chown` | Dosya veya dizin sahipliğini değiştirir. |
| `sleep` | Belirli bir süre boyunca bekler. |

## Windows'ta Sık Kullanılan Komutlar
| Komut | Açıklama |
|---|---|
| `whoami` | Geçerli kullanıcı hesabının adını gösterir. |
| `hostname` | Bilgisayarın ana bilgisayar adını gösterir. |
| `ipconfig` | Ağ yapılandırması ve durumu hakkında bilgi verir. |
| `ping` | Belirli bir IP adresine veya ana bilgisayar adına veri gönderir. |
| `net user` | Kullanıcı hesapları hakkında bilgi verir veya kullanıcı hesaplarını yönetir. |
| `systeminfo` | Bilgisayar hakkında genel sistem bilgilerini listeler. |
| `dir` | Dizin içeriğini listeler. |
| `cd` | Çalışma dizinini değiştirir. |
| `type` | Dosyanın içeriğini görüntüler. |
| `echo` | Bir metin veya değişken içeriğini ekrana basar. |
| `copy` | Dosya veya dizinleri kopyalar. |
| `del` | Dosyaları siler. |
| `findstr` | Metin dosyasında belirli bir deseni arar. |
| `powershell` | Windows PowerShell'de komut çalıştırır. |
| `timeout` | Belirli bir süre boyunca bekler. |

## Shell Operatörleri
Shell operatörleri, komutların nasıl işleneceğini ve yönlendirileceğini belirlemek için kullanılır.

| Operatör Adı | Anlamı | Örnek Kullanımı |
|---|---|---|
| `\|` | Bir komutun çıktısını diğer komutun girdisi olarak kullanır. | Linux: `ls \| grep "txt"` - ls çıktısını grep ile filtreleyerek "txt" dosyalarını arar.<br>Windows: `dir \| findstr "txt"` - dir çıktısını findstr ile filtreleyerek "txt" dosyalarını arar. |
| **Redirect (Yönlendirme)** | Komutların giriş ve çıkışlarını yönlendirir. |  |
| `>` | Bir komutun çıktısını belirli bir dosyaya yazar. | Linux: `ls > output.txt` - ls çıktısını output.txt dosyasına yazar.<br>Windows: `ipconfig > output.txt` - ipconfig çıktısını output.txt dosyasına yazar. |
| `>>` | Bir komutun çıktısını dosyanın sonuna ekler. | Linux: `echo "Log" >> log.txt` - "Log" ifadesini log.txt dosyasının sonuna ekler.<br>Windows: `echo "Log" >> log.txt` - "Log" ifadesini log.txt dosyasının sonuna ekler. |
| `<` | Bir komutun girdisini bir dosyadan alır. | Linux: `sort < input.txt` - input.txt dosyasındaki veriyi sıralar ve ekrana basar.<br>Windows: `sort < input.txt` - input.txt dosyasındaki veriyi sıralar ve ekrana basar. |
| **Logical Operators (Mantıksal Operatörler)** | Komutları koşullu olarak birbirine bağlar. |  |
| `;` | Komutları sıralı olarak çalıştırır, bağımsız komutlar arasındaki sınırı belirtir. | Linux: `echo "One"; echo "Two"` - İlk echo tamamlandığında, ikinci echo çalışır.<br>Windows (cmd): `echo One & echo Two` - cmd'de komutları sıralı çalıştıran ayırıcı `&`'dir; `;` ayırıcı değildir. |
| `&&` | İlk komut başarılı olursa, ikinci komut çalışır. | Linux: `mkdir new_dir && cd new_dir` - mkdir başarılı olursa cd ile yeni dizine geçer.<br>Windows: `mkdir new_dir && cd new_dir` - mkdir başarılı olursa cd ile yeni dizine geçer. |
| `\|\|` | İlk komut başarısız olursa, ikinci komut çalışır. | Linux: `ls \|\| echo "Listing failed"` - ls komutu başarısız olursa, echo mesaj verir.<br>Windows: `dir \|\| echo "Listing failed"` - dir komutu başarısız olursa, echo mesaj verir. |
| **Background Execution (`&`)** | Komutu arka planda çalıştırır. | Linux: `sleep 5 &` - sleep komutu beş saniye boyunca arka planda çalışır.<br>Windows: `start /b timeout 5` - timeout komutu arka planda çalışır (cmd'de `&` arka plan değil, komut ayırıcıdır). |
| **Command Substitution (Komut Değiştirme)** | Bir komutun çıktısını başka bir komutta kullanır. |  |
| `$()` | Alt komutun çıktısını ana komutta argüman olarak kullanır. | Linux: `echo $(date)` - date komutunun çıktısını echo ile ekrana basar. |
| `` ` ` `` | Aynı şekilde alt komutun çıktısını argüman olarak kullanır. | ``files=`ls` `` - `ls` çıktısını `files` değişkenine atar. |
| **Grouping Commands (Komut Gruplama)** | Birden fazla komutu tek bir işlemde yürütür. |  |
| `()` | Komutları yeni bir subshell'de yürütür. | Linux: `(ls)` - Dosyaları listeler. |
| `{}` | Komutları mevcut Shell'de çalıştırır. | Linux: `{ ls; }` - Dosyaları listeler. |
| **Escape Characters (`\`)** | Özel karakterlerin özel işlevini ortadan kaldırır ve bunları doğrudan kullanır. | Linux: `echo \"Special text\"` - Çift tırnakları ekrana yazdırır. |

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **`|` ile `||` farkı:** `|` kullanıldığında ikinci komut, birincisi başarısız olsa da çalışır. `||` kullanıldığında yalnızca birincisi başarısız olursa çalışır.
> - **URL'de `&` kullanımı:** `&` URL'de parametreleri ayırır. Değerin içinde göndermek için `%26` olarak kodlanmalıdır.
> - **PowerShell farkı:** Tablodaki Windows örnekleri cmd içindir. PowerShell'de komut ayırıcı `;` karakteridir, `&&` ve `||` ise yalnızca PowerShell 7 ve sonrasında çalışır.
> - Komut tablolarıyla ilgili ek bilgiler (`ifconfig`, `copy`, `timeout`): [Unrestricted File Upload - Shell Temelleri](../Unrestricted_File_Upload/02_Shell_Temelleri.md).

---
> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 1](01_Command_Injection_Giri%C5%9F.md) · ➡️ [Bölüm 3](03_Result-based_Command_Injection.md)
