---
title: "Dirb"
ana-not: "[[00_Dizin_Tarama_Indeks]]"
tarih: 2026-12-10
aliases:
  - Dirb
  - dirb
tags:
  - siber-guvenlik
  - dizin-tarama
  - web-hacking
  - dirb
  - arac
---

# Dirb

> ◀ [Feroxbuster](04_Feroxbuster.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Ffuf](06_Ffuf.md) ▶

Web sunucularında gizli ya da unutulmuş **dosya ve dizinleri** keşfetmek için tasarlanmış popüler bir güvenlik aracıdır. Komut satırı tabanlıdır; **brute-force** ve **kelime listesi (wordlist)** yöntemlerini kullanır. **C** diliyle yazılmıştır ve çalışma makinesinde **önyüklü** gelir.

## Özellikler

- **Brute-force ve wordlist:** Önceden tanımlı kelime listeleriyle hedef sitede var olabilecek dizin ve dosyaları bulmak için **HTTP GET** istekleri gönderir.
- **Esneklik:** Farklı wordlist'ler kullanılabilir; kullanıcı kendi listesini oluşturabilir veya mevcut listeleri kullanabilir.
- **Çok amaçlı kullanım:** Hem statik dosya ve dizin keşfi yapar hem de **CGI scriptleri** gibi dinamik içerikleri tespit edebilir.

> Dirb'in diğer araçlarla karşılaştırması için: [Giriş](01_Giris_Dizin_Tarama.md)

---

## Yardım Menüsü

```bash
dirb
```

```text
-----------------
DIRB v2.22
By The Dark Raver
-----------------

dirb <url_base> [<wordlist_file(s)>] [options]

========================= NOTES =========================
 <url_base> : Base URL to scan. (Use -resume for session resuming)
 <wordlist_file(s)> : List of wordfiles. (wordfile1,wordfile2,wordfile3...)

======================== HOTKEYS ========================
 'n' -> Go to next directory.
 'q' -> Stop scan. (Saving state for resume)
 'r' -> Remaining scan stats.

======================== OPTIONS ========================
 -a <agent_string> : Specify your custom USER_AGENT.
 -b : Use path as is.
 -c <cookie_string> : Set a cookie for the HTTP request.
 -E <certificate> : path to the client certificate.
 -f : Fine tunning of NOT_FOUND (404) detection.
 -H <header_string> : Add a custom header to the HTTP request.
 -i : Use case-insensitive search.
 -l : Print "Location" header when found.
 -N <nf_code>: Ignore responses with this HTTP code.
 -o <output_file> : Save output to disk.
 -p <proxy[:port]> : Use this proxy. (Default port is 1080)
 -P <proxy_username:proxy_password> : Proxy Authentication.
 -r : Don't search recursively.
 -R : Interactive recursion. (Asks for each directory)
 -S : Silent Mode. Don't show tested words. (For dumb terminals)
 -t : Don't force an ending '/' on URLs.
 -u <username:password> : HTTP Authentication.
 -v : Show also NOT_FOUND pages.
 -w : Don't stop on WARNING messages.
 -X <extensions> / -x <exts_file> : Append each word with this extensions.
 -z <millisecs> : Add a milliseconds delay to not cause excessive Flood.

======================== EXAMPLES =======================
 dirb http://url/directory/ (Simple Test)
 dirb http://url/ -X .html (Test files with '.html' extension)
 dirb http://url/ /usr/share/dirb/wordlists/vulns/apache.txt (Test with apache.txt wordlist)
 dirb https://secure_url/ (Simple Test with SSL)
```

### Sık kullanılan parametreler

| Parametre | Ne yapar |
|---|---|
| `-X` / `-x` | Her kelimeye uzantı ekler (`-X .html`) |
| `-o` | Sonucu dosyaya yazar |
| `-r` | Rekürsif taramayı kapatır |
| `-R` | İnteraktif rekürsiyon (her dizin için sorar) |
| `-w` | WARNING mesajlarında durmaz (listelenebilir dizini de tarar) |
| `-c` / `-H` | Çerez / özel HTTP header |
| `-z` | Milisaniye gecikme ekler, hedefi boğmamak için |
| `-N` | Belirli HTTP koduna sahip yanıtları yok sayar |
| `-v` | NOT_FOUND sayfalarını da gösterir |

