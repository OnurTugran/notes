---
title: "Bölüm 2 - Shell Temelleri"
ana-not: "[[00_Unrestricted_File_Upload_İndeks]]"
tarih: 2026-12-24
aliases:
  - Shell Temelleri
  - Linux ve Windows Shell Komutları
tags:
  - siber-guvenlik
  - web
  - file-upload
  - shell
---

# Bölüm 2 - Shell Temelleri

> 📚 [İndeks](00_Unrestricted_File_Upload_%C4%B0ndeks.md) · ⬅️ [Bölüm 1](01_Unrestricted_File_Upload_Giri%C5%9F.md)

Unrestricted File Upload saldırılarına karşı savunma ve istismar tekniklerini anlamak için farklı işletim sistemlerinde yaygın olarak kullanılan shell komutları ve operatörlerine hâkim olmak önemlidir. Hem Linux hem de Windows ortamlarında kullanılan komutlar aşağıda anlatılmıştır.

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

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - Güncel Linux dağıtımlarında `ifconfig` kurulu olmayabilir, yerine `ip a` kullanılır.
> - Windows'ta `copy` bir dizin verildiğinde yalnızca içindeki dosyaları kopyalar. Alt dizinlerle birlikte kopyalamak için `xcopy /E` veya `robocopy /E` kullanılır.
> - Web shell gibi etkileşimsiz ortamlarda `timeout` hata verebilir. Bekletmek için `ping -n 6 127.0.0.1` (yaklaşık 5 saniye) kullanılabilir.
> - Linux komutlarının ayrıntılı anlatımı: [Linux Komutları](../Linux_Komutlar%C4%B1/00_Linux_Komutlar%C4%B1.md).
> - Shell operatörleri (pipe, yönlendirme, `;`, `&&`): [Command Injection - Shell Temelleri](../Command_Injection/02_Command_Injection_Shell_Temelleri.md).

---
> 📚 [İndeks](00_Unrestricted_File_Upload_%C4%B0ndeks.md) · ⬅️ [Bölüm 1](01_Unrestricted_File_Upload_Giri%C5%9F.md) · ➡️ [Bölüm 3](03_Zafiyeti_Tespit_Etmek.md)
