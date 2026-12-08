---
title: "Bulut Mimarisi"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - Bulut Mimarisi
  - Cloud Architecture
  - Bulut Bilişim
tags:
  - siber-guvenlik
  - web
  - bulut
  - iaas
  - paas
  - saas
  - docker
  - kubernetes
  - mikroservis
  - devops
  - ci-cd
---

# Bulut Mimarisi

> ◀ [Güvenlik ve Performans](09_G%C3%BCvenlik_ve_Performans.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md)

## 📌 Bulut Mimarisi Nedir?
**Bulut mimarisi**, veri **depolama**, **işleme** ve **yönetimi** için **internet üzerinden erişilebilen** kaynakları ve hizmetleri kapsayan, **dağıtık bilgi işlem** teknolojilerinin genel yapısıdır.

- İşletmelerin ve bireylerin veri erişimini, uygulama barındırmayı ve IT kaynaklarını **esnek**, **ölçeklenebilir** ve **maliyet etkin** şekilde kullanmasını sağlar.
- **Dijital dönüşümün itici gücü** olarak kabul edilir; işletmeleri **fiziksel altyapı yatırımlarının** kısıtlamalarından kurtarmıştır.

### 🗓️ Tarihçe
- **1960'lar:** Bulut bilişim **kavramı** ortaya çıktı.
- **2000'lerin başı:** İnternet teknolojilerinin gelişmesiyle **gerçek potansiyeli** anlaşıldı.
- **2006:** **Amazon Web Services (AWS)**, **Elastic Compute Cloud (EC2)** servisini başlattı → bulut hizmetlerinde **devrim**.
- **Sonrasında:** **Google Cloud** ve **Microsoft Azure** gibi büyük oyuncular piyasaya girdi.

```mermaid
timeline
    1960'lar : Bulut bilişim kavramı
    2000'lerin başı : İnternetle birlikte potansiyelin anlaşılması
    2006 : AWS EC2
    Sonrası : Google Cloud, Microsoft Azure
```

### ✨ Sağladıkları
Karmaşık bilgi işlem kaynaklarının yönetimini **basitleştirir**:

| Özellik | Sonucu |
|---|---|
| Kaynakların **otomatik dağıtımı** | Hızlı kurulum |
| **Yük dengeleme** | Yükün sunuculara yayılması ([[09_Güvenlik_ve_Performans\|Load Balancer]]) |
| **Otomatik ölçeklendirme** (auto-scaling) | Trafiğe göre kaynak ekleme/çıkarma |
| **Hata toleransı** | Yüksek kullanılabilirlik ve güvenilirlik |
| **Güvenlik, yedekleme, felaket kurtarma** hizmetleri | Veri güvenliği ve süreklilik |

> [!NOTE]
> **Paylaşılan sorumluluk modeli**
> Kaynak metin, sağlayıcıların veri güvenliğini ve sürekliliği "garanti ettiğini" söylüyor; gerçekte bulut güvenliği **paylaşılan sorumluluk (shared responsibility)** modeline dayanır. Sağlayıcı **bulutun güvenliğinden** (fiziksel veri merkezi, donanım, sanallaştırma) sorumludur; müşteri ise **buluttaki güvenlikten** (yapılandırma, erişim yetkileri, veriler, uygulama) sorumludur. Bulut ihlallerinin büyük kısmı müşteri tarafındaki **yanlış yapılandırmalardan** kaynaklanır.

---

## 🧱 Bulut Hizmet Modelleri

### 🏗️ IaaS (Infrastructure as a Service)
**Sanal sunucular, ağ, depolama** gibi **temel bilgi işlem kaynaklarının** internet üzerinden sunulduğu modeldir.
- Kullanıcı **fiziksel donanımı yönetmekten** kurtulur.
- Kaynakları **ihtiyaç duydukça** kolayca ölçekler.

**Örnekler:** AWS EC2, Microsoft Azure Virtual Machines, Google Compute Engine

### 🧰 PaaS (Platform as a Service)
Geliştiricilere uygulamalarını **geliştirmek, test etmek ve dağıtmak** için gereken **platform ve araçları** sunar.
- Yazılım geliştirmeyi **hızlandırır**.
- **Altyapı yönetimi** karmaşıklığını ortadan kaldırır.

