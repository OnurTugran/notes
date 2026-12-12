---
title: "Gobuster"
ana-not: "[[00_Dizin_Tarama_Indeks]]"
tarih: 2026-12-09
aliases:
  - Gobuster
  - gobuster dir
tags:
  - siber-guvenlik
  - dizin-tarama
  - web-hacking
  - gobuster
  - arac
---

# Gobuster

> ◀ [Manuel Keşif](02_Manuel_Kesif.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Feroxbuster](04_Feroxbuster.md) ▶

Siber güvenlik alanında popüler bir araçtır. Web sunucularında **gizli dizinleri, dosyaları ve alt alan adlarını** kaba kuvvet (brute-force) ve sözlük saldırıları yöntemiyle keşfeder. Go ile yazıldığı için hızlı ve verimlidir; komut satırından çalışır.

Çalışma mantığı: Önceden belirlenmiş bir **wordlist** kullanarak hedef sitedeki olası dosya ve dizin adları için HTTP/HTTPS istekleri gönderir. Sunucunun yanıtına bakarak hangi dosya veya dizinlerin gerçekten var olduğunu ve erişilebilir olduğunu belirler.

> Araca genel bakış, çalışma modları ve diğer araçlarla karşılaştırma: [Giriş](01_Giris_Dizin_Tarama.md)
> Alt alan adı için `dns` ve `vhost` modları: [Web Bilgi Toplama - Subdomain Enumeration](../Web_Uygulamalar%C4%B1nda_Bilgi_Toplama/09_Subdomain_Enumeration.md)

## Özellikler

- **Hızlı performans:** Go ile yazıldığı için çok hızlı çalışır.
- **Çoklu mod:** Dizin taraması, alt alan adı keşfi ve daha fazlası için farklı modlar.
- **Esneklik:** Eşzamanlı iş parçacığı (thread) sayısı, zaman aşımı süresi, user-agent ve çerezler gibi parametreler özelleştirilebilir.

---

## dir Mode

Dizin taraması için kullanılan moddur.

```bash
gobuster dir --help
```

```text
Uses directory/file enumeration mode

Usage:
  gobuster dir [flags]

Flags:
  -f, --add-slash                         Append / to each request
      --client-cert-p12 string            a p12 file to use for options TLS client certificates
      --client-cert-p12-password string   the password to the p12 file
      --client-cert-pem string            public key in PEM format for optional TLS client certificates
      --client-cert-pem-key string        private key in PEM format for optional TLS client certificates (this key needs to have no password)
  -c, --cookies string                    Cookies to use for the requests
  -d, --discover-backup                   Also search for backup files by appending multiple backup extensions
      --exclude-length string             exclude the following content lengths (completely ignores the status). You can separate multiple lengths by comma and it also supports ranges like 203-206
  -e, --expanded                          Expanded mode, print full URLs
  -x, --extensions string                 File extension(s) to search for
  -X, --extensions-file string            Read file extension(s) to search from the file
  -r, --follow-redirect                   Follow redirects
  -H, --headers stringArray               Specify HTTP headers, -H 'Header1: val1' -H 'Header2: val2'
  -h, --help                              help for dir
      --hide-length                       Hide the length of the body in the output
  -m, --method string                     Use the following HTTP method (default "GET")
      --no-canonicalize-headers           Do not canonicalize HTTP header names. If set header names are sent as is.
  -n, --no-status                         Don't print status codes
  -k, --no-tls-validation                 Skip TLS certificate verification
  -P, --password string                   Password for Basic Auth
      --proxy string                      Proxy to use for requests [http(s)://host:port] or [socks5://host:port]
      --random-agent                      Use a random User-Agent string
      --retry                             Should retry on request timeout
      --retry-attempts int                Times to retry on request timeout (default 3)
  -s, --status-codes string               Positive status codes (will be overwritten with status-codes-blacklist if set). Can also handle ranges like 200,300-400,404.
  -b, --status-codes-blacklist string     Negative status codes (will override status-codes if set). Can also handle ranges like 200,300-400,404. (default "404")
      --timeout duration                  HTTP Timeout (default 10s)
  -u, --url string                        The target URL
  -a, --useragent string                  Set the User-Agent string (default "gobuster/3.6")
  -U, --username string                   Username for Basic Auth

Global Flags:
      --debug                 Enable debug output
      --delay duration        Time each thread waits between requests (e.g. 1500ms)
      --no-color              Disable color output
      --no-error              Don't display errors
  -z, --no-progress           Don't display progress
  -o, --output string         Output file to write results to (defaults to stdout)
  -p, --pattern string        File containing replacement patterns
  -q, --quiet                 Don't print the banner and other noise
  -t, --threads int           Number of concurrent threads (default 10)
  -v, --verbose               Verbose output (errors)
  -w, --wordlist string       Path to the wordlist. Set to - to use STDIN.
      --wordlist-offset int   Resume from a given position in the wordlist (defaults to 0)
```

