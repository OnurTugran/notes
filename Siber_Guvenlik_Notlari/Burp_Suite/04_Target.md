---
title: "Bölüm 4 - Target"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Target
  - Site Map
  - Scope
  - Issue Definitions
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 4 - Target

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Target Nedir?
**Target**, Burp Suite'in üst araç çubuğunda yer alır ve web uygulaması güvenlik testleri için **hedef site veya sitelerle ilgili bilgileri** gösterir.

| Sekme | Açıklama |
|---|---|
| **Site map** (Site Haritası) | Test edilen sitelerin **ağaç yapısı** görünümü; sitenin URL yapısını izleyen dosya ve dizinler |
| **Scope** (Kapsam) | Testin kapsamı: hangi hedeflerin test edileceği, hangilerinin dışarıda bırakılacağı |
| **Issue definitions** (Sorun Tanımları) | Burp'ün tanıdığı güvenlik açıklarının bilgi havuzu |

> [!NOTE]
> Yeni Burp sürümlerinde Scope ayrı bir sekme değil; Target'taki **Scope settings** butonundan ya da **Settings → Project → Scope** yolundan açılır. İşlevi aynıdır.

## 2. Site Map (Site Haritası)
Site Map sekmesi, web uygulamasının **yapısal bir görünümünü** sağlar. Buradaki keşifler otomatik ve manuel araçlarla zenginleştirilebilir.

| Özellik | Açıklama |
|---|---|
| **Filtreleme** | Belirli türdeki dosyaları (ör. resimler, stil dosyaları) gizlemek ya da yalnızca belirli HTTP metodlarına (GET, POST vb.) sahip istekleri göstermek için filtreler kullanılır |
| **Detay görünümü** | Her URL için yapılan istekler ve alınan yanıtlar ayrıntılı incelenebilir. Bu, güvenlik açıklarının tespiti için kritik öneme sahiptir |

> [!TIP]
> Site haritası, Proxy'den geçen trafikle kendiliğinden dolar ([Bölüm 3 - Live passive crawl](03_Dashboard.md)). Ağaçta **siyah** görünen öğeler gerçekten istenmiş sayfalardır; **gri** olanlar ise sayfalardaki linklerden **keşfedilmiş ama henüz istenmemiş** adreslerdir. Gri öğeler incelenmemiş yerleri gösterir.

### 2.1 Request ve Response
Listedeki isteklerden birine tıklanınca listenin altında **request** (istek) ve **response** (yanıt) detayları görünür:

| | Açıklama |
|---|---|
| **Request (İstek)** | İstemcinin, belirli HTTP metodlarını kullanarak bir web sunucusundan **veri almak** veya sunucuya **veri göndermek** için yaptığı işlem |
| **Response (Yanıt)** | Web sunucusunun isteğe verdiği cevap. İstenen kaynağın **durumunu** (durum kodu), sunucu hakkında bilgileri (başlıklar) ve isteğe bağlı olarak istenen **kaynağın kendisini** (gövde) içerir |

> [!NOTE]
> İstek ve yanıtın yapısı (method, başlıklar, gövde, durum kodları): [Hypertext Transfer Protocol (HTTP)](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/04_Hypertext_Transfer_Protocol_HTTP.md). Yanıt başlıklarında nelere bakılacağı (`Server`, `X-Powered-By`, `Set-Cookie`): [Web Bilgi Toplama - Websitesinde Kullanılan Teknolojiler](../Web_Uygulamalar%C4%B1nda_Bilgi_Toplama/03_Websitesinde_Kullan%C4%B1lan_Teknolojiler.md)

### 2.2 Sağ Tık Menüsü
Listedeki bir isteğe **sağ tıklanınca** istek üzerinde yapılabilecek işlemlerin menüsü açılır. Bu menüde:
- İsteği **diğer Burp araçlarına göndermek** (Repeater, Intruder, Comparer...)
- Adresi **kopyalamak**
- Adresi **tarayıcıda açmak**
- Hedefi **kapsama eklemek** (Add to scope)

gibi birçok işlem bulunur.

> [!TIP]
> En sık kullanılan kısayol: Bir isteği seçip **Ctrl+R** ile Repeater'a, **Ctrl+I** ile Intruder'a göndermek.

## 3. Scope (Kapsam)
Güvenlik testinin doğru ve verimli yönlendirilmesi için **kapsamın** (scope) doğru tanımlanması gerekir.

| Özellik | Açıklama |
|---|---|
| **Ekleme ve çıkarma** | Web siteleri veya URL'ler kapsama eklenip çıkarılabilir. Bu, testi odaklamak ve yanlış pozitifleri ya da gereksiz trafiği azaltmak için önemlidir |
| **Gelişmiş filtreler** | Belirli URL desenlerine göre kapsam tanımlanabilir; daha ayrıntılı kontrol sağlar |

> [!TIP]
> Kapsam tanımlandıktan sonra **Site map** ve **Proxy → HTTP history** filtrelerinde **Show only in-scope items** seçilerek tarayıcının arka planda yaptığı alakasız istekler (Google, reklam, analitik) gizlenir. Böylece yalnızca hedefin trafiği kalır.

> [!WARNING]
> Kapsam aynı zamanda **yasal sınırdır**. Bir bug bounty programının ya da sızma testi sözleşmesinin izin verdiği alan adları dışına çıkmamak için kapsam baştan doğru girilmelidir. Programların kapsamı genellikle `security.txt` içindeki `Policy` adresinde yazar: [Web Bilgi Toplama - Meta Dosyalar](../Web_Uygulamalar%C4%B1nda_Bilgi_Toplama/06_Meta_Dosyalar.md)

## 4. Issue Definitions (Sorun Tanımları)
Burp Suite'in bilgi havuzundaki **potansiyel güvenlik açıklarının listesi** ve ayrıntıları bu sekmededir. Listeden seçilen herhangi bir açığın **tanımına**, **referans kaynaklarına** ve **risk durumuna** buradan ulaşılabilir.

> [!TIP]
> Issue definitions, Scanner olmayan Community sürümünde de açıktır; bir zafiyet türünü hızlıca okumak ve rapor yazarken tanım/öneri metni almak için kullanışlıdır.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 3](03_Dashboard.md) · ➡️ [Bölüm 5](05_Proxy.md)