**Örnekler:** Heroku, Google App Engine, Azure App Services

### 📦 SaaS (Software as a Service)
İnternet üzerinden erişilebilen, **tamamen işlevsel yazılım uygulamaları** sunar.
- Kullanıcı yazılımı **barındırmak veya yönetmek zorunda kalmadan** kullanır.

**Örnekler:** Google Workspace, Salesforce, Microsoft Office 365

> [!NOTE]
> Microsoft Office 365'in adı artık **Microsoft 365**.

### ⚖️ Karşılaştırma: Kim Neyi Yönetir?

| Katman | Şirket içi (on-prem) | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Uygulama | 👤 Müşteri | 👤 Müşteri | 👤 Müşteri | ☁️ Sağlayıcı |
| Veri | 👤 Müşteri | 👤 Müşteri | 👤 Müşteri | 👤 Müşteri* |
| Çalışma zamanı / middleware | 👤 Müşteri | 👤 Müşteri | ☁️ Sağlayıcı | ☁️ Sağlayıcı |
| İşletim sistemi | 👤 Müşteri | 👤 Müşteri | ☁️ Sağlayıcı | ☁️ Sağlayıcı |
| Sanallaştırma | 👤 Müşteri | ☁️ Sağlayıcı | ☁️ Sağlayıcı | ☁️ Sağlayıcı |
| Sunucu, depolama, ağ | 👤 Müşteri | ☁️ Sağlayıcı | ☁️ Sağlayıcı | ☁️ Sağlayıcı |

\* SaaS'ta bile verinin kendisi, kullanıcı hesapları ve erişim yetkileri müşterinin sorumluluğundadır.

> [!TIP]
> **Pizza benzetmesi**
> - **On-prem:** Evde sıfırdan pizza yapmak
> - **IaaS:** Malzemeleri hazır alıp kendi fırınında pişirmek
> - **PaaS:** Pizzayı sipariş edip evde masada yemek
> - **SaaS:** Restoranda yemek

---

## 🌐 Bulut Mimarisi Modelleri (Dağıtım Modelleri)

| Model | Tanım | Ne zaman tercih edilir? |
|---|---|---|
| **Kamu bulutu (public cloud)** | İnternet üzerinden erişilebilen bulut kaynakları; kaynaklar **birden fazla kiracı** (multi-tenant) arasında **paylaşılır** | Esneklik ve maliyet öncelikli olduğunda |
| **Özel bulut (private cloud)** | Bir kuruluşun **yalnızca kendi kullanımı** için ayrılmış kaynaklar | **Güvenlik** ve **uyumluluk** (regülasyon) gereksinimleri olduğunda |
| **Hibrit bulut (hybrid cloud)** | Kamu + özel bulutun **birleşimi**; veri ve uygulamalar ihtiyaca göre aralarında **taşınabilir** | Hassas veri özelde, ölçeklenmesi gereken iş kamuda tutulacaksa |

```mermaid
flowchart LR
    subgraph PUB["☁️ Kamu Bulutu"]
        A1["Kiracı A"]
        A2["Kiracı B"]
        A3["Kiracı C"]
    end
    subgraph PRV["🔒 Özel Bulut"]
        B1["Yalnızca<br/>Kuruluş X"]
    end
    PRV <-- "Hibrit bağlantı" --> PUB
```

---

## 🚢 Bulutun Web ile Bağlantısı ve Modern Teknolojiler
Bulut bilişim, web teknolojilerinin gelişiminde ve dağıtımında **önemli bir dönüm noktasıdır**. **Docker**, **Kubernetes** ve **mikroservisler**, bulutun esneklik ve ölçeklenebilirliğinden yararlanarak uygulama geliştirme ve dağıtım süreçlerini **kökten değiştirmiştir**.

### 🐳 Docker
Uygulamaları ve **bağımlılıklarını** hafif, taşınabilir, **kendine yeterli konteynerler** içinde paketlemek için kullanılan bir platformdur.