**Kısayol tuşları (tarama sırasında):** `n` sonraki dizine geç, `q` taramayı durdur (durumu kaydeder), `r` kalan tarama istatistikleri.

---

## Dizin Tarama

Wordlist belirtilmezse Dirb **varsayılan olarak kendi wordlist'ini** kullanır.

```bash
dirb http://172.20.8.56/
```

**Sonuç:**

```text
root@workstation:~# dirb http://172.20.8.56/

-----------------
DIRB v2.22
By The Dark Raver
-----------------

START_TIME: Fri Mar 22 14:54:08 2024
URL_BASE: http://172.20.8.56/
WORDLIST_FILES: /usr/share/dirb/wordlists/common.txt

-----------------

GENERATED WORDS: 4612

---- Scanning URL: http://172.20.8.56/ ----
==> DIRECTORY: http://172.20.8.56/filemanager/
+ http://172.20.8.56/index.html (CODE:200|SIZE:10701)
+ http://172.20.8.56/server-status (CODE:403|SIZE:276)

---- Entering directory: http://172.20.8.56/filemanager/ ----
==> DIRECTORY: http://172.20.8.56/filemanager/assets/
+ http://172.20.8.56/filemanager/index.php (CODE:200|SIZE:11558)

---- Entering directory: http://172.20.8.56/filemanager/assets/ ----
(!) WARNING: Directory IS LISTABLE. No need to scan it.
    (Use mode '-w' if you want to scan it anyway)

-----------------
END_TIME: Fri Mar 22 14:54:24 2024
DOWNLOADED: 9224 - FOUND: 3
```

### Çıktıyı okuma

| Satır | Anlamı |
|---|---|
| `==> DIRECTORY: .../filemanager/` | Dizin bulundu, Dirb **otomatik olarak içine girip tarar** (rekürsif) |
| `+ .../index.html (CODE:200\|SIZE:10701)` | Erişilebilir sayfa |
| `+ .../server-status (CODE:403\|SIZE:276)` | Var ama erişim yasak |
| `+ .../filemanager/index.php (CODE:200\|SIZE:11558)` | `filemanager` içinde bir PHP sayfası |
| `Directory IS LISTABLE` | `assets/` dizininin içeriği listelenebiliyor, tarama gerekmez |

> [!TIP]
> **Listelenebilir dizin**
> `assets/` için "Directory IS LISTABLE" uyarısı geldi. Bu, **directory listing** açık demektir ve kendi başına bir bulgu olabilir (bkz. [A02 Security Misconfiguration](../OWASP_Top_10/03_A02_Security_Misconfiguration.md)). Yine de taramak istersen `-w` kullan.

---

## Dosya/Sayfa Tarama

Wordlist belirtilmezse yine varsayılan wordlist kullanılır. `-X` parametresiyle `.html` uzantılı dosyalar aranır.

```bash
dirb http://172.20.8.56/ -X .html
```

**Sonuç:**

```text
root@workstation:~# dirb http://172.20.8.56/ -X .html

-----------------
DIRB v2.22
By The Dark Raver
-----------------

START_TIME: Fri Mar 22 14:58:28 2024
URL_BASE: http://172.20.8.56/
WORDLIST_FILES: /usr/share/dirb/wordlists/common.txt
EXTENSIONS_LIST: (.html) | (.html) [NUM = 1]

-----------------

GENERATED WORDS: 4612

---- Scanning URL: http://172.20.8.56/ ----
+ http://172.20.8.56/index.html (CODE:200|SIZE:10701)

-----------------
END_TIME: Fri Mar 22 14:58:36 2024
DOWNLOADED: 4612 - FOUND: 1
```

---
> ◀ [Feroxbuster](04_Feroxbuster.md) · 📚 [İndeks](00_Dizin_Tarama_Indeks.md) · [Ffuf](06_Ffuf.md) ▶
