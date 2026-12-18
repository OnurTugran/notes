---
title: "Bölüm 4 - DOM-based XSS"
ana-not: "[[00_XSS_İndeks]]"
tarih: 2026-12-18
aliases:
  - DOM-based XSS
  - DOM XSS
  - DOM Tabanlı XSS
  - Source ve Sink
tags:
  - siber-guvenlik
  - web
  - xss
  - dom
---

# Bölüm 4 - DOM-based XSS

> 📚 [İndeks](00_XSS_%C4%B0ndeks.md)

## 0. Tek Cümleyle
> [!IMPORTANT]
> **DOM-based XSS'te hatayı sunucu değil, sayfanın kendi JavaScript'i yapar:** Sayfadaki JS, URL gibi saldırganın kontrol ettiği bir yerden veri alır (**source**) ve onu kod çalıştırabilen bir yere koyar (**sink**). Reflected ve Stored'da zararlı kodu sayfaya **sunucu** yerleştirir; DOM-based'de **tarayıcıdaki JS** yerleştirir.

| | Reflected / Stored | DOM-based |
|---|---|---|
| **Zararlı kodu sayfaya kim koyar?** | Sunucu (PHP vb.) yanıtı oluştururken | Tarayıcıda çalışan sayfanın JavaScript'i |
| **Zafiyet nerede aranır?** | Sunucu kodunda / HTTP yanıtında | Sayfanın `.js` dosyalarında, F12 → Sources |
| **Payload sunucuya gider mi?** | Evet | Çoğu zaman gitmez (`#` sonrası hiç gönderilmez) |

## 1. DOM-based XSS Nedir?
**DOM-based XSS**, bir web sayfasının **tarayıcı tarafında** çalışan JavaScript kodlarının kötüye kullanılmasıyla gerçekleşir. Zararlı script sayfanın HTML koduna sunucu tarafından yerleştirilmez; bunun yerine kullanıcı etkileşimleri veya sayfa içi nesneler üzerinden **DOM manipüle edilerek** çalıştırılır. Tetiklenme ve saldırı yöntemi (kurbana link açtırmak) Reflected ve Stored XSS'e benzer; fark, zafiyetin **DOM'un istemci tarafında değiştirilmesinden** kaynaklanmasıdır.

Bu tür XSS, sayfanın JavaScript kodunun kötü amaçlı veriyi alıp **dinamik kod çalıştıran** fonksiyonlara (ör. `eval()` veya `innerHTML`) aktardığı durumlarda ortaya çıkar.

### 1.1 Source ve Sink

| Kavram | Anlamı | Örnekler |
|---|---|---|
| **Source** (kaynak) | Saldırganın kontrol edebildiği veri | `location.hash` (URL'de `#` sonrası), `location.search` (URL'de `?` sonrası), `document.referrer`, `document.cookie`, `postMessage` verisi |
| **Sink** (havuz) | Gelen veriyi **kod / HTML olarak** işleyen yer | `innerHTML`, `outerHTML`, `document.write()`, `eval()`, `setTimeout("metin")`, `element.src` / `href` (`javascript:` ile) |

```mermaid
flowchart LR
    S["Source<br/>location.hash / location.search"] -->|"sayfanın JS'i, filtrelemeden"| K["Sink<br/>innerHTML / eval()"]
    K --> X["Saldırganın kodu çalışır"]
```

> [!TIP]
> DOM XSS ararken sayfanın JS dosyalarında **sink**'leri ara (`innerHTML`, `eval(`, `document.write`), sonra bunlara verinin **nereden** geldiğini geriye doğru takip et. Veri bir source'tan filtrelenmeden geliyorsa zafiyet vardır.

### 1.2 eval()
Kendisine verilen **metni JavaScript kodu olarak** değerlendirip çalıştırır.

```javascript
var userInput = 'console.log(1)';
eval(userInput); // çıktı: 1
```

Kullanıcı girdisi olarak verilen `console.log(1)` metni `eval()` tarafından **kod olarak** çalıştırılır ve konsola `1` yazılır. Girdiyi saldırgan belirleyebiliyorsa, istediği kodu çalıştırır.

### 1.3 innerHTML
Bir HTML öğesinin içeriğini okumak veya **değiştirmek** için kullanılır. Atanan metin **HTML olarak** yorumlanır.

```javascript
document.getElementById('example').innerHTML = 'Hello, World!';
```

`id`'si `example` olan öğenin içeriği `Hello, World!` ile güncellenir. Atanan metin HTML etiketleri içeriyorsa tarayıcı onları gerçek öğelere çevirir.

