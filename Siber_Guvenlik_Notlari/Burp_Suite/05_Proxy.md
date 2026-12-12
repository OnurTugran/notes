---
title: "Bölüm 5 - Proxy"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Proxy
  - Intercept
  - HTTP History
  - Burp CA Sertifikası
  - FoxyProxy
tags:
  - siber-guvenlik
  - web
  - burp-suite
  - proxy
---

# Bölüm 5 - Proxy

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Proxy Nedir?
**Proxy**, ağ trafiğini **izlemek, analiz etmek ve düzenlemek** için kullanılan bir araçtır. Burp'ün Proxy aracı, **HTTP ve HTTPS** üzerinden yapılan istek ve yanıtları yakalama, inceleme ve düzenleme yeteneğine sahiptir. Güvenlik açıklarının tespitinde yaygın olarak tercih edilir.

Proxy kavramı genel olarak, ağdaki bilgisayarlar arasındaki iletişime **aracılık eden bir sunucu** olarak tanımlanır. Kullanıcıların internete veya ağdaki diğer kaynaklara erişirken:
- gizliliğini korumak,
- güvenliği artırmak,
- erişim kontrolü sağlamak,
- ağ trafiğini düzenlemek

amacını taşır. Proxyler kullanıcıların gerçek IP adreslerini gizleyerek ve trafiği filtreleyerek güvenlik tehditlerine karşı koruma sunar; içerik filtreleme, erişim kısıtlama ve hız iyileştirmesi gibi ek işlevleri de olabilir.

```mermaid
flowchart LR
    T["Tarayıcı"] -->|"istek"| B["Burp Proxy<br/>127.0.0.1:8080"]
    B -->|"Intercept on: dur, incele, değiştir"| B
    B -->|"Forward"| S["Sunucu"]
    S -->|"yanıt"| B
    B -->|"yanıt"| T
```

> [!NOTE]
> Burp bir **araya giren (intercepting) proxy**'dir: Tarayıcı ile sunucunun arasına kendi isteğinle girer ve trafiği değiştirmene izin verir. Bu, saldırganların yaptığı **ortadaki adam (MITM)** tekniğinin, kendi trafiğin üzerinde yapılan kontrollü halidir.

## 2. Intercept (Durdurma)
**Intercept on/off** özelliği, trafiği **gerçek zamanlı durdurma** ve ayrıntılı inceleme imkânı sunar.