- Konteynerler Linux veya Windows makinelerde çalışabilir → geliştirmeden dağıtıma süreçler **standartlaşır** ("benim makinemde çalışıyordu" sorunu biter).
- Uygulamalar **bir ya da birden fazla** konteynerde çalışır.
- Her konteyner şunları içerir: **kod**, **çalışma zamanı (runtime)**, **sistem araçları**, **kütüphaneler**.
- Konteynerler **işletim sistemi çekirdeğini (kernel) paylaşır** ama birbirlerinden **izole**dir → kaynak kullanımı optimize olur.

| | Sanal Makine (VM) | Konteyner |
|---|---|---|
| İçerik | Tam bir işletim sistemi (kendi çekirdeği) | Yalnızca uygulama + bağımlılıkları |
| Çekirdek | Her VM'in **kendi** çekirdeği | Ana makinenin çekirdeği **paylaşılır** |
| Boyut / açılış | GB'lar, dakikalar | MB'lar, saniyeler |
| İzolasyon | Daha **güçlü** (hypervisor) | Daha **hafif** (namespaces, cgroups) |

> [!NOTE]
> **İki küçük düzeltme**
> - Konteynerler çekirdeği paylaştığı için **Linux konteynerleri Linux çekirdeği ister**; Windows'ta WSL2 veya bir sanal makine üzerinden çalışır. Windows konteynerleri ise yalnızca Windows'ta çalışır.
> - Kaynak metin konteynerlerin "güvenliği artırdığını" söylüyor; izolasyon gerçekten bir katman ekler, ancak çekirdek paylaşıldığı için izolasyon **VM'lerden zayıftır**.

**Kullanım alanları:**
- Uygulama izolasyonu ve **mikroservis** mimarileri
- **DevOps** ve **CI/CD** süreçleri
- Çoklu platform ve bulut üzerinde **tutarlı** dağıtım

```dockerfile
# Örnek: Bölüm 5'teki Fiber uygulaması için basit bir Dockerfile
FROM golang:1.22-alpine
WORKDIR /app
COPY . .
RUN go build -o server .
EXPOSE 3000
CMD ["./server"]
```

```bash
docker build -t fiber-app .
docker run -d -p 3000:3000 fiber-app
```

> [!WARNING]
> **Pentest notu: Docker**
> - **Container escape:** `--privileged` ile çalışan konteynerler veya içeri bağlanmış `/var/run/docker.sock` ile ana makineye kaçılabilir.
> - **`docker` grubu = root:** Bir kullanıcının `docker` grubunda olması, `docker run -v /:/mnt ...` ile ana makinenin tamamına erişim demektir. Bkz. [[00_Yetki_Yükseltme|Yetki Yükseltme]].
> - **Açık Docker API:** TCP **2375** (şifresiz) portunda açık Docker daemon'u uzaktan konteyner çalıştırmaya izin verir.
> - Ayrıntılar: [[12_Konteynerler_Docker_ve_LXC|Linux: Konteynerler, Docker ve LXC]].

### ☸️ Kubernetes
Konteynerize uygulamaların **otomatik dağıtımı, ölçeklendirilmesi ve yönetimi** için kullanılan **açık kaynaklı** bir sistemdir (**konteyner orkestrasyonu**).

- Docker konteynerlerinin yanında **diğer konteyner teknolojilerini** de destekler.
- Dağıtımları **otomatikleştirir**; **yüksek kullanılabilirlik**, **ölçeklenebilirlik** ve **kaynak optimizasyonu** sağlar.
- Bir ya da birden fazla **çalışma düğümünden (node)** oluşan bir **kümeyi (cluster)** yönetir.
  - Her **node**, uygulama konteynerlerinin çalıştığı bir **makinedir**.
  - Kubernetes uygulamaları node'lar arasında **otomatik dağıtır**, **ölçeklendirir** ve gerektiğinde **yeniden başlatır**.

```mermaid
flowchart TB
    CP["🧠 Control Plane<br/>(API Server, Scheduler...)"]
    CP --> N1
    CP --> N2
    subgraph N1["🖥️ Node 1"]
        P1["📦 Pod"]
        P2["📦 Pod"]
    end
    subgraph N2["🖥️ Node 2"]
        P3["📦 Pod"]
        P4["📦 Pod"]
    end
```

