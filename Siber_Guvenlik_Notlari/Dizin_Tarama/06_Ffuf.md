---
title: "Ffuf"
ana-not: "[[00_Dizin_Tarama_Indeks]]"
tarih: 2026-12-10
aliases:
  - Ffuf
  - ffuf
  - FFUF
  - Fuzz Faster U Fool
tags:
  - siber-guvenlik
  - dizin-tarama
  - web-hacking
  - ffuf
  - fuzzing
  - arac
---

# Ffuf

> ◀ [Dirb](05_Dirb.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md)

**FFUF (Fuzz Faster U Fool)**, web uygulamalarında sızma testi yaparken kullanılan güçlü ve hızlı bir **fuzzing** aracıdır. **Go** ile geliştirilmiştir. Web dizinlerini, dosyalarını ve farklı sızma testi türleri için parametre değerlerini hızla deneyerek potansiyel zafiyetleri ortaya çıkarmaya yarar.

## Özellikler

- **Hız:** Go'nun avantajları sayesinde benzer araçlara kıyasla çok hızlıdır.
- **Esneklik:** Çeşitli HTTP metodları (GET, POST vb.) üzerinde çalışır; user-agent, çerez ve HTTP header'ları özelleştirilebilir.
- **Çok amaçlı kullanım:** Dizin ve dosya fuzzing'inin yanı sıra web uygulamalarındaki **form veri girişlerini** fuzzing yapmak için de kullanılabilir.

> Fuzzing kavramı ve diğer araçlarla karşılaştırma için: [Giriş](01_Giris_Dizin_Tarama.md)

---

## Yardım Menüsü

```bash
ffuf -h
```

```text
Fuzz Faster U Fool - v1.1.0

HTTP OPTIONS:
  -H               Header `"Name: Value"`, separated by colon. Multiple -H flags are accepted.
  -X               HTTP method to use (default: GET)
  -b               Cookie data `"NAME1=VALUE1; NAME2=VALUE2"` for copy as curl functionality.
  -d               POST data
  -ignore-body     Do not fetch the response content. (default: false)
  -r               Follow redirects (default: false)
  -recursion       Scan recursively. Only FUZZ keyword is supported, and URL (-u) has to end in it. (default: false)
  -recursion-depth Maximum recursion depth. (default: 0)
  -replay-proxy    Replay matched requests using this proxy.
  -timeout         HTTP request timeout in seconds. (default: 10)
  -u               Target URL
  -x               HTTP Proxy URL

GENERAL OPTIONS:
  -V               Show version information. (default: false)
  -ac              Automatically calibrate filtering options (default: false)
  -acc             Custom auto-calibration string. Can be used multiple times. Implies -ac
  -c               Colorize output. (default: false)
  -maxtime         Maximum running time in seconds for entire process. (default: 0)
  -maxtime-job     Maximum running time in seconds per job. (default: 0)
  -p               Seconds of `delay` between requests, or a range of random delay. For example "0.1" or "0.1-2.0"
  -s               Do not print additional information (silent mode) (default: false)
  -sa              Stop on all error cases. Implies -sf and -se. (default: false)
  -se              Stop on spurious errors (default: false)
  -sf              Stop when > 95% of responses return 403 Forbidden (default: false)
  -t               Number of concurrent threads. (default: 40)
  -v               Verbose output, printing full URL and redirect location (if any) with the results. (default: false)

MATCHER OPTIONS:
  -mc              Match HTTP status codes, or "all" for everything. (default: 200,204,301,302,307,401,403)
  -ml              Match amount of lines in response
  -mr              Match regexp
  -ms              Match HTTP response size
  -mw              Match amount of words in response

FILTER OPTIONS:
  -fc              Filter HTTP status codes from response. Comma separated list of codes and ranges
  -fl              Filter by amount of lines in response. Comma separated list of line counts and ranges
  -fr              Filter regexp
  -fs              Filter HTTP response size. Comma separated list of sizes and ranges
  -fw              Filter by amount of words in response. Comma separated list of word counts and ranges

INPUT OPTIONS:
  -D               DirSearch wordlist compatibility mode. Used in conjunction with -e flag. (default: false)
  -e               Comma separated list of extensions. Extends FUZZ keyword.
  -ic              Ignore wordlist comments (default: false)
  -input-cmd       Command producing the input. --input-num is required when using this input method. Overrides -w.
  -input-num       Number of inputs to test. Used in conjunction with --input-cmd. (default: 100)
  -mode            Multi-wordlist operation mode. Available modes: clusterbomb, pitchfork (default: clusterbomb)
  -request         File containing the raw http request
  -request-proto   Protocol to use along with raw request (default: https)
  -w               Wordlist file path and (optional) keyword separated by colon. eg. '/path/to/wordlist:KEYWORD'

OUTPUT OPTIONS:
  -debug-log       Write all of the internal logging to the specified file.
  -o               Write output to file
  -od              Directory path to store matched results to.
  -of              Output file format. Available formats: json, ejson, html, md, csv, ecsv (or, 'all' for all formats) (default: json)

EXAMPLE USAGE:
  Fuzz file paths from wordlist.txt, match all responses but filter out those with content-size 42.
  Colored, verbose output.
    ffuf -w wordlist.txt -u https://example.org/FUZZ -mc all -fs 42 -c -v

  Fuzz Host-header, match HTTP 200 responses.
    ffuf -w hosts.txt -u https://example.org/ -H "Host: FUZZ" -mc 200

  Fuzz POST JSON data. Match all responses not containing text "error".
    ffuf -w entries.txt -u https://example.org/ -X POST -H "Content-Type: application/json" \
      -d '{"name": "FUZZ", "anotherkey": "anothervalue"}' -fr "error"

  Fuzz multiple locations. Match only responses reflecting the value of "VAL" keyword. Colored.
    ffuf -w params.txt:PARAM -w values.txt:VAL -u https://example.org/?PARAM=VAL -mr "VAL" -c

  More information and examples: https://github.com/ffuf/ffuf
```

