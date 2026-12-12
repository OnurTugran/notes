---
title: "Bölüm 10 - Comparer"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Comparer
  - Comparer
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 10 - Comparer

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Comparer Nedir?
**Comparer**, veri parçalarını **karşılaştırıp aralarındaki farkları** analiz etmeyi sağlar. Özellikle güvenlik testlerinde:
- benzer iki işlem arasındaki **ince farkları** belirlemek,
- iki farklı **oturum belirtecinin** yapısal farklarını anlamak

gibi durumlarda kullanışlıdır. Comparer ile yapılan analizler güvenlik açıklarının belirlenmesine yardımcı olur ve uygulamanın nasıl davrandığını daha iyi anlamayı sağlar.

> [!NOTE]
> Comparer'a istediğin kadar veri eklenebilir ama karşılaştırma her seferinde **iki öğe arasında** yapılır: Listeden bir öğe üstte, bir öğe altta seçilir.

## 2. Comparer Kullanımı

### 2.1 Karşılaştırma Türleri
Comparer iki ana karşılaştırma modu sunar:

| Mod | Ne karşılaştırır? | Ne zaman? |
|---|---|---|
| **Bytes** | Veriyi **bayt düzeyinde** | Binary dosyalar, resimler, şifreli veya kodlanmış veriler |
| **Words** | **Metin tabanlı** veriyi, kelime kelime | HTML kodları, JSON yanıtları, düz metin |

### 2.2 Veri Girişi

| Yöntem | Açıklama |
|---|---|
| **Manuel giriş** | Karşılaştırılacak veriler Comparer arayüzüne doğrudan yapıştırılır (**Paste**) veya dosyadan yüklenir (**Load**) |
| **Diğer araçlardan gönderme** | Proxy, Repeater gibi araçlarda yakalanan veriler sağ tık → **Send to Comparer** ile aktarılır |

## 3. Karşılaştırma ve Analiz
Karşılaştırma başlatıldığında (**Words** veya **Bytes** butonu) Comparer iki veri arasındaki farkları **görsel olarak vurgular**:
- **Words** modunda farklı kelime ve satırlar **renk kodlarıyla** işaretlenir.
- **Bytes** modunda bayt düzeyindeki farklılıklar gösterilir.

Pencerenin altındaki açıklama (legend) renklerin anlamını verir: **Modified** (değişmiş), **Deleted** (silinmiş), **Added** (eklenmiş).

> [!TIP]
> **Sync views** kutusu işaretliyken iki panel birlikte kayar; uzun yanıtlarda farkın yerini kaybetmemek için açık tut.

Karşılaştırma sonuçları; güvenlik açıklarının belirlenmesinde, uygulama mantığının anlaşılmasında ve belirli işlemlerin sonuçlarının **neden farklı olduğunun** ayrıntılı incelenmesinde kullanılır.

## 4. Tipik Kullanım Senaryoları

| Senaryo | Neyi karşılaştırırsın? | Ne ararsın? |
|---|---|---|
| **Kullanıcı adı keşfi** (username enumeration) | Var olan bir kullanıcı adıyla ve olmayan bir kullanıcı adıyla yapılan iki başarısız giriş yanıtını | "Hatalı parola" ↔ "Kullanıcı bulunamadı" gibi farklı mesajlar; tek kelime ya da tek bayt fark bile kullanıcı adlarının tespit edilebildiğini gösterir |
| **Intruder sonucu** | Farklı uzunlukta dönen yanıtı normal bir yanıtla ([Bölüm 6](06_Intruder.md)) | Doğru payload'ın sayfada neyi değiştirdiği |
| **Yetki testi** | Normal kullanıcı ve yönetici çereziyle alınan iki yanıtı ([Bölüm 7](07_Repeater.md)) | Yalnızca yöneticiye görünmesi gereken içerik normal kullanıcıya da geliyor mu? |
| **Token yapısı** | Ardışık iki oturum token'ını ([Bölüm 8](08_Sequencer.md)) | Değişmeyen sabit kısımlar, artan sayaçlar |
| **Kör SQL injection** | `AND 1=1` ve `AND 1=2` ile alınan iki yanıtı | Doğru/yanlış koşulda sayfanın değişip değişmediği ([Blind SQL](../Web_Hacking/01.2_Blind_SQL.md)) |

> [!TIP]
> Yanıtlar arasında sadece tarih, CSRF token'ı gibi her istekte zaten değişen alanlar farklıysa, bunlar gürültüdür. Asıl aranan, isteğin **senin değiştirdiğin kısmına bağlı** olarak değişen yerlerdir.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 9](09_Decoder.md) · ➡️ [Bölüm 11](11_Logger.md)