| Terim | Anlamı |
|---|---|
| **Cluster** | Kubernetes'in yönettiği makinelerin bütünü |
| **Node** | Konteynerlerin çalıştığı makine (fiziksel/sanal) |
| **Pod** | Kubernetes'in en küçük dağıtım birimi; bir veya birden fazla konteyner |
| **Control Plane** | Kümeyi yöneten beyin (API sunucusu, zamanlayıcı vb.) |

**Kullanım alanları:**
- **Mikroservis** tabanlı uygulama dağıtımı ve yönetimi
- **Otomatik ölçeklendirme** ve **yük dengeleme**
- **Kendi kendine iyileşme (self-healing)** ile uygulama sürekliliği → çöken konteyner otomatik yeniden başlatılır

> [!NOTE]
> Kubernetes 1.24'ten itibaren Docker Engine'i doğrudan çalışma zamanı olarak kullanmıyor (dockershim kaldırıldı); bunun yerine **containerd** veya **CRI-O** kullanılır. Docker ile oluşturulan imajlar ise aynen çalışmaya devam eder.

> [!WARNING]
> **Pentest notu: Kubernetes**
> Kimlik doğrulamasız açık **API sunucusu (6443)** veya **kubelet (10250)** küme üzerinde komut çalıştırmaya; bir pod içinden ele geçirilen **service account token**'ı (`/var/run/secrets/kubernetes.io/serviceaccount/token`) ise kümede yetki yükseltmeye yol açabilir.

### 🧩 Mikroservisler
Bir uygulamanın **küçük, bağımsız hizmetlerden** oluşacak şekilde tasarlanmasıdır.

- Her mikroservis **belirli bir işlevi** gerçekleştirir.
- Servisler genellikle **[[06_Application_Programming_Interface_API|API]]'ler** üzerinden iletişim kurar.
- Her mikroservis **kendi veri tabanını**, **bağımlılıklarını** ve **kaynaklarını** yönetir.
- Sonuç: Servisler **bağımsız olarak** geliştirilir, test edilir, dağıtılır ve **ölçeklendirilir**.

| | Monolitik | Mikroservis |
|---|---|---|
| Yapı | Tek büyük uygulama | Küçük, bağımsız servisler |
| Dağıtım | Tüm uygulama birlikte | Her servis ayrı |
| Ölçekleme | Tüm uygulama birlikte | Sadece yük alan servis |
| Hata etkisi | Bir hata tüm uygulamayı düşürebilir | Hata ilgili servisle sınırlı kalabilir |
| Veri tabanı | Ortak | Servis başına ayrı |

```mermaid
flowchart LR
    U["👤 Kullanıcı"] --> GW["🚪 API Gateway"]
    GW --> S1["👤 Kullanıcı<br/>Servisi"] --> D1[("DB")]
    GW --> S2["🛒 Sipariş<br/>Servisi"] --> D2[("DB")]
    GW --> S3["💳 Ödeme<br/>Servisi"] --> D3[("DB")]
    S2 -. "API" .-> S3
```

**Kullanım alanları:**
- **Büyük ve karmaşık** uygulamaların geliştirilmesi ve yönetimi
- **Bağımsız ekipler** tarafından geliştirilip dağıtılabilen bileşenler
- **Bulut tabanlı** dağıtımlar

> Bu teknolojiler (Docker, Kubernetes, mikroservisler) modern web ve bulut altyapılarının **temel taşlarıdır**; gelişmiş **otomasyon**, **ölçeklenebilirlik** ve **hizmet yönetimi** sağlar.

---

## 🔁 DevOps ve CI/CD

### 🤝 DevOps
**Yazılım geliştirme (Dev)** ve **IT operasyonları (Ops)** arasındaki **işbirliğini** artırmayı ve yazılımın **daha hızlı ve güvenilir** geliştirilip dağıtılmasını hedefleyen bir **kültür ve pratikler bütünüdür**.

- **Temel amaç:** Geliştirme ve operasyon ekipleri arasındaki **bariyerleri kaldırmak** → hızlı ürün geliştirme + operasyonel verimlilik.
- **Yararlandığı teknolojiler:** Otomasyon, **CI**, **CD**, mikroservisler, bulut bilişim.
- Kod, **otomatikleştirilmiş iş akışlarıyla** hızlı ve güvenilir şekilde üretime taşınır.
- Ekipler **altyapıyı kod olarak (Infrastructure as Code, IaC)** yönetir; **sürekli geri bildirimle** kaliteyi artırır.

