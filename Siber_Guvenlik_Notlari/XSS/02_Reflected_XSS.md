---
title: "Bölüm 2 - Reflected XSS"
ana-not: "[[00_XSS_İndeks]]"
tarih: 2026-12-16
aliases:
  - Reflected XSS
  - Yansıtılan XSS
  - Kalıcı Olmayan XSS
  - HTML Injection
tags:
  - siber-guvenlik
  - web
  - xss
---

# Bölüm 2 - Reflected XSS

> 📚 [İndeks](00_XSS_%C4%B0ndeks.md)

## 1. Reflected XSS Nedir?
**Reflected XSS**, zararlı bir script'in bir web uygulamasına gönderilip **kullanıcının tarayıcısında yansıtıldığı** bir saldırı türüdür. Genellikle kullanıcılar **sosyal mühendislikle** aldatılarak XSS payload'ını içeren bir **linke tıklatılır**.

Bu bağlantı zararlı kodu içeren bir HTTP isteğini tetikler; sunucu bu kodu **HTTP yanıtında geri yansıtır** ve kod kullanıcının tarayıcısında çalışır. Süreç **tek bir istek/yanıt döngüsüyle** tamamlandığı ve kullanıcı etkileşimi gerektirdiği için Reflected XSS olarak bilinir: Saldırının **her kurban için yeniden** yapılması gerekir.

```mermaid
sequenceDiagram
    participant S as Saldırgan
    participant K as Kurban (tarayıcı)
    participant W as Web uygulaması
    S->>K: Zararlı link gönderir (e-posta, mesaj)
    K->>W: GET /home?search=<script>...</script>
    W->>K: Yanıt: "...<script>...</script>..." (filtrelenmeden yansıtılır)
    Note over K: Script, sitenin kendi kodu gibi çalışır
```

### 1.1 Örnek
Saldırgan, zararlı bir script içeren ve bu script'in uygulama tarafından sayfada gösterilmesini sağlayan bir URL hazırlar:

```text
https://example.com/home?search=<script>alert('XSS')</script>
```

Bu örnekte sayfadaki arama kutusu çalıştırıldığında, `search` parametresiyle yapılan **GET** isteğindeki XSS payload'ı sayfaya dahil edilmiştir.

URL'ye tıklandığında payload, kullanıcının tarayıcısında, kullanıcının o anda etkileşimde olduğu uygulamanın **bağlamında** çalışır. Bu script kullanıcının bilgilerine erişebilir veya kötü niyetli eylemler gerçekleştirebilir.

> [!TIP]
> Gerçekte link genellikle **URL kodlanmış** halde gönderilir ve göze daha az çarpar: `?search=%3Cscript%3Ealert('XSS')%3C%2Fscript%3E`. Kodlamayı çözmek/yapmak için: [Burp Suite - Decoder](../Burp_Suite/09_Decoder.md)

## 2. Uygulamanın İncelenmesi
Sayfada bir **arama kutusu** bulunuyor. `cars` kelimesiyle arama yapılıp uygulamanın tepkisi gözlenmiştir:
- Aratılan verinin sayfadaki **uyarı kutusuna yazdırıldığı** görülmüştür.
- Verinin sunucuya **`q` GET parametresiyle** gönderildiği görülmüştür.

