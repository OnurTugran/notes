---
title: "Bölüm 7 - SQLMap Gelişmiş Özellikleri"
ana-not: "[[00_SQLMap_İndeks]]"
tarih: 2026-12-19
aliases:
  - SQLMap Gelişmiş Özellikleri
tags:
  - siber-guvenlik
  - web
  - sql-injection
  - sqlmap
---

# Bölüm 7 - SQLMap Gelişmiş Özellikleri

> 📚 [İndeks](00_SQLMap_%C4%B0ndeks.md)

SQLMap, birçok gelişmiş özelliği ile kullanıcılarına derinlemesine bir penetrasyon testi yapmasına imkan sunar. SQLMap'in sağladığı bazı gelişmiş özellikler ve kullanım örneklerine değinelim.

## HTTP İstek Dosyası ile Tarama
Burp Suite gibi bir proxy ile yakaladığımız isteği olduğu gibi bir dosyaya kaydedip `-r` parametresiyle SQLMap'e verebiliriz. Adres, başlıklar, çerezler ve gövde dosyadan okunur; uzun istekleri komut satırında yeniden yazmamız gerekmez.

**Örnek Kullanım**

```
sqlmap -r request_file.txt
```


```
POST /login.php HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36
Content-Type: application/x-www-form-urlencoded
Content-Length: 29
Connection: keep-alive

username=admin&password=admin
```

## POST Verisi ile Tarama
SQLMap, POST verisi ile gönderilen istekleri tarayabilir. Bu özellik, özellikle form tabanlı girişlerde ve verilerin POST metodu ile gönderildiği uygulamalarda kullanışlıdır.

**Örnek Kullanım**

```
sqlmap -u "http://example.com/login.php" --data="username=admin&password=admin"
```

## Oturum Yönetimi
SQLMap her hedef için bulduklarını (enjeksiyon noktası, teknik, çekilen veriler) kendiliğinden bir oturum dosyasına kaydeder: `~/.local/share/sqlmap/output/<hedef>`. Aynı komutu yeniden çalıştırdığımızda testleri baştan yapmaz, kaldığı yerden devam eder. Hedef değiştiyse ve baştan başlamak istiyorsak `--flush-session` kullanırız. Kaydedilmiş bir oturum dosyası `-s` parametresiyle de yüklenebilir.

**Örnek Kullanım**

```
sqlmap -u "http://example.com/vulnerable.php?id=1" --flush-session
```

## Özel Sorgular ve SQL Komutları Çalıştırma
SQLMap ile kendi SQL sorgularımızı çalıştırabiliriz. Tek bir sorgu için `--sql-query`, etkileşimli bir kabuk için `--sql-shell` kullanılır.

**Örnek Kullanım**

```
sqlmap -u "http://example.com/vulnerable.php?id=1" --sql-query="SELECT * FROM users"
```

## HTTP İstek Parametreleri
SQLMap, HTTP isteklerini düzenlemek için çeşitli parametreler sunar:

* `--cookie`: Oturum gerektiren sayfalarda çerezleri ekler.
* `-H` / `--headers`: İsteğe ek başlık ekler (ör. `-H "Authorization: Bearer <token>"`).
* `--user-agent`: İsteklerde kullanılacak User-Agent değerini değiştirir; `--random-agent` her taramada rastgele bir tarayıcı User-Agent'ı seçer.
* `--referer`: Referer başlığını özelleştirmek için kullanılır.
* `--delay`: İstekler arasında bekler (saniye); hedefi yormamak için kullanılır.

**Örnek Kullanım**

```
sqlmap -u "http://example.com/vulnerable.php?id=1" --cookie="PHPSESSID=abc123" --random-agent --referer="http://example.com"
```

## Tor ve Proxy Desteği
SQLMap istekleri bir proxy üzerinden ya da Tor ağı üzerinden gönderebilir. İkisi birlikte kullanılamaz.

* `--proxy`: İstekleri bir HTTP/SOCKS proxy'den geçirir. Burp Suite'i proxy olarak vermek, SQLMap'in gönderdiği istekleri incelemenin kolay bir yoludur.
* `--tor`: İstekleri yerelde çalışan Tor üzerinden gönderir; `--check-tor` Tor'un gerçekten kullanıldığını doğrular.

**Örnek Kullanım**

```
sqlmap -u "http://example.com/vulnerable.php?id=1" --proxy="http://127.0.0.1:8080"
sqlmap -u "http://example.com/vulnerable.php?id=1" --tor --check-tor
```

## İşletim Sistemine Erişim
Veritabanı kullanıcısının yetkileri yeterliyse SQLMap işletim sistemine de erişebilir:

* `--os-shell`: Etkileşimli bir işletim sistemi kabuğu sağlar.
* `--os-cmd`: Belirli bir işletim sistemi komutu çalıştırır.
* `--os-pwn`: Metasploit ile Meterpreter veya VNC gibi bir bağlantı açar.
* `--file-read` / `--file-write`: Sunucuda dosya okur ya da sunucuya dosya yazar.
* `--priv-esc`: Veritabanı süreci kullanıcısının ayrıcalıklarını yükseltmeyi dener.

---
> 📚 [İndeks](00_SQLMap_%C4%B0ndeks.md)
