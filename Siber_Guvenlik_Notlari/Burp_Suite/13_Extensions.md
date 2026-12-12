---
title: "Bölüm 13 - Extensions"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Extensions
  - BApp Store
  - Burp Eklentileri
  - Turbo Intruder
  - Autorize
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 13 - Extensions

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Extensions Nedir?
**Extensions**, Burp Suite'in işlevselliğini artıran **eklentilerdir**. Güvenlik test süreçlerinin **özelleştirilmesine**, **yeni özellikler** eklenmesine ve çeşitli görevlerin **otomatikleştirilmesine** imkân tanır.

## 2. Eklenti Yükleme

### 2.1 BApp Store'dan Yükleme
**BApp Store**, PortSwigger'ın incelediği eklentilerin bulunduğu resmi mağazadır.

1. **Extensions sekmesine erişim:** Burp'te **Extensions** sekmesine gidilir.
2. **BApp Store sekmesi:** Mevcut eklentileri görmek için **BApp Store** sekmesi seçilir.
3. **Yükleme:** İstenen eklenti bulunur ve **Install** butonuyla yüklenir.

> [!TIP]
> BApp Store listesinde her eklentinin yanında **Pro extension** işareti olup olmadığına bak. Burp'ün tarayıcısını (Scanner) genişleten eklentiler yalnızca **Professional**'da çalışır; Community'de kurulsa bile işlevsizdir.

### 2.2 Manuel Yükleme
1. **Eklenti dosyasını hazırla:** `.jar` (Java) veya `.py` (Python) dosyası indirilir.
2. **Extensions sekmesine git.**
3. **Add** butonuna tıkla.
4. **Eklenti bilgilerini gir:** Eklentinin tipi seçilir (**Java** veya **Python**), **Select file** ile dosya bulunur.
5. **Yükle:** **Next** ile eklenti yüklenir.

> [!NOTE]
> Burp Java ile yazıldığı için **Python** eklentilerini doğrudan çalıştıramaz; **Jython** (Java üzerinde çalışan Python) gerekir. Jython standalone `.jar` dosyası indirilip **Extensions → Extensions settings → Python environment** bölümünde gösterilmelidir. Aynı şekilde Ruby eklentileri için JRuby gerekir.

> [!WARNING]
> Eklentiler Burp'ün **tüm yetkileriyle** çalışır: Yakaladığın tüm trafiği (çerezler, parolalar, token'lar) görebilir, dosya sistemine erişebilir ve dışarıya bağlantı açabilir. Bu yüzden:
> - Mümkünse yalnızca **BApp Store**'dan yükle.
> - Manuel yüklenecek `.jar` / `.py` dosyalarını yalnızca **güvendiğin kaynaktan** (projenin resmi GitHub deposu) al, yüklemeden önce depoyu ve kodu incele.
> - Kullanmadığın eklentiyi kaldır.

## 3. Sık Kullanılan Burp Suite Eklentileri

| Eklenti | Ne yapar? | Community'de? |
|---|---|---|
| **Turbo Intruder** | Çok hızlı HTTP istekleri göndererek gelişmiş saldırılar yapmayı sağlayan güçlü bir saldırı aracı; saldırılar Python betikleriyle tanımlanır | ✅ Çalışır; Community'deki yavaş Intruder'ın ([Bölüm 6](06_Intruder.md)) en iyi alternatifi |
| **SQLMap entegrasyonu** (BApp Store'da *SQLiPy*) | Popüler **sqlmap** aracını Burp içinden kullanmayı sağlar; SQL injection zafiyetlerini otomatik tespit ve sömürmek için | ✅ (sistemde sqlmap kurulu olmalı) |
| **Autorize** | Otomatik **yetkilendirme kontrolleri** yapar: Gezdiğin her isteği düşük yetkili kullanıcının çereziyle (ve çerezsiz) tekrar gönderip yanıtları karşılaştırır; **erişim kontrolü** zafiyetlerini bulmak için | ✅ |
| **Active Scan++** | Burp'ün yerleşik **pasif ve aktif tarama** yeteneklerini genişletir; daha fazla zafiyet türü tespit eder | ❌ Scanner gerektirir, **Professional** |
| **403 Bypasser** | Erişim kısıtlamalarını (**HTTP 403 Forbidden**) aşma yöntemlerini otomatik dener (farklı yollar, başlıklar, metodlar) | ✅ |

> [!NOTE]
> Autorize'ın bulduğu açıklar **Broken Access Control** sınıfındadır: [A01 Broken Access Control](../OWASP_Top_10/02_A01_Broken_Access_Control.md). SQL injection teknikleri için: [SQL Injection Temelleri](../Web_Hacking/01_SQL_Injection_Temelleri.md)

## 4. Extensions Kullanımı
Yüklenen eklentiler Burp arayüzünde genellikle **yeni bir sekme**, **sağ tık menüsü öğesi** veya **araç çubuğu düğmesi** olarak görünür. Eklentiyi kullanmak için bu yeni arayüz elemanlarından birine tıklanıp eklentinin yönergeleri takip edilir.

> [!TIP]
> Bir eklenti çalışmıyorsa **Extensions → Installed** listesinde eklentiyi seçip alttaki **Output** ve **Errors** sekmelerine bak; yükleme hataları (eksik Jython, sürüm uyumsuzluğu) burada yazar.

## 5. Güncelleme ve Kaldırma

| İşlem | Açıklama |
|---|---|
| **Güncelleme** | Eklentiler otomatik veya manuel güncellenir. BApp Store'dan yüklenenler için **Extensions** sekmesinden güncellemeler kontrol edilip talimatlar izlenir. Manuel yüklenen `.jar` / `.py` eklentiler hiçbir zaman kendiliğinden güncellenmez |
| **Kaldırma** | Eklenti **Extensions** listesinden seçilip **Remove** ile kaldırılır. Silmeden geçici devre dışı bırakmak için **Loaded** kutusundaki işaret kaldırılır |

> [!TIP]
> Bir eklentinin belirli bir sürümünde kalmak istiyorsan (yeni sürüm bir şeyi bozduysa ya da kodunu incelediğin sürümü kullanmak istiyorsan), o sürümün `.jar` dosyasını kendi deposundan indirip **manuel** yükle; böylece otomatik güncellemeyle değişmez.

## 6. API'ler
Burp Suite, geliştiricilere Burp'ün işlevlerini **genişletme ve özelleştirme** imkânı sunan API'ler sağlar. Geliştiriciler bu API'lerle kendi eklentilerini oluşturabilir, mevcut iş akışlarını otomatikleştirebilir ve Burp'ün test süreçlerine entegre yeni özellikler geliştirebilir.

> [!NOTE]
> Güncel Java eklenti API'sinin adı **Montoya API**'dir; eski **Extender API**'nin yerini almıştır. Yeni eklentiler Montoya ile yazılır. Belgeler: [portswigger.github.io/burp-extensions-montoya-api](https://portswigger.github.io/burp-extensions-montoya-api/)

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 12](12_Organizer.md)
