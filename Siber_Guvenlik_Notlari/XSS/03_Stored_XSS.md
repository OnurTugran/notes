---
title: "Bölüm 3 - Stored XSS"
ana-not: "[[00_XSS_İndeks]]"
tarih: 2026-12-17
aliases:
  - Stored XSS
  - Depolanan XSS
  - Kalıcı XSS
  - Persistent XSS
tags:
  - siber-guvenlik
  - web
  - xss
---

# Bölüm 3 - Stored XSS

> 📚 [İndeks](00_XSS_%C4%B0ndeks.md)

## 1. Stored XSS Nedir?
**Stored XSS**, zararlı bir script'in web uygulamasının **veritabanında saklandığı** ve daha sonra sayfa görüntülendiğinde kullanıcıların tarayıcılarında çalıştırıldığı bir saldırı türüdür. Genellikle **mesajlaşma uygulamaları**, **forum gönderileri**, **yorumlar** veya **kullanıcı profilleri** gibi kullanıcının sağladığı verilerin saklandığı yerlerde görülür. Reflected XSS ile arasındaki fark, payload'ın **veritabanında depolanmasıdır**.

Bu zafiyette kurbanın XSS payload'ı içeren bir bağlantıya **tıklamasına gerek yoktur**. Payload sayfada **kalıcı** olarak bulunduğu için tetiklenmesi daha kolaydır ve etkisi daha geniştir. Bu yüzden Reflected XSS'e göre **daha kritik** kabul edilir: Binlerce kişiye link tıklatmak yerine, veritabanından gelen tek bir zararlı script **sayfayı ziyaret eden herkesin** tarayıcısında kod çalıştırabilir.

| | Reflected XSS ([Bölüm 2](02_Reflected_XSS.md)) | Stored XSS |
|---|---|---|
| **Payload nerede?** | İstekte (URL parametresi) | Veritabanında |
| **Kurban ne yapmalı?** | Zararlı linke tıklamalı | Sadece sayfayı açmalı |
| **Kaç kurban?** | Linke tıklayan her kişi için ayrı saldırı | Sayfayı açan herkes, tek saldırıyla |
| **Kritiklik** | Orta / yüksek | Yüksek / kritik |

```mermaid
sequenceDiagram
    participant S as Saldırgan
    participant W as Web uygulaması
    participant D as Veritabanı
    participant K as Kurbanlar
    S->>W: POST message=<script>...</script>
    W->>D: Mesajı kaydet (filtrelenmeden)
    K->>W: Sayfayı aç
    W->>D: Mesajları çek
    W->>K: Yanıt: mesajlar + <script>...</script>
    Note over K: Script her ziyaretçinin tarayıcısında çalışır
```

## 2. Stored XSS Saldırısı Örneği
Birden fazla kullanıcının kullandığı bir **mesajlaşma uygulamasında** Stored XSS bulunabilir. Mesajların diğer kullanıcılara gösterilmesi ve sayfa yenilendiğinde ya da sonradan ziyaret edildiğinde tekrar görüntülenebilmesi için gönderilen mesajlar sunucu tarafından işlenip **veritabanına kaydedilir**.

### 2.1 Uygulamanın İncelenmesi
Mesajlaşma uygulamasında kısa bir mesaj gönderilmiştir:

```http
POST /index.php HTTP/1.1
Host: example.com
Cookie: PHPSESSID=jl5kamgcplionfan0kkjhcujh3
Content-Length: 19
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.6367.60 Safari/537.36

message=Hello+World
```

HTTP isteği incelendiğinde **POST** metoduyla **`message`** isimli bir verinin gönderildiği görülmektedir.

### 2.2 Zafiyetin Tespit Edilmesi
Tespit edilen girdi alanına, **oturum ve çerez bilgilerini** uyarı kutusunda gösteren basit bir JavaScript kodu yazılmıştır:

```http
POST /index.php HTTP/1.1
Host: example.com
Cookie: PHPSESSID=jl5kamgcplionfan0kkjhcujh3
Content-Length: 19
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.6367.60 Safari/537.36

message=<script>alert(document.cookie)</script>
```

Sayfa ziyaret edildiğinde **`PHPSESSID`** isimli oturum değerinin uyarı kutusunda gösterildiği görülmüştür. Gönderilen mesaj **veritabanında saklandığı** ve ayrıca bir GET parametresinden alınan değere ihtiyaç duyulmadığı için buna **Stored XSS** denir.

> [!NOTE]
> - `alert(document.cookie)` ile oturum çerezinin görünmesi, `PHPSESSID` çerezinde **`HttpOnly` bayrağının olmadığını** da gösterir. Gerçek bir saldırıda bu değer saldırganın sunucusuna gönderilip kurbanın oturumu ele geçirilebilirdi ([Bölüm 1 - Etkiler](01_XSS_Giri%C5%9F.md)).
> - İsteklerdeki `Content-Length: 19`, ilk mesajın (`message=Hello+World`) uzunluğudur. Payload'lı istek daha uzundur; Burp Repeater gönderirken bu değeri kendisi düzeltir.

> [!TIP]
> Stored XSS'in en tehlikeli hali, payload'ın **yöneticinin** göreceği bir yere (destek talepleri, yorum moderasyon paneli, log ekranları) düşmesidir. Saldırgan sonucu kendi ekranında göremediği için buna **Blind XSS** denir; payload yönetici paneli açıldığında çalışır ve yöneticinin oturumu ele geçirilebilir.

## 3. Kaynak Kod Analizi

### 3.1 Zafiyetli Kod

```php
<?php
    $messages = $db->query("SELECT * FROM messages");
    if ($messages) {
        while ($row = $messages->fetch(PDO::FETCH_ASSOC)) {
            echo "<div>" . $row['message'] . "</div>";
        }
    }
?>
```

Bu kod veritabanından mesajları çekip **doğrudan** HTML içinde gösteriyor. Veritabanına kaydedilmiş bir `<script>` etiketi, sayfayı açan herkesin tarayıcısında çalışır.

### 3.2 Güvenli Kod

```php
<?php
    $messages = $db->query("SELECT * FROM messages");
    if ($messages) {
        while ($row = $messages->fetch(PDO::FETCH_ASSOC)) {
            echo "<div>" . htmlspecialchars($row['message']) . "</div>";
        }
    }
?>
```

`htmlspecialchars` ile mesajlar HTML özel karakterler içeriyorsa bu karakterler, tarayıcı tarafından yorumlanmadan önce **HTML varlıklarına** dönüştürülür ([Bölüm 2 - Güvenli Kod](02_Reflected_XSS.md)). Bu düzenlemeyle Stored XSS saldırıları büyük ölçüde önlenir.

> [!IMPORTANT]
> Kodlama, veri veritabanına **yazılırken değil**, sayfaya **basılırken** (output) yapılır. Çünkü aynı veri farklı yerlerde (HTML sayfası, JSON API, e-posta, PDF) farklı kodlama ister. Veritabanındaki her veri, nereden gelirse gelsin, ekrana basılırken **güvenilmez** kabul edilmelidir.

---
> 📚 [İndeks](00_XSS_%C4%B0ndeks.md) · ⬅️ [Bölüm 2](02_Reflected_XSS.md) · ➡️ [Bölüm 4](04_DOM_Based_XSS.md)