Yardım menüsünde de görüldüğü üzere gobuster özelleştirme konusunda çok fazla esneklik sunar.

```bash
gobuster dir -u http://example.com -w /path/to/wordlist.txt
```

### Sık kullanılan parametreler

| Parametre | Ne yapar |
|---|---|
| `-u` | Hedef URL |
| `-w` | Wordlist yolu |
| `-x` / `--extensions` | Aranacak dosya uzantıları (örn. `php`) |
| `-v` | Bulunamayan her denemeyi de `Missed` satırı olarak yazar |
| `-t` | Eşzamanlı thread sayısı (varsayılan 10) |
| `-o` | Sonucu dosyaya yazar |
| `-s` / `-b` | Gösterilecek / gizlenecek status kodları (varsayılan negatif: `404`) |
| `-c` | Çerez gönderir |
| `-H` | Özel HTTP header ekler |
| `-r` | Yönlendirmeleri takip eder |
| `-k` | TLS sertifika doğrulamasını atlar |
| `-d` | Backup dosyaları için çoklu uzantı dener |

---

## Dizin Tarama

Hedef sistemde dizin taraması yapmak için `-w` ile wordlist, `-u` ile hedef belirtilir. Bu taramada wordlist olarak `common.txt` kullanıldı.

```bash
gobuster dir -u http://172.20.8.56 -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt
```

**Sonuç:**

```text
root@workstation:~# gobuster dir -u http://172.20.8.56 -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt
===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://172.20.8.56
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.6
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
/.hta                 (Status: 403) [Size: 276]
/.htaccess            (Status: 403) [Size: 276]
/.htpasswd            (Status: 403) [Size: 276]
/filemanager          (Status: 301) [Size: 316] [--> http://172.20.8.56/filemanager/]
/index.html           (Status: 200) [Size: 10701]
/server-status        (Status: 403) [Size: 276]
===============================================================
Finished
===============================================================
```

### Çıktıyı okuma

| Bulgu | Status | Anlamı |
|---|---|---|
| `/.hta`, `/.htaccess`, `/.htpasswd`, `/server-status` | 403 | Var ama erişim yasak |
| `/filemanager` | 301 | Yönlendirme, `/filemanager/` dizinine gider |
| `/index.html` | 200 | Erişilebilir sayfa |

> [!TIP]
> `/filemanager` gibi bulgular daha ayrıntılı incelenmeye değer. Aynı sunucuda manuel bakmayı da unutma: [Manuel Keşif](02_Manuel_Kesif.md)

---

## Dosya/Sayfa Tarama

Dosya/sayfa taramasında `-w` ile wordlist, `-u` ile hedef, `--extensions` ile uzantı belirtilir.

> [!NOTE]
> **`-v` hakkında**
> `-v` parametresi bulunamayan her denemeyi de `Missed` satırı olarak yazar; bu yüzden çıktıda önce bulunamayanlar görünür. **Yalnız bulunanları görmek için** komutu `-v` olmadan çalıştırmak daha kolaydır.

`.php` uzantılı dosyaları tespit etmek için:

```bash
gobuster dir -u http://172.20.8.56 -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt --extensions php -v
```

Yalnız bulunanları görmek için `-v` olmadan:

```bash
gobuster dir -u http://172.20.8.56 -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt --extensions php
```

---
> ◀ [Manuel Keşif](02_Manuel_Kesif.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Feroxbuster](04_Feroxbuster.md) ▶
