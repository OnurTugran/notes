---
title: "Bölüm 2 - Kurulum ve Başlarken"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Suite Kurulum
  - Burp Suite Proje Türleri
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 2 - Kurulum ve Başlarken

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Kurulum
Burp Suite'in en güncel sürümünü indirmek için PortSwigger'ın resmi sitesindeki [Burp Suite Sürümleri](https://portswigger.net/burp/releases#community) sayfasına gidilir. İşletim sistemine uygun kurulum dosyası seçilip indirilir ve kurulum yapılır.

**Desteklenen platformlar:**

| Platform | Seçenekler |
|---|---|
| **Windows** | x64, ARM |
| **Linux** | x64, ARM |
| **macOS** | Intel, Apple Silicon |
| **JAR** | Java yüklü her sistemde çalışan platformdan bağımsız sürüm |

> [!NOTE]
> **Kali Linux** kullanıcıları için Burp Suite Community işletim sistemiyle birlikte önceden yüklü gelir. Terminalden `burpsuite` komutuyla ya da uygulama menüsünden başlatılabilir.

> [!TIP]
> Burp'ü her zaman resmi siteden (portswigger.net) indir. "Cracked" Professional sürümleri sık sık zararlı yazılım taşır; ve Burp, tüm trafiğini gördüğün bir araçtır.

## 2. Başlarken
Burp Suite başlatıldığında karşına bir **proje** ve **konfigürasyon** arayüzü çıkar. Bu arayüz, Burp'ün çalışma ortamını ve araçların ayarlarını belirlemek için başlangıç noktasıdır.

```mermaid
flowchart LR
    B["Burp Suite başlat"] --> P["1. Proje türü<br/>Temporary / New / Open"]
    P --> K["2. Konfigürasyon<br/>Burp defaults / dosyadan yükle"]
    K --> S["Start Burp"]
```

### 2.1 Proje Türü Arayüzü
Burp başlatıldığında üç temel proje türünden biri seçilir:

| Proje türü | Açıklama | Ne zaman? |
|---|---|---|
| **Temporary Project** (Geçici Proje) | Diskte iz bırakmadan hızlıca başlar. Tüm veriler **RAM'de** tutulur ve Burp kapatılınca **silinir** | Kısa denemeler, lab soruları |
| **New Project** (Yeni Proje) | Proje adı gibi temel bilgilerin yanında ileri düzey proje ayarlarıyla **sıfırdan** proje başlatır; veriler diske kaydedilir | Uzun süren, devam edilecek testler |
| **Open Existing Project** (Mevcut Projeyi Aç) | Daha önce kaydedilmiş bir proje dosyasını yükleyip **kaldığın yerden** devam etmeni sağlar | Kayıtlı bir teste geri dönmek |

> [!IMPORTANT]
> **Community sürümünde yalnızca Temporary Project kullanılabilir.** New Project ve Open Existing Project (diske kaydedilen `.burp` proje dosyaları) **Professional** özelliğidir. Community'de Burp kapatılınca geçmiş, istekler ve ayarlar kaybolur; önemli istekleri ayrıca kaydetmek gerekir.

### 2.2 Konfigürasyon Arayüzü
Proje türü seçildikten sonra Burp'ün modülleri ve araçları için konfigürasyon seçilir:

| Seçenek | Açıklama |
|---|---|
| **Use Burp Defaults** (Burp Varsayılanlarını Kullan) | Burp'ün varsayılan ayarlarıyla başlatır |
| **Load from Configuration File** (Konfigürasyon Dosyasından Yükle) | Özel ayarları içeren bir dosya seçilir ve proje bu ayarlarla başlar. Belirli test gereksinimleri için önceden hazırlanmış konfigürasyonları kullanmak isteyen ileri düzey kullanıcılar için uygundur |

> [!TIP]
> Kendi ayarlarını (proxy portu, kapsam, filtreler vb.) bir kez yapıp **Settings → Save settings** ile `.json` dosyası olarak kaydedebilirsin. Sonraki açılışlarda bu dosyayı **Load from Configuration File** ile yükleyerek her seferinde baştan ayar yapmaktan kurtulursun. Bu özellik Community'de de çalışır.

Seçimden sonra **Start Burp** ile ana pencere açılır.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 1](01_Burp_Suite_Giri%C5%9F.md) · ➡️ [Bölüm 3](03_Dashboard.md)