> [!NOTE]
> Güvenli alternatif `textContent`'tir: `element.textContent = girdi` atanan değeri **her zaman düz metin** olarak yazar, HTML olarak yorumlamaz.

## 2. Document Object Model (DOM)
**DOM**, bir web belgesinin yapısını, stilini ve içeriğini programatik olarak erişilebilir ve düzenlenebilir biçimde temsil eden bir **programlama arayüzüdür**. HTML ve XML belgeleri için bir standarttır ve sayfaların dinamik içerikle güncellenmesini sağlar. Belgenin her parçasını bir **düğüm** olarak modelleyen bir **ağaç yapısıdır**.

```mermaid
flowchart TD
    D["document"] --> H["html"]
    H --> HE["head"]
    H --> B["body"]
    HE --> T["title → 'Home'"]
    B --> DIV["div id='output'"]
    B --> P["p class='info'"]
    P --> TX["metin düğümü: 'Merhaba'"]
```

### 2.1 DOM Yapısı

| Bileşen | Açıklama |
|---|---|
| **Düğümler (nodes)** | DOM ağacında her öğe, metin, yorum vb. bir düğümdür. `<div>`, `<p>`, `<span>` gibi her etiket bir **öğe düğümüdür** |
| **Öznitelikler (attributes)** | Öğelere bağlı özel bilgiler (`class`, `id`, `style`); düğüm özellikleri olarak erişilir |
| **Metin düğümleri** | HTML'deki metin içerikleri, onları içeren öğenin **çocuğu** olarak metin düğümleri halinde saklanır |

### 2.2 DOM ve JavaScript
JavaScript, **DOM API**'lerini kullanarak sayfanın yapısını, stilini ve içeriğini dinamik olarak değiştirebilir; sayfa yüklendikten sonra bile içerik güncellenebilir:

| İşlem | Açıklama |
|---|---|
| **Eleman ekleme/silme** | Sayfaya yeni HTML öğeleri eklemek veya mevcutları silmek |
| **Öznitelik değiştirme** | Öğelerin sınıflarını, stillerini veya diğer özniteliklerini güncellemek |
| **Olay yönetimi** | Öğelere olay dinleyicileri ekleyerek tıklama, fare hareketi gibi etkileşimlere yanıt vermek |

### 2.3 DOM'un Önemi
DOM, geliştiricilere kullanıcı etkileşimlerine dinamik yanıt verme ve içeriği gerçek zamanlı güncelleme imkânı verir. Örneğin kullanıcı bir formu doldurduğunda veya bir butona tıkladığında JavaScript DOM'u değiştirir ve sayfanın **tamamı yeniden yüklenmeden** güncellenir. DOM, modern web uygulamalarının dinamik ve etkileşimli olmasının temelidir.

> [!NOTE]
> Tarayıcıda **F12 → Elements** sekmesinde görülen şey DOM'un o anki halidir; **Ctrl+U** (sayfa kaynağı) ise sunucunun gönderdiği ilk HTML'dir. DOM XSS'te payload genelde yalnızca Elements'te görünür, sayfa kaynağında görünmez.

## 3. DOM-based XSS Saldırısı Örnekleri
DOM tabanlı XSS, sayfa sunucudan yüklenirken değil, **istemci tarafındaki scriptler çalışırken** ortaya çıkar.

> [!CAUTION]
> Kaynak metindeki dört örneğin payload'larında hatalar vardı; aşağıda **çalışan** halleri yazıldı ve her birinde neyin neden düzeltildiği belirtildi. Genel kural: `innerHTML` ile eklenen **`<script>` etiketleri çalışmaz** (HTML5 standardı bunu engeller); bu yüzden innerHTML sink'lerinde `<img src=x onerror=...>` gibi olay işleyicili payload'lar kullanılır.

### 3.1 URL Fragment'ten DOM'a Enjeksiyon
**Kaynak kod:**

```javascript
document.getElementById('output').innerHTML = window.location.hash.substring(1);
```

**Payload:**

```text
https://example.com#<img src=x onerror=alert(1)>
```

URL'nin `#` sonrası (fragment) `substring(1)` ile `#` atılarak alınıyor ve doğrudan bir öğenin `innerHTML`'ine yazılıyor. Tarayıcı `<img>` öğesini oluşturur, `x` adlı resim yüklenemeyince `onerror` çalışır.

> [!NOTE]
> - Kaynak metin payload olarak `#<script>alert(1)</script>` veriyordu; innerHTML ile eklenen `<script>` **çalışmaz**, bu yüzden `<img onerror>` kullanıldı.
> - `#` sonrası tarayıcı tarafından **sunucuya hiç gönderilmez**. Bu yüzden bu saldırı sunucu loglarında görünmez ve sunucu tarafı filtreler onu engelleyemez.

