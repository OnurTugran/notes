---
title: "Bölüm 7 - Repeater"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Repeater
  - Repeater
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 7 - Repeater

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Repeater Nedir?
**Repeater**, isteklerin **manuel olarak düzenlenip tekrar gönderilmesini** sağlayan bir araçtır. Güvenlik testlerinde hedef uygulamanın **nasıl tepki verdiğini** gözlemlemek için önemlidir. İsteklerde yapılan değişikliklerin sonuçlarını hızlıca görmek, güvenlik açıklarının belirlenmesine katkı sağlar.

> [!NOTE]
> **Intruder ile farkı:** Intruder bir listeyi **otomatik** dener ([Bölüm 6](06_Intruder.md)); Repeater ise tek bir isteği **elle**, adım adım değiştirip sonucuna bakmak içindir. Genelde önce Repeater'da bir zafiyetin varlığı denenir, sonra gerekirse Intruder ile otomatikleştirilir.

## 2. Kullanım
Repeater'ı kullanmak için önce bir isteği yakalamak gerekir. İstek, Burp'ün **Proxy** modülüyle yakalanabilir ya da başka bir Burp aracından Repeater'a gönderilebilir.

1. **İstek yakalama:** Burp'ün **Proxy** özelliğiyle trafik üzerinden bir istek yakalanır ([Bölüm 5 - Proxy](05_Proxy.md)).
2. **Repeater'a gönderme:** Yakalanan isteğe sağ tıklanıp **Send to Repeater** seçilir (kısayol: **Ctrl+R**).
3. **Düzenleme ve gönderme:** **Repeater** sekmesine geçilir. İstekte değiştirilmek istenen alanlar bulunup düzenlenir. Değişiklikler bitince **Send** butonuna tıklanarak istek tekrar gönderilir.

```mermaid
flowchart LR
    P["Proxy / HTTP history"] -->|"Ctrl+R"| R["Repeater<br/>istek (sol)"]
    R -->|"düzenle + Send"| S["Sunucu"]
    S --> Y["Yanıt (sağ)"]
    Y -->|"sonuca göre tekrar düzenle"| R
```

## 3. İstek Düzenleme
Repeater'ın sol tarafındaki istek üzerinde şunlar değiştirilebilir:

| Ne değiştirilir? | Açıklama | Örnek |
|---|---|---|
| **Metod** | GET, POST gibi HTTP metodu | `GET` yerine `PUT` veya `DELETE` denemek |
| **URL** | İstek yapılan adres ve parametreleri | `/api/users/5` → `/api/users/6` (başka kullanıcının verisi gelir mi?) |
| **Başlıklar ve parametreler** | HTTP başlıkları ve gönderilen veriler (ör. form verileri) | Çerezi `SubscriptionType=premium` yapmak, gizli `rol=kullanici` alanını `rol=admin` yapmak |

> [!NOTE]
> Kaynak metinde bu üç madde "Response" başlığı altında geçiyor, ama bunlar **isteğin** üzerinde yapılan değişikliklerdir; yanıt yalnızca okunur. Not bu yüzden ayrı başlıkta topladı.

> [!TIP]
> İsteğe sağ tık → **Change request method**, GET isteğini POST'a (ya da tersine) çevirirken parametreleri de URL'den gövdeye kendisi taşır. Elle çevirmekten daha az hata çıkar.

## 4. Response (Yanıt)
İstek gönderildikten sonra yanıt Repeater arayüzünün **sağ bölümünde** görünür. Buradan **HTTP durum kodu**, **yanıt başlıkları** ve **yanıt içeriği** gibi bilgilere erişilir. Yanıtları incelemek, hedef uygulamanın farklı isteklere nasıl tepki verdiğini anlamayı sağlar.

| Görünüm | Ne gösterir? |
|---|---|
| **Pretty** | Yanıtı biçimlendirilmiş (JSON/HTML girintili) gösterir |
| **Raw** | Yanıtı olduğu gibi, ham haliyle gösterir |
| **Hex** | Yanıtı bayt bayt gösterir |
| **Render** | HTML yanıtı bir tarayıcı gibi çizer |

> [!TIP]
> - Yanıt bir yönlendirmeyse (`302`), üstte beliren **Follow redirection** butonuyla yönlendirmeyi takip edebilirsin.
> - Sağ üstteki **`<` `>`** okları, o sekmede daha önce gönderdiğin istek/yanıt çiftleri arasında geri ileri gider; denemeleri karşılaştırmak için kullanışlıdır.
> - Her deneme için yeni sekme açılabilir (sekme başlığına çift tıklayıp yeniden adlandırılır: `login-sqli`, `idor-test`).

## 5. Örnek: Çerez Manipülasyonu
Web Bilgi Toplama lab'ındaki `SubscriptionType=free` çerezi Repeater'da şöyle test edilir:

```text
GET / HTTP/1.1
Host: hedef
Cookie: SubscriptionType=premium
```

1. Orijinal isteği (`free`) gönder, yanıtın boyutunu ve içeriğini not et.
2. Çerezi `premium` yapıp tekrar **Send** de.
3. Yanıt değiştiyse (yeni içerik, farklı boyut), sunucu yetkiyi istemcideki çereze göre veriyor demektir: **Broken Access Control** ([A01](../OWASP_Top_10/02_A01_Broken_Access_Control.md)).

> [!WARNING]
> Repeater ile gönderilen her istek hedefe gerçekten gider. Yalnızca izinli hedeflerde ve kendi lab ortamında kullan.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 6](06_Intruder.md) · ➡️ [Bölüm 8](08_Sequencer.md)
