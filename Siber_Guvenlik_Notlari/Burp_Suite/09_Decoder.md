---
title: "Bölüm 9 - Decoder"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Decoder
  - Decoder
  - Smart Decode
tags:
  - siber-guvenlik
  - web
  - burp-suite
  - encoding
---

# Bölüm 9 - Decoder

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Decoder Nedir?
**Decoder**, Burp Suite'in **kodlanmış** veya **karmaşıklaştırılmış** verileri çözümlemek ve dönüştürmek için kullanılan aracıdır. Güvenlik testlerinde karşılaşılan verilerin analizini kolaylaştırır. Çözmenin yanında veriyi **kodlama** ve **hash'leme** yeteneklerine de sahiptir.

> [!IMPORTANT]
> **Kodlama ≠ şifreleme ≠ hash.** Decoder'ın yaptığı **kodlama (encoding)** ve **hash'leme**dir, **şifreleme (encryption) değildir**:
> - **Kodlama** (Base64, URL, Hex...): Anahtar gerektirmez, herkes geri çözebilir. Amacı gizlemek değil, veriyi taşınabilir hale getirmektir.
> - **Şifreleme** (AES, RSA...): Anahtar olmadan çözülemez. Decoder bunu yapmaz.
> - **Hash** (MD5, SHA-256...): **Tek yönlüdür**, geri çözülemez. Decoder hash **üretir** ama bir hash'i "çözemez"; hash'ten asıl veriyi bulmak kırma (cracking) işidir.
>
> Ayrıntı: [Kriptoloji - Hash Fonksiyonları](../Kriptoloji/05_Hash_Fonksiyonlar_ve_Algoritmalar%C4%B1.md)

## 2. Veri Girme
Decoder'a veri iki yolla girilir:

| Yöntem | Açıklama |
|---|---|
| **Manuel giriş** | Decoder sekmesindeki metin kutusuna veri doğrudan yazılır veya yapıştırılır |
| **Diğer araçlardan gönderme** | Proxy, Repeater gibi araçlarda yakalanan veri seçilip sağ tık → **Send to Decoder** ile aktarılır |

## 3. Veri Çözümleme
Decoder arayüzünde, sağdaki **Decode as...** / **Encode as...** / **Hash...** menülerinden istenen format seçilir.

| Özellik | Açıklama |
|---|---|
| **Smart decode** | Verinin kodlama türünü **otomatik algılayıp** çözer; iç içe kodlamaları da sırayla açmaya çalışır |
| **Unicode kodlama/çözme** | Metni Unicode kodlarına dönüştürür veya bu kodlardan metne çevirir |

> [!TIP]
> Her işlem sonucu **yeni bir panelde** alt alta açılır. Böylece **katmanlı kodlama** adım adım çözülebilir: Örneğin önce URL-decode, çıkan sonucu Base64-decode, sonra Hex-decode.

### 3.1 Desteklenen Kodlama Yöntemlerinden Bazıları

| Kodlama | Örnek (kodlanmış → çözülmüş) | Nerede görülür? |
|---|---|---|
| **URL** | `%27%20OR%201%3D1` → `' OR 1=1` | URL parametreleri, form verileri |
| **HTML** | `&lt;script&gt;` → `<script>` | Sayfa içeriği, XSS testleri |
| **Base64** | `YWRtaW46cGFzc3dvcmQ=` → `admin:password` | `Authorization: Basic` başlığı, çerezler, JWT parçaları |
| **ASCII Hex** | `61646d696e` → `admin` | Token'lar, ikili veriler |
| **Hex** | Bayt düzeyinde onaltılık gösterim | Ham veri incelemesi |
| **Octal** | `141 144` → `a d` | Nadiren; filtre atlatma denemeleri |
| **Binary** | `01100001` → `a` | Nadiren; CTF soruları |
| **GZIP** | Sıkıştırılmış veri → açık metin | `Content-Encoding: gzip` yanıtlar |

> [!TIP]
> Base64 değerleri genelde `=` veya `==` ile biter ve yalnızca `A-Z a-z 0-9 + /` karakterlerinden oluşur; bir çerez ya da parametre böyle görünüyorsa Base64 olma ihtimali yüksektir. Çözünce `{"user":"ali","role":"user"}` gibi bir yapı çıkarsa, değeri değiştirip tekrar kodlayarak Repeater'da denemek ilk akla gelecek testtir ([Bölüm 7 - Repeater](07_Repeater.md)).

### 3.2 Desteklenen Hash Yöntemlerinden Bazıları

| Hash | Çıktı uzunluğu | Durumu |
|---|---|---|
| **MD2** | 128 bit (32 hex) | Kırık, kullanılmamalı |
| **MD4** | 128 bit (32 hex) | Kırık (Windows NTLM hash'inin temeli) |
| **MD5** | 128 bit (32 hex) | Kırık, çakışma üretilebilir |
| **SHA-1** | 160 bit (40 hex) | Kırık, çakışma üretilebilir |
| **SHA-256** | 256 bit (64 hex) | Güvenli kabul edilir |
| **SHA-512** | 512 bit (128 hex) | Güvenli kabul edilir |

> [!TIP]
> Bir hash'in türü çoğu zaman **uzunluğundan** tahmin edilir: 32 hex karakter → MD5 (veya MD4/NTLM), 40 → SHA-1, 64 → SHA-256. Decoder'da bilinen bir değerin (ör. `admin`) hash'ini üretip uygulamadaki hash'le karşılaştırarak algoritma doğrulanabilir.

> [!NOTE]
> Yeni Burp sürümlerinde Proxy ve Repeater'da sağdaki **Inspector** paneli, seçilen metni Decoder'a göndermeye gerek kalmadan otomatik çözerek gösterir. Hızlı bakışlar için Inspector, çok katmanlı işler için Decoder kullanılır. Payload'ları Intruder içinde otomatik kodlama/hash'leme için: [Bölüm 6 - Payload Processing](06_Intruder.md)

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 8](08_Sequencer.md) · ➡️ [Bölüm 10](10_Comparer.md)