**Temel kullanım:**

```bash
ffuf -u http://example.com/FUZZ -w /path/to/wordlist.txt
```

> [!WARNING]
> **`FUZZ` anahtar kelimesi**
> ffuf aracını kullanırken fuzzing edilecek alana **`FUZZ` anahtar kelimesinin eklenmesi gerekir.**

### Sık kullanılan parametreler

| Parametre | Ne yapar |
|---|---|
| `-u` | Hedef URL (`FUZZ` içerir) |
| `-w` | Wordlist (isteğe bağlı `:KEYWORD` ile) |
| `-X` / `-d` / `-H` / `-b` | HTTP metodu / POST verisi / header / çerez |
| `-mc` | Eşleşecek status kodları (varsayılan: `200,204,301,302,307,401,403`) |
| `-fc` / `-fs` / `-fw` / `-fl` / `-fr` | Status kodu / boyut / kelime / satır / regex ile **filtrele** |
| `-ac` | Filtreleri otomatik kalibre eder |
| `-t` | Thread sayısı (varsayılan 40) |
| `-e` | FUZZ'ı uzantılarla genişletir (virgülle ayrılmış) |
| `-o` / `-of` | Çıktıyı dosyaya yaz / biçimi (json, html, md, csv...) |
| `-recursion` | Rekürsif tarama (URL `FUZZ` ile bitmeli) |

---

## Dizin Tarama

Dizin taramasında `-w` ile wordlist, `-u` ile hedef belirtilir. Wordlist olarak `common.txt` kullanıldı. **`FUZZ`** anahtar kelimesiyle fuzzing edilecek alan belirtildi.

```bash
ffuf -u http://172.20.3.144/FUZZ -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt
```

**Sonuç:**

