---
title: "İstemci ve Sunucu Modeli"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - İstemci ve Sunucu Modeli
  - Client-Server Model
tags:
  - siber-guvenlik
  - web
  - istemci-sunucu
  - http
  - https
  - dinamik-icerik
---

# İstemci ve Sunucu Modeli

> ◀ [Giriş](01_Modern_Web_Giri%C5%9F.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Domain Name System (DNS)](03_Domain_Name_System_DNS.md) ▶

## 📌 Model Nedir?
Web'in temelini oluşturan **istemci (client) – sunucu (server)** modeli, internet üzerindeki bilgi alışverişinin nasıl gerçekleştiğini açıklar:

- Web sitelerinin nasıl çalıştığını,
- Verilerin nasıl işlendiğini,
- Kullanıcı isteklerine nasıl yanıt verildiğini.

**Temel işleyiş:** İstemci, sunucudan (web sitelerini barındıran bilgisayar) bilgi veya hizmet **talep eder** → Sunucu bu talebi **işler** ve gerekli **yanıtı geri gönderir**. Bu etkileşim web'in temelidir.

> [!TIP]
> **Avantaj**
> Tüm veriler merkezi bir sistemde tek bir yerde toplandığı için **maliyet** açısından büyük avantaj sağlar; kaynaklar yalnızca **gerektiğinde** kullanılır.

```mermaid
flowchart LR
    C["💻 İstemci<br/>(Tarayıcı)"] -- "İstek (HTTP/HTTPS)" --> S["🖥️ Sunucu<br/>(Web sunucusu)"]
    S -- "Yanıt (HTML, resim, video...)" --> C
```

---

## 💻 İstemci (Client)
Web sitelerini görüntüleyebilen ve sunucularla etkileşime girebilen cihazlardır.

- **Örnekler:** Kişisel bilgisayarlar, akıllı telefonlar, tabletler; kısacası internete bağlanabilen her cihaz.
- **Araç:** Web tarayıcıları (Google Chrome, Mozilla Firefox, Safari...) kullanıcının web sayfalarıyla etkileşime girmesini sağlar.
- **Talep:** Kullanıcı tarayıcıya bir **URL girer** veya bir **bağlantıya tıklar** → bu eylem sunucuya bir **HTTP/HTTPS isteği** olarak iletilir.

---

## 🖥️ Sunucu (Server)
İstemcilerden gelen istekleri **kabul eden, işleyen** ve gerekli yanıtları (ör. bir web sayfası) **geri gönderen** bilgisayar veya yazılım uygulamasıdır. Web siteleri internet üzerindeki sunucularda barındırılır.

- **Barındırdıkları:** Web sayfaları, resimler, videolar ve diğer içerikler.
- **Yaygın web sunucu yazılımları:**
  - **Apache**
  - **Nginx**
  - **Microsoft IIS**
- **Normal bilgisayardan farkı:** **7/24 çalışabilmek** için özel tasarlanmış olmaları.

> [!NOTE]
> İnternete bağlı **herhangi bir bilgisayar** ile de internet üzerinde web sayfası yayınlanabilir.

---

## 🔄 İstemci-Sunucu İletişimi
İletişim genellikle şu protokollerle gerçekleşir:

| Protokol | Açılım | Özellik |
|---|---|---|
| **HTTP** | Hypertext Transfer Protocol | Temel web iletişim protokolü |
| **HTTPS** | HTTP Secure | Şifreli, güvenli HTTP |

İstemci bir web sayfasına erişmek istediğinde URL'yi içeren bir **HTTP GET** isteği gönderir. Sunucu isteği alır, gerekli kaynağı bulur ve bir **HTTP yanıtı** ile istemciye gönderir.

### Örnek Akış: `www.example.com`
1. Kullanıcı tarayıcıda `www.example.com` adresini girer.
2. Tarayıcı (istemci), `www.example.com` adresine bir **HTTP GET** isteği gönderir.
3. `example.com` üzerinde çalışan web sunucusu isteği alır ve istenen **ana sayfayı bulur**.
4. Sunucu, ana sayfanın **HTML içeriğini** içeren bir HTTP yanıtı hazırlar ve istemciye gönderir.
5. Tarayıcı gelen HTML'i işler ve kullanıcıya **görsel bir web sayfası** olarak sunar.

```mermaid
sequenceDiagram
    actor K as Kullanıcı
    participant T as Tarayıcı (İstemci)
    participant S as Web Sunucusu (example.com)
    K->>T: www.example.com yazar
    T->>S: HTTP GET /
    S->>S: Ana sayfayı bulur
    S-->>T: HTTP yanıtı (HTML)
    T->>T: HTML'i işler (render)
    T-->>K: Görsel web sayfası
```

### 🔒 HTTPS ile Güvenli İletişim
- HTTPS iletişimi **şifreler**; üçüncü şahısların verileri **okumasını** veya **değiştirmesini** önler.
- Özellikle şu hassas verilerin aktarımında kritik önemdedir:
  - Kullanıcı adları
  - Şifreler
  - Ödeme bilgileri

> [!WARNING]
> **Güvenlik açısından**
> Düz HTTP üzerinden giden veriler ağdaki biri tarafından okunabilir (ör. Wireshark ile). Bkz. [[00_Ağ_Trafiği_Analizi_İndeks|Ağ Trafiği Analizi]].

---

## ⚙️ Dinamik İçerik Oluşturma
Modern web siteleri genellikle **dinamik içerik** barındırır: içerik, kullanıcının **eylemlerine** veya **veritabanındaki verilere** göre değişebilir.

- **Sunucu tarafı diller:** PHP, Python, Go, JavaScript (Node.js) vb.
- **İşleyiş:**
  1. Kullanıcı bir istek yapar.
  2. Sunucu tarafında **kod çalışır**.
  3. Gerekli veriler **veritabanından çekilir** veya işlenir.
  4. Sonuç olarak **dinamik bir web sayfası** üretilir ve istemciye gönderilir.

```mermaid
flowchart LR
    C["💻 İstemci"] -- "İstek" --> S["🖥️ Sunucu<br/>(PHP / Python / Go / Node.js)"]
    S -- "Sorgu" --> DB[("🗄️ Veritabanı")]
    DB -- "Veri" --> S
    S -- "Dinamik HTML" --> C
```

> [!TIP]
> **Bağlantı**
> Sunucu tarafında veritabanına giden bu sorgular, kullanıcı girdisiyle güvensiz şekilde birleştirilirse [[01_SQL_Injection_Temelleri|SQL Injection]] zafiyeti ortaya çıkar.