> [!NOTE]
> İlk adım her zaman zararsız, **benzersiz bir kelimeyle** (ör. `cars` ya da `xsstest123`) denemektir. Sonra yanıtın kaynağında (Ctrl+U ya da Burp'te Response) bu kelimenin **nerede ve nasıl** göründüğüne bakılır: düz metin olarak mı, bir HTML özniteliğinin içinde mi, bir `<script>` bloğunun içinde mi? Payload bu **bağlama** göre seçilir.

## 3. Zafiyetin Tespit Edilmesi
Arama kutusuna, sayfada **"1"** yazan bir uyarı kutusu çıkaran basit bir XSS payload'ı yazılıp aratılmıştır. Kodun çalıştığı gözlenmiştir: HTML kodlarının arasına dahil edilen JavaScript **başarıyla çalıştırılmıştır**.

```text
?q=<script>alert(1)</script>
```

> [!TIP]
> Aynı test Burp'te yapılabilir: Arama isteğini **Repeater**'a gönderip `q` parametresini değiştir; yanıtta payload'ın `<script>` olarak mı yoksa `&lt;script&gt;` olarak mı döndüğüne bak. İlki zafiyet, ikincisi kodlanmış (güvenli) çıktıdır ([Burp Suite - Repeater](../Burp_Suite/07_Repeater.md)).

## 4. HTML Injection
JavaScript'in yanı sıra sayfaya **HTML kodu** da dahil edilebilir. Böylece sayfanın tasarımı değiştirilebilir ve saldırganın amaçlarına göre tasarlanmış yanıltıcı bir **sosyal mühendislik** saldırısına dönüşebilir. Bu saldırı tipine **HTML Injection** denir.

```text
?q=<h1 style="color:green;">TEST</h1>
```

Burada `<h1>` başlık etiketi içinde **"TEST"** yazdırılmış, rengi **yeşil** olarak belirlenmiştir.

> [!NOTE]
> HTML Injection, XSS'in "kod çalıştırmayan" kardeşidir: Script çalışmasa bile saldırgan gerçek sitenin içine sahte bir **giriş formu** ya da yanıltıcı bir duyuru yerleştirebilir. Bir alanda HTML injection varsa, XSS'in de olup olmadığı mutlaka denenmelidir.

## 5. Kaynak Kod Analizi
Zafiyetin temel sebebi, **kullanıcı girdisinin yeterli kontrolden veya filtreden geçirilmeden doğrudan tarayıcıda gösterilmesidir**.

### 5.1 Zafiyetli Kod
Aşağıdaki PHP kodu, kullanıcıdan alınan girdiyi kontrol etmeden doğrudan HTML içinde gösteriyor:

```php
<?php
    if (isset($_GET['q'])) {
        $q = $_GET['q'];
        echo '<div class="alert alert-danger" role="alert">
            No Result Found for <b>' . $q . '</b>
        </div>';
    }
?>
```

1. Kod, URL'deki `q` GET parametresinin varlığını kontrol eder.
2. Parametre varsa değeri `$q` değişkenine atanır.
3. `$q`, **hiçbir güvenlik önlemi alınmadan** `<div>` içindeki `<b>` etiketlerinin arasına doğrudan yazılır.

`q` olarak `<script>alert(1)</script>` gönderilirse bu script kullanıcının tarayıcısında çalışır ve uyarı kutusunda **1** yazar.

### 5.2 Güvenli Kod
Bu örnekte **`htmlspecialchars`** fonksiyonuyla kullanıcı girdisi güvenli şekilde ekrana basılıyor:

```php
<?php
    if (isset($_GET['q'])) {
        $q = $_GET['q'];
        echo '<div class="alert alert-danger" role="alert">
            No Result Found for <b>' . htmlspecialchars($q) . '</b>
        </div>';
    }
?>
```

`htmlspecialchars`, HTML'e özgü özel karakterleri **HTML varlıklarına** (entity) dönüştürür:

| Karakter | HTML varlığı |
|---|---|
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |
| `'` | `&#039;` |

Bu düzenlemeyle `q` içindeki potansiyel zararlı scriptler **zararsız metne** dönüşür. Kullanıcı `<script>` etiketi gönderse bile tarayıcı bunu bir HTML öğesi olarak değil, yalnızca **düz metin** olarak işler.

```text
Gönderilen:  <script>alert(1)</script>
Sayfaya yazılan:  &lt;script&gt;alert(1)&lt;/script&gt;
Ekranda görünen:  <script>alert(1)</script>   (metin olarak, çalışmaz)
```

> [!IMPORTANT]
> Çıktı kodlaması (output encoding) **bağlama göre** yapılmalıdır. `htmlspecialchars`, girdi HTML gövdesine ya da **tırnak içindeki** bir özniteliğe yazılıyorsa korur. Ama girdi doğrudan bir `<script>` bloğunun içine, tırnaksız bir özniteliğe ya da `href="..."` içine (`javascript:` adresi) yazılıyorsa tek başına yetmez. Ek bir savunma katmanı olarak çerezlerde `HttpOnly` ve bir **CSP** kullanılır ([Bölüm 1](01_XSS_Giri%C5%9F.md)).

---
> 📚 [İndeks](00_XSS_%C4%B0ndeks.md) · ⬅️ [Bölüm 1](01_XSS_Giri%C5%9F.md) · ➡️ [Bölüm 3](03_Stored_XSS.md)