```text
root@workstation:~# ffuf -u http://172.20.3.144/FUZZ -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt

        /'___\  /'___\           /'___\
       /\ \__/ /\ \__/  __  __  /\ \__/
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/
         \ \_\   \ \_\  \ \____/  \ \_\
          \/_/    \/_/   \/___/    \/_/

       v1.1.0
________________________________________________

 :: Method           : GET
 :: URL              : http://172.20.3.144/FUZZ
 :: Wordlist         : FUZZ: /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200,204,301,302,307,401,403
________________________________________________

.hta                    [Status: 403, Size: 277, Words: 20, Lines: 10]
.htaccess               [Status: 403, Size: 277, Words: 20, Lines: 10]
.htpasswd               [Status: 403, Size: 277, Words: 20, Lines: 10]
filemanager             [Status: 301, Size: 318, Words: 20, Lines: 10]
index.html              [Status: 200, Size: 10701, Words: 3427, Lines: 369]
server-status           [Status: 403, Size: 277, Words: 20, Lines: 10]
:: Progress: [4713/4713] :: Job [1/1] :: Errors: 0 ::
```

> [!NOTE]
> Ffuf çıktısı status kodunun yanında **Size, Words ve Lines** değerlerini de verir. Bu değerler filtrelemede (`-fs`, `-fw`, `-fl`) kullanılır. Aynı bulgular [Gobuster](03_Gobuster.md) ve [Feroxbuster](04_Feroxbuster.md) taramalarında da çıkmıştı.

---

## Dosya Uzantısı Tarama

Ffuf ile bir web sitesindeki `.php`, `.html`, `.aspx` gibi çeşitli dosya uzantıları taranabilir. Önce sitenin kullandığı uzantıları belirlemek gerekir.

Uzantıları belirlemenin birkaç yolu vardır:
- **Sunucu tipini HTTP yanıtlarından** öğrenip uzantıyı tahmin etmek yaygındır. Örn. sunucu Apache ise `.php`, IIS ise `.asp` veya `.aspx` olabilir. Bu yöntem her zaman pratik olmayabilir.
- **Ffuf ile uzantı taraması:** Wordlist'teki her uzantıyı sistematik olarak deneyerek sitenin hangi uzantıları desteklediği belirlenir.

Bu taramada wordlist olarak `web-extensions.txt` kullanıldı. Anahtar kelimeyi **`indexFUZZ`** şeklinde yazarak `index.html`, `index.php` gibi uzantılar tek tek denenir.

```bash
cat /root/Desktop/misc/SecLists/Discovery/Web-Content/web-extensions.txt
```

```text
.asp
.aspx
.bat
.c
.cfm
.cgi
.css
.com
.dll
.exe
.htm
.html
.inc
.jhtml
.js
.jsa
.jsp
.log
.mdb
.nsf
.pcap
.php
.php2
.php3
.php4
.php5
.php6
.php7
.phps
.pht
.phtml
.pl
.reg
.sh
.shtml
.sql
.swf
.txt
.xml
```

```bash
ffuf -u http://172.20.3.144/indexFUZZ -w /root/Desktop/misc/SecLists/Discovery/Web-Content/web-extensions.txt
```

---

## Dosya/Sayfa Tarama

Uzantı taraması sonucunda sitedeki sayfaların `.html` uzantılı olduğunu varsayalım. Bu bilgiden yola çıkarak `.html` uzantılı dosyaları tespit edelim:

```bash
ffuf -u http://172.20.3.144/FUZZ.html -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt -v
```

---

## Parametre Değeri Tarama

Ffuf ile yalnızca dizin ve dosya adları değil, **bir parametrenin değeri** de denenebilir. Örneğin `key` parametresine 1'den 10000'e kadar bütün sayıları denemek için:

1. `seq` ile bir sayı listesi oluştur.
2. `FUZZ` anahtar kelimesini parametrenin değerine yaz.
3. **Yanlış değerler genellikle hep aynı boyutta yanıt döndürür.** İlk denemede bu boyutu görüp `-fs` ile ele, geriye doğru değer kalır.

```bash
seq 1 10000 > keys.txt
ffuf -u "http://172.20.3.144/index.php?key=FUZZ" -w keys.txt -fs <boyut>
```

> [!TIP]
> **Mantık**
> İlk çalıştırmada her satır aynı `Size` ile geliyorsa o boyut yanlış cevaptır. Onu `-fs` ile filtrelediğinde ekranda yalnızca farklı boyutlu, yani doğru olan değer kalır.

---
> ◀ [Dirb](05_Dirb.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md)