### 3.2 eval() ile XSS
**Kaynak kod:**

```javascript
window.onload = function() {
    const productId = new URLSearchParams(window.location.search).get('id');
    eval('getProduct(' + productId.toString() + ')');
}
```

Sayfa yüklendiğinde URL'deki `id` parametresi alınıp `eval()` içinde `getProduct()` çağrısına **tırnaksız** olarak ekleniyor. Normal kullanımda:

```text
?id=5   →   eval('getProduct(5)')   →   getProduct(5)
```

**Payload:**

```text
https://example.com/products?id=1);alert(1)//
```

```text
eval('getProduct(1);alert(1)//)')   →   getProduct(1); alert(1); //)
```

| Parça | Görevi |
|---|---|
| `1)` | `getProduct(` çağrısına bir değer verip **parantezi kapatır** |
| `;` | O ifadeyi bitirir |
| `alert(1)` | Saldırganın kodu |
| `//` | JavaScript **yorum satırı** başlatır; koddaki artık `)` karakterini etkisiz bırakır (yoksa sözdizimi hatası olurdu) |

> [!NOTE]
> Kaynak metindeki payload `');alert(1)//` idi. Koddaki değer **tırnak içinde değil**, bu yüzden baştaki `'` yeni bir string açar ve kod sözdizimi hatası verip **çalışmaz**. Payload, girdinin koddaki bağlamına göre seçilmelidir: tırnak içindeyse önce tırnak kapatılır (`');...`), değilse doğrudan parantez kapatılır (`1);...`).

### 3.3 innerHTML ile XSS (location.search)
**Kaynak kod:**

```javascript
document.getElementById('content').innerHTML = unescape(location.search.substring(1));
```

**Payload:**

```text
https://example.com?%3Cimg%20src%3Dx%20onerror%3Dalert(1)%3E
```

URL'nin `?` sonrası (`location.search`), `unescape()` ile URL kodlaması çözülüp doğrudan `innerHTML`'e yazılıyor. Çözülen değer `<img src=x onerror=alert(1)>` olur ve kod çalışır.

> [!NOTE]
> Kaynak metindeki `%3Cscript%3Ealert(1)%3C/script%3E` payload'ı yine innerHTML'e `<script>` eklediği için **çalışmaz**; olay işleyicili bir etiketle değiştirildi.

### 3.4 Öznitelikten Çıkarak onerror ile XSS
Kaynak metindeki örnek:

```html
<img src="" id="image">
<script>
  document.getElementById('image').src = location.hash.substring(1);
</script>
```

Payload olarak `#invalid-image" onerror="alert(1)` veriliyordu. **Bu örnek çalışmaz:** `.src` özelliğine atanan değer HTML olarak yorumlanmaz, sadece resim adresi olur; içindeki `"` işareti öznitelikten çıkamaz ve yeni bir `onerror` özniteliği oluşmaz.

Aynı payload, kod HTML'i **metin birleştirerek** oluşturduğunda çalışır:

```javascript
document.getElementById('box').innerHTML = '<img src="' + location.hash.substring(1) + '">';
```

```text
https://example.com#x" onerror="alert(1)
```

```html
<img src="x" onerror="alert(1)">
```

`"` karakteri `src` özniteliğini kapatır, ardından yeni bir `onerror` özniteliği eklenir; resim yüklenemeyince kod çalışır.

> [!TIP]
> Bu dört örneğin ortak dersi: Zafiyet `location.hash` / `location.search` (source) ile `innerHTML` / `eval` (sink) arasında **filtre olmamasıdır**. Savunma: innerHTML yerine `textContent`, eval yerine doğrudan fonksiyon çağrısı (`getProduct(Number(productId))`) kullanmak.

## 4. Uygulama: Üçgen Alanı Hesaplayıcı

### 4.1 Uygulamanın İncelenmesi
**Yükseklik** ve **taban** değerleri alarak üçgen alanı hesaplayan bir uygulama. Çalışma mantığını anlamak için değerler girilmiştir:

```text
https://example.com/?height=5&base=12
```

**Oluşan kod:**

```html
<script>
  var height = 5;
  var base = 12;
  var ans = base * height / 2;
  document.getElementById("answer").innerHTML = "<b>Area:</b> " + ans;
</script>
```