| Mod | Davranış |
|---|---|
| **Intercept is on** | Proxy'den geçen tüm HTTP/HTTPS trafiği **durdurulur**; sen Forward diyene kadar istek sunucuya gitmez |
| **Intercept is off** | Trafik **kesintisiz** akar (yine de HTTP history'ye kaydedilir) |

Durdurulan isteğin üzerinde boş bir noktaya **sağ tıklanınca**, isteği diğer Burp araçlarına gönderme, adresi kopyalama ya da tarayıcıda açma gibi işlemlerin bulunduğu menü açılır.

### 2.1 Intercept İçindeki Ek Fonksiyonlar

| Buton | İşlevi |
|---|---|
| **Forward** | Seçilen isteği veya yanıtı hedefe **iletir** |
| **Drop** | Seçilen isteği veya yanıtı **yok sayar** (sunucuya hiç gitmez) |
| **On/Off Action** | Intercept'in otomatik açılmasını veya kapanmasını sağlar |
| **Open Browser** | Sertifika ve proxy ayarına gerek kalmadan, Burp için hazırlanmış **Chromium** tabanlı tarayıcıyı açar |

> [!TIP]
> Intercept açıkken tarayıcı "donmuş" gibi görünür; çünkü istek senin Forward demeni bekliyordur. Sadece trafiği kaydetmek istiyorsan Intercept'i **kapalı** tut ve **HTTP history**'den incele. Intercept'i yalnızca bir isteği gönderilmeden önce değiştirmen gerektiğinde aç (ör. `SubscriptionType=free` çerezini `premium` yapmak).

## 3. HTTP History (HTTP Geçmişi)
**HTTP history**, Proxy'den geçen tüm HTTP ve HTTPS istek ve yanıtlarını **zaman damgası, URL, HTTP metodu ve durum kodu** gibi ayrıntılarla listeler. Yapılan işlemlerin ayrıntılı kaydını tutar ve **geriye dönük analiz** yapılmasını sağlar.

Listeden seçilen isteğin ayrıntıları alt kısımda **Request** ve **Response** olarak gösterilir. Bir isteğe sağ tıklanınca istek üzerinde yapılabilecek işlemlerin menüsü açılır.

> [!TIP]
> Listenin üstündeki **filtre çubuğuyla** resimleri/CSS'i gizleyebilir, yalnızca kapsam içindeki istekleri gösterebilir ([Bölüm 4 - Scope](04_Target.md)) ya da istek/yanıt içinde metin arayabilirsin.

## 4. WebSockets History (Web Soketlerin Geçmişi)
**WebSockets history**, web soketleri üzerinden iletilen verilerin izlenmesini ve kaydedilmesini sağlar.

**Web soket**, tarayıcı ile sunucu arasında **çift yönlü, gerçek zamanlı** iletişim sağlayan bir protokoldür. İstemci ve sunucu arasında **sürekli açık** bir bağlantı üzerinden veri alışverişi yapar. Anlık mesajlaşma, canlı bildirimler ve çevrimiçi oyunlar gibi uygulamalarda kullanılır.

> [!NOTE]
> WebSocket'in REST ve GraphQL ile karşılaştırması: [Application Programming Interface (API)](../Modern_Web_Nas%C4%B1l_%C3%87al%C4%B1%C5%9F%C4%B1r/06_Application_Programming_Interface_API.md)

## 5. Proxy Settings (Proxy Ayarları)
Proxy ayarları; dinlenen portların yönetimi, SSL sertifikaları ve otomatik tarayıcı yapılandırması gibi gelişmiş özelliklere erişim sağlar.

| Ayar | Açıklama |
|---|---|
| **Proxy Listeners** | Burp'ün hangi **IP adresleri ve portlar** üzerinden trafiği dinleyeceğini belirler. Birden fazla dinleyici eklenebilir ve her biri ayrı yapılandırılabilir. Port veya adres **Edit** ile düzenlenir, **Add** ile yeni dinleme noktası oluşturulur |
| **Request Interception Rules** | Hangi **isteklerin** durdurulup inceleneceğini belirler; özel filtreler ve koşullar tanımlanabilir |
| **Response Interception Rules** | Sunucudan gelen **yanıtların** hangilerinin durdurulacağını belirler |

**Kural örnekleri:**
- **İstek kuralı:** Yakalanacak isteklerin içinde **eşleşmemesi gereken dosya uzantıları** belirtilir (ör. `gif`, `jpg`, `png`, `css`, `js`, `ico`). Bu uzantılarla eşleşen istekler yakalanmaz; böylece gereksiz trafik görünmez.
- **Yanıt kuralı:** Yakalanacak yanıtların **eşleşmemesi gereken HTTP durum kodu** belirtilir (ör. `304 Not Modified`).

> [!NOTE]
> Yeni Burp sürümlerinde bu ayarlar **Proxy → Proxy settings** butonundan (ya da **Settings → Tools → Proxy**) açılır. Kaynak metinde geçen eski **Proxy → Options** sekmesi artık yok; içeriği aynı yere taşındı.

## 6. Harici Tarayıcı Kullanımı ve Sertifika Yönetimi
Burp'ün sertifika ve proxy ayarları hazır gelen kendi tarayıcısı (**Open Browser**) kullanılmak istenmediğinde **harici bir tarayıcı** (Firefox, Chrome) tercih edilebilir.

> [!NOTE]
> Burp'ün kendi tarayıcısı kullanılacaksa bu başlıktaki adımlara **gerek yoktur**.

Burp Suite, harici bir tarayıcıya sertifika yüklemeyi ve Burp'e bağlamayı destekler. Böylece tarayıcının **SSL/TLS trafiği** Burp tarafından yakalanıp incelenebilir. HTTPS kullanan bir uygulamanın trafiği yakalanmak isteniyorsa **sertifika yüklenmesi gerekir**.

```mermaid
flowchart LR
    T["Tarayıcı<br/>(Burp CA'ya güvenir)"] <-->|"TLS: Burp'ün ürettiği sertifika"| B["Burp"]
    B <-->|"TLS: sitenin gerçek sertifikası"| S["Sunucu"]
```

> [!TIP]
> **Neden sertifika gerekiyor?** HTTPS trafiği şifrelidir. Burp her site için **kendi sertifikasını üretip** tarayıcıyla bağlantıyı onunla kurar, sunucuyla da ayrı bir bağlantı açar. Tarayıcının bu sahte sertifikalara güvenmesi için Burp'ün **kök sertifikasının (CA)** tarayıcıya güvenilir olarak yüklenmesi gerekir; aksi halde her sitede "bağlantınız gizli değil" uyarısı çıkar.

### 6.1 Burp Proxy Dinleyicisinin Ayarlanması
Proxy ayarlarında **Proxy Listeners** bölümünde **Add** ile yeni bir dinleme portu eklenir. Varsayılan olarak **`127.0.0.1:8080`** kullanılır. **Running** işaretlenerek proxy sunucusu aktifleştirilir.

### 6.2 Tarayıcıya Proxy Ayarlarının Yapılması
**Elle:** Tarayıcının ayarlarında ağ/proxy bölümü bulunur, **Manuel proxy yapılandırması** seçilir; **HTTP Proxy** alanına `127.0.0.1`, **Port** alanına `8080` girilir. Bundan sonra tarayıcının tüm trafiği Burp üzerinden geçer.

**FoxyProxy ile:** **FoxyProxy**, proxy ayarlarını kolayca yönetmeyi sağlayan bir tarayıcı eklentisidir. Eklenti mağazasından kurulur, simgesine tıklanıp **Options** menüsüne girilir. Yeni bir proxy profili oluşturulup Burp'ün dinleme ayarlarına uygun olarak `127.0.0.1` ve `8080` girilir. Bu profil aktifken tarayıcı trafiği Burp üzerinden yönlendirilir.

> [!TIP]
> FoxyProxy'nin asıl faydası, tek tıkla Burp ↔ doğrudan bağlantı arasında geçiş yapabilmektir. Burp kapalıyken tarayıcı proxy'ye ayarlı kalırsa hiçbir site açılmaz; bu durumda FoxyProxy'yi kapatmak yeterlidir.

### 6.3 Burp Sertifikasının İndirilmesi
İki yol vardır:
1. **Burp içinden:** Proxy ayarlarında **Import / export CA certificate** seçilir, **DER** formatında **Export** ile dosya bilgisayara kaydedilir.
2. **Tarayıcıdan:** Tarayıcı Burp'e bağlıyken `http://burp` adresi açılır; sağ üstteki **CA Certificate** butonuyla `.der` uzantılı sertifika indirilir.

### 6.4 Tarayıcıya Sertifika Yükleme
Adımlar tarayıcıya göre değişir:

| Tarayıcı | Yol |
|---|---|
| **Chrome / Edge** (Windows) | Ayarlar → Gizlilik ve Güvenlik → Sertifikaları Yönet → **Güvenilir Kök Sertifika Yetkilileri** → İçe Aktar → Burp sertifikası |
| **Firefox** (Kali'de varsayılan) | Ayarlar → Gizlilik ve Güvenlik → Sertifikalar → **Sertifikaları Görüntüle** → **Yetkililer** (Authorities) → İçe Aktar → Burp sertifikası → **"Bu CA'ya web sitelerini tanımlamak için güven"** kutusunu işaretle |

> [!WARNING]
> Burp'ün kök sertifikasına güvenen bir tarayıcı, o sertifikayla imzalanmış **her** bağlantıya güvenir. Bu sertifikayı yalnızca **test için kullandığın tarayıcıya / profile** yükle, günlük kullandığın tarayıcıya yükleme; işin bitince kaldır. Burp'ün her kurulumu kendi benzersiz CA'sını üretir, bu dosyayı başkasıyla paylaşma.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 4](04_Target.md) · ➡️ [Bölüm 6](06_Intruder.md)
