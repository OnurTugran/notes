---
title: "Bölüm 10 - Dosya ve Dizin Tarama"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-12
aliases:
  - Dosya ve Dizin Tarama
  - Gobuster dir
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - gobuster
  - dizin-tarama
---

# Bölüm 10 - Dosya ve Dizin Tarama

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Giriş
Web uygulamalarında **dosya ve dizin tarama**, güvenlik uzmanlarının sıkça başvurduğu bir yöntemdir. Bu süreç, web uygulamasının altında yatan **dosya ve dizin yapısını** keşfetmek için yapılan sorgulamalardır. Amaç; **gizli dosyaları**, **yönetim panellerini**, **yedek dosyaları** ve potansiyel olarak hassas bilgiler içeren dizinleri ortaya çıkarmaktır.

Dosya ve dizin taraması için **gobuster**, **ffuf** gibi birçok araç vardır. Bu bölümde **Gobuster** ile dosya ve dizin taramayı inceleyeceğiz.

> [!NOTE]
> Bu konunun ayrıntılı hali kasada ayrı bir klasörde var: Gobuster'ın tüm `dir` parametreleri (`--help` çıktısı) için [Dizin Tarama - Gobuster](../Dizin_Tarama/03_Gobuster.md); Feroxbuster, Dirb ve Ffuf ile karşılaştırma için [Dizin Tarama](../Dizin_Tarama/00_Dizin_Tarama_Indeks.md).

## 2. Gobuster dir Modu
Gobuster'ın dizin taraması için kullanılan moduna `dir` modu denir. Alt alan adı için kullanılan `dns` ve `vhost` modlarından farkı, kelimeleri **URL yoluna** eklemesidir (`http://hedef/<kelime>`): [Bölüm 9 - Subdomain Enumeration](09_Subdomain_Enumeration.md)

### 2.1 Temel Kullanım

```text
gobuster dir -u http://example.com -w /path/to/wordlist.txt
```

| Parametre | Açıklama |
|---|---|
| `-u` | Hedef URL |
| `-w` | Kelime listesi |
| `-x` / `--extensions` | Aranacak dosya uzantıları (ör. `php`) |
| `-v` | Bulunamayan her denemeyi de `Missed` satırı olarak yazar |

## 3. Dizin Tarama
Dizin taramasında `-w` parametresiyle wordlist, `-u` parametresiyle hedef belirtilir. Bu taramada wordlist olarak `common.txt` listesi kullanıldı.

```text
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

### 3.1 Çıktıyı Okuma

| Bulgu | Status | Anlamı |
|---|---|---|
| `/.hta`, `/.htaccess`, `/.htpasswd`, `/server-status` | 403 | Var ama erişim yasak. Bu dosyalar sunucunun **Apache** olduğunu da ele verir |
| `/filemanager` | 301 | Yönlendirme; `/filemanager/` dizinine gider. İncelenmeye değer bir bulgu |
| `/index.html` | 200 | Erişilebilir sayfa |

> [!TIP]
> `[Negative Status codes: 404]` satırı, 404 dönen denemelerin gizlendiğini gösterir. Var olmayan sayfalar için 404 yerine 200 döndüren sitelerde sonuçlar boyuta göre elenir (`--exclude-length`), tıpkı [vhost taramasında](09_Subdomain_Enumeration.md) olduğu gibi.

## 4. Dosya / Sayfa Tarama
Dosya/sayfa taramasında `-w` ile wordlist, `-u` ile hedef, `--extensions` ile **uzantı** belirtilir. `.php` uzantılı dosyaları tespit etmek için:

```text
gobuster dir -u http://172.20.8.56 -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt --extensions php -v
```

> [!NOTE]
> `-v` parametresi bulunamayan her denemeyi de `Missed` satırı olarak yazar; bu yüzden çıktıda önce bulunamayanlar görünür. Yalnız bulunanları görmek için komutu `-v` olmadan çalıştırmak daha kolaydır:
> ```text
> gobuster dir -u http://172.20.8.56 -w /root/Desktop/misc/SecLists/Discovery/Web-Content/common.txt --extensions php
> ```

> [!TIP]
> Birden fazla uzantı virgülle verilir: `-x php,txt,bak,zip`. `bak`, `old`, `zip` gibi uzantılar **yedek dosyaları** bulmak için kullanılır; `-d` (`--discover-backup`) parametresi bulunan her dosya için yedek uzantılarını kendisi dener.

> [!WARNING]
> Dizin taraması hedefe binlerce HTTP isteği gönderir; bu **aktif** bir taramadır ve hedefin loglarında açıkça görünür. Yalnızca izinli hedeflerde kullan.

> [!NOTE]
> Taramaya başlamadan önce robots.txt, site haritası, arşiv ve JS dosyalarından çıkan yollar ([Bölüm 3](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md), [Bölüm 4](04_%C4%B0nternet_Ar%C5%9Fivi_Wayback_Machine.md), [Bölüm 6](06_Meta_Dosyalar.md)) kelime listesine eklenebilir.

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ⬅️ [Bölüm 9](09_Subdomain_Enumeration.md)