Tarayıcının geliştirici araçlarıyla (**F12**) bakıldığında, URL'deki `height` ve `base` değerlerinin HTML içindeki JavaScript koduna **doğrudan** yazıldığı görülmüştür. Burası istismar edilebilir bir nokta olarak belirlenmiştir.

### 4.2 Zafiyetin Tespit Edilmesi
Yükseklik alanına, uyarı kutusunda **1** yazdıran bir payload girilmiştir:

```text
https://example.com/?height=5; alert(1)&base=12
```

**Oluşan kod:**

```html
<script>
  var height = 5;alert(1);
  var base = 12;
  var ans = base * height / 2;
  document.getElementById("answer").innerHTML = "<b>Area:</b> " + ans;
</script>
```

Payload ile `height` değişkeninin satırı `;` ile **kapatılmış** ve ardından `alert(1);` kodu eklenmiştir. Sayfa açıldığında uyarı kutusu çıkar.

> [!NOTE]
> **Bu uygulama teknik olarak "DOM-based" değil, JavaScript bağlamındaki bir _Reflected XSS_'tir.** Değeri script bloğunun içine yerleştiren tarayıcıdaki JS değil, **sunucudaki PHP** kodudur (aşağıdaki kaynak koda bak); payload HTTP yanıtının içinde gelir. Kurs bunu DOM başlığı altında anlatıyor; sınav sorusunda kursun ifadesini kullan, ama gerçek sınıflandırmanın bu olduğunu bil.

### 4.3 Kaynak Kod Analizi
Zafiyetin temel sebebi, kullanıcı girdisinin yeterli kontrol veya filtreden geçirilmeden doğrudan sayfaya (burada **JavaScript kodunun içine**) yazılmasıdır.

**Zafiyetli kod:**

```php
<?php
    if (isset($_GET['base']) && isset($_GET['height'])) {
        echo '<div class="alert alert-success" id="answer"></div>';
        echo '<script>';
        echo 'var height = ' . $_GET['height'] . ';';
        echo 'var base = ' . $_GET['base'] . ';';
        echo 'var ans = base * height / 2;';
        echo 'document.getElementById("answer").innerHTML = "<b>Area:</b> " + ans;';
        echo '</script>';
    }
?>
```

`base` ve `height` değerleri **doğrudan JavaScript kodunun içine** ekleniyor. Bu parametreler zararlı içerik taşıyorsa tarayıcıda kod olarak çalışır.

**Kaynak metnin "güvenli" kod örneği:**

```php
<?php
    if (isset($_GET['base']) && isset($_GET['height'])) {
        $base = htmlspecialchars($_GET['base'], ENT_QUOTES, 'UTF-8');
        $height = htmlspecialchars($_GET['height'], ENT_QUOTES, 'UTF-8');

        echo '<div class="alert alert-success" id="answer"></div>';
        echo '<script>';
        echo 'var height = ' . $height . ';';
        echo 'var base = ' . $base . ';';
        echo 'var ans = base * height / 2;';
        echo 'document.getElementById("answer").innerHTML = "<b>Area:</b> " + ans;';
        echo '</script>';
    }
?>
```

Kurs bu düzeltmeyi şöyle açıklıyor: `htmlspecialchars` HTML'e özgü özel karakterleri (`<`, `>`, `&`, `"`, `'`) HTML varlıklarına (`&lt;`, `&gt;`, `&amp;`, `&quot;`, `&#039;`) dönüştürür ve bu karakterler düz metin olarak gösterilir.

> [!WARNING]
> **Bu düzeltme bu örnekte işe yaramaz.** Test payload'ı olan `5; alert(1)` içinde `<`, `>`, `&`, `"`, `'` karakterlerinin **hiçbiri yok**; `htmlspecialchars` onu hiç değiştirmez ve kod yine çalışır. Sebep: Girdi HTML'e değil **JavaScript koduna** yazılıyor; HTML kodlaması JavaScript bağlamını korumaz ([Bölüm 2 - bağlam uyarısı](02_Reflected_XSS.md)).
>
> **Doğru düzeltme:** Değerin **sayı olduğunu doğrulamak / sayıya çevirmek**:
> ```php
> $height = (float) $_GET['height'];   // "5; alert(1)" → 5
> $base   = (float) $_GET['base'];
> ```
> ya da değeri JavaScript'e her zaman güvenli aktaran `json_encode()` kullanmak: `'var height = ' . json_encode($_GET['height']) . ';'`

---
> 📚 [İndeks](00_XSS_%C4%B0ndeks.md) · ⬅️ [Bölüm 3](03_Stored_XSS.md) · ➡️ [Bölüm 5](05_Blind_XSS.md)
