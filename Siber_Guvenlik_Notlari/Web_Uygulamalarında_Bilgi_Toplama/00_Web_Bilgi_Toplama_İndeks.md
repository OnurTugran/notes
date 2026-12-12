---
title: "Web Uygulamalarında Bilgi Toplama (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-11
aliases:
  - Web Uygulamalarında Bilgi Toplama
  - Web Bilgi Toplama
  - Web Recon
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
  - moc
---

# Web Uygulamalarında Bilgi Toplama

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> Web uygulamalarına yönelik bilgi toplama (keşif) notları. Bölümler geldikçe eklenir.

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında uygula.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_Web_Bilgi_Toplama_Giri%C5%9F.md) | Bilgi toplamanın amacı, aktif ve pasif bilgi toplama, karşılaştırma, eğitimin kapsamı |
| 2 | [Whois](02_Whois.md) | Whois protokolü, web tabanlı araçlar (ICANN, whois.com, DomainTools), `whois` komutu, IANA → registry → registrar zinciri, bilgilerin yorumlanması, GDPR ve RDAP |
| 3 | [Websitesinde Kullanılan Teknolojiler](03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md) | BuiltWith, Wappalyzer, WhatRuns, `curl -I` ile HTTP başlıkları, çerez ve HTML tanımlayıcıları, hata/varsayılan sayfalar, WhatWeb, sayfa kaynağı ve JS dosyalarını inceleme |
| 4 | [İnternet Arşivi - Wayback Machine](04_%C4%B0nternet_Ar%C5%9Fivi_Wayback_Machine.md) | Wayback Machine nedir, kullanım alanları, arşivde gezinme, CDX arayüzü ile eski adresleri toplama |
| 5 | [Google Dorks](05_Google_Dorks.md) | Dork nedir, temel operatörler (site, filetype, inurl, intext, intitle), sorgu kombinasyonları, Google Hacking Database (GHDB) |
| 6 | [Meta Dosyalar](06_Meta_Dosyalar.md) | robots.txt (User-agent, Disallow, Allow), robots meta etiketi ve diğer meta etiketler, sitemap.xml, security.txt (RFC 9116), humans.txt |
| 7 | [DNS Enumeration](07_DNS_Enumeration.md) | DNS ve kayıt türleri (A, AAAA, CNAME, MX, NS, PTR, SOA, SRV, TXT), DNSdumpster, `host`, `dig` ile kayıt sorguları ve çıktı yorumlama, `nslookup` |
| 8 | [Diğer Keşif Araçları](08_Di%C4%9Fer_Ke%C5%9Fif_Ara%C3%A7lar%C4%B1.md) | theHarvester, Netcraft Site Report, viewdns.info, mxtoolbox.com |
| 9 | [Subdomain Enumeration](09_Subdomain_Enumeration.md) | Gobuster `dns` modu ile alt alan adı brute force, `vhost` modu ile Host başlığı fuzzing, `--append-domain`, `--exclude-length`, sonuç doğrulama |
| 10 | [Dosya ve Dizin Tarama](10_Dosya_ve_Dizin_Tarama.md) | Gobuster `dir` modu, `common.txt` ile dizin tarama, çıktıyı okuma, `--extensions` ile dosya/sayfa tarama |

## İlgili Notlar
- Web'in temel yapı taşları (DNS, HTTP, sunucular): [Modern Web Nasıl Çalışır?](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/00_Modern_Web_%C4%B0ndeks.md)
- Pasif bilgi toplama: [OSINT: Web Uygulamaları ve DNS ile Bilgi Toplama](../OSINT/06_Web_Uygulamalar%C4%B1_ve_DNS_ile_Bilgi_Toplama.md)
- Gizli dizin ve dosya keşfi: [Dizin Tarama](../Dizin_Tarama/00_Dizin_Tarama_Indeks.md)