**Kullanım alanları:**
- Sürekli yazılım geliştirme ve dağıtım
- Otomatikleştirilmiş test ve dağıtım
- Hızlı geri bildirim döngüleri ve sürekli iyileştirme

```mermaid
flowchart LR
    P["Plan"] --> C["Code"] --> B["Build"] --> T["Test"] --> R["Release"] --> D["Deploy"] --> O["Operate"] --> M["Monitor"] --> P
```

### ⚙️ Sürekli Entegrasyon ve Sürekli Dağıtım (CI/CD)

| | Tanım | Amaç |
|---|---|---|
| **CI** (Continuous Integration) | Geliştiricilerin kodlarını **düzenli aralıklarla merkezi bir repoya** birleştirmesi; her birleştirmede kod **otomatik test edilir** | Hataların **erken tespiti** ve kolay düzeltilmesi |
| **CD** (Continuous Deployment) | Testlerden geçen her değişikliğin **otomatik olarak üretime** dağıtılması | **Manuel müdahaleyi** en aza indirmek |

> [!NOTE]
> **CD'nin iki anlamı**
> - **Continuous Delivery (Sürekli Teslimat):** Kod her an üretime çıkmaya **hazırdır**, ama son adım **manuel onayla** yapılır.
> - **Continuous Deployment (Sürekli Dağıtım):** Testi geçen kod **otomatik** olarak üretime çıkar (kaynak metindeki tanım bu).

**CI/CD pipeline'ı**, kodun geliştirilmesinden test edilmesine, **konteynerizasyona** ve üretim ortamına dağıtılmasına kadar olan süreci kapsar:

```mermaid
flowchart LR
    G["👨‍💻 git push"] --> CI1["🔨 Build"]
    CI1 --> CI2["🧪 Otomatik testler"]
    CI2 --> CI3["🐳 Docker imajı oluştur"]
    CI3 --> CD1["📦 Registry'ye gönder"]
    CD1 --> CD2["☸️ Kubernetes'e dağıt"]
    CD2 --> PROD["🚀 Üretim"]
    subgraph "CI"
        CI1
        CI2
        CI3
    end
    subgraph "CD"
        CD1
        CD2
    end
```

**Faydaları:** Ekipler daha **hızlı, esnek ve verimli** çalışır; **kod kalitesi artar**; yazılımın müşteriye **sunulma süresi kısalır**. Günümüzün rekabetçi ortamında işletmelerin başarısı için kritiktir.

**Kullanım alanları:**
- **Agile** yazılım geliştirme süreçleri
- **Mikroservis** tabanlı mimariler
- **Bulut tabanlı** dağıtımlar

**Yaygın araçlar:** GitHub Actions, GitLab CI/CD, Jenkins, Argo CD

> [!WARNING]
> **Pentest notu: CI/CD**
> Pipeline'lar üretime erişebildiği için yüksek değerli hedeflerdir: repolara gömülmüş **gizli anahtarlar (secret)**, açık **Jenkins** panelleri (Script Console ile komut çalıştırma), dışarıdan gelen pull request'lerle pipeline'da kod çalıştırma (**poisoned pipeline execution**) sık görülen risklerdir.

---

## ☁️ Genel Bulut Güvenliği Notu

> [!WARNING]
> **Pentest notu: Bulut**
> - **SSRF → metadata servisi:** Bulut sunucularında `http://169.254.169.254/` adresindeki metadata servisi, SSRF zafiyetiyle okunursa **geçici erişim anahtarları** sızabilir (AWS'de IMDSv2 bu riski azaltır).
> - **Herkese açık depolama:** Yanlış yapılandırılmış **S3 bucket** / Azure Blob / GCS'de hassas dosyalar herkese açık kalabilir.
> - **Aşırı yetkili IAM rolleri** ve kodda unutulmuş **erişim anahtarları** (`AKIA...`).
>
> Hepsi [[#Bulut Mimarisi Nedir?|paylaşılan sorumluluk modelinde]] **müşterinin** tarafındaki hatalardır.
