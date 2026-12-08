---
title: "Veri Tabanı Sunucusu"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - Veri Tabanı Sunucusu
  - Database Server
  - SQL ve NoSQL
tags:
  - siber-guvenlik
  - web
  - veritabani
  - sql
  - nosql
  - dbms
  - mysql
  - postgresql
  - mongodb
  - redis
---

# Veri Tabanı Sunucusu

> ◀ [Application Programming Interface (API)](06_Application_Programming_Interface_API.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Web Sunucusu](08_Web_Sunucusu.md) ▶

## 📌 Veri Tabanı Sunucusu Nedir?
**Veri tabanı sunucusu**, **veri tabanı yönetim sistemlerini (DBMS)** barındıran ve kullanıcılara/uygulamalara şu hizmetleri sağlayan sunucudur:

- Veri **depolama**
- Veri **sorgulama**
- Veri **güncelleme**
- Veri **yönetimi**

Web uygulamalarından büyük kurumsal sistemlere kadar geniş bir yelpazede kullanılır.

```mermaid
flowchart LR
    U["👤 Kullanıcı"] --> W["🖥️ Web / Uygulama Sunucusu<br/>(backend)"]
    W -- "SQL / NoSQL sorgusu<br/>(ör. TCP 3306, 5432, 27017)" --> D[("🗄️ Veri Tabanı Sunucusu<br/>DBMS")]
    D -- "Sonuç kümesi" --> W
    W -- "HTML / JSON" --> U
```

### 🗓️ Tarihçe
- Kökeni **1960'lara**, bilgisayar teknolojileri ve veri depolama ihtiyaçlarının hızla geliştiği döneme dayanır.
- **İlk DBMS'ler:** Basit, **düz dosya tabanlı** sistemler.
- **Zamanla:** Daha karmaşık ve ölçeklenebilir sistemler geliştirildi:
  - **İlişkisel veri tabanı yönetim sistemleri (RDBMS)**
  - **NoSQL** veri tabanları

### 🛠️ Veri Tabanı Sunucusu Yönetimi
- **Kapsam:** Performansı optimize etme, **veri bütünlüğünü** koruma, **yedekleme** ve **felaketten kurtarma** (disaster recovery).
- **Kim yapar?** Genellikle **veri tabanı yöneticileri (DBA — Database Administrator)**.

> [!NOTE]
> Kaynak metinde bu başlık "(DMBS)" olarak geçiyor; doğrusu **DBMS** (Database Management System) ve bu kısaltma yönetim *sürecini* değil, veri tabanını yöneten *yazılımı* ifade eder.

### ⚙️ Temel İşlevler
| İşlev | Açıklama |
|---|---|
| **Veri depolama ve iyileştirme** | Verilerin etkili saklanması ve sorguların hızlı işlenmesi için yapılandırılır. |
| **Güvenlik** | **Yetkilendirme**, **kimlik doğrulama** ve **veri şifreleme** ile veri güvenliği. |
| **Yedekleme ve kurtarma** | Veri kaybını önlemek için düzenli yedek alır; gerektiğinde verileri kurtarır. |

---

## 🧭 Popüler Veri Tabanı Sunucuları
Her sunucunun benzersiz özellikleri, kullanım alanına ve proje gereksinimlerine göre seçimi etkiler. **SQL ve NoSQL** arasındaki seçim şunlara bağlıdır:
- Uygulamanın **veri modeli**
- **Ölçeklenebilirlik** ihtiyaçları
- Geliştirme ekibinin **uzmanlığı**

### 🔌 Hızlı Bakış: Varsayılan Portlar

| Veri tabanı | Tür | Varsayılan port | Sorgu dili / arayüz |
|---|---|---|---|
| **MySQL** | SQL (ilişkisel) | **3306** | SQL |
| **PostgreSQL** | SQL (nesne-ilişkisel) | **5432** | SQL |
| **Oracle** | SQL (ilişkisel) | **1521** | SQL (PL/SQL) |
| **Microsoft SQL Server** | SQL (ilişkisel) | **1433** | SQL (T-SQL) |
| **MongoDB** | NoSQL (belge) | **27017** | MongoDB sorgu dili (JSON benzeri) |
| **Cassandra** | NoSQL (sütun) | **9042** (CQL) | CQL |
| **Redis** | NoSQL (anahtar-değer) | **6379** | Redis komutları |
| **Neo4j** | NoSQL (grafik) | — | — |

> [!TIP]
> **Pentest notu**
> Bu portlar Nmap çıktısında görüldüğünde hedefte bir veri tabanı sunucusu çalıştığını gösterir. Veri tabanları normalde yalnızca backend'e açık olmalıdır; **internete açık** bir 3306/6379/27017 ciddi bir bulgudur. Bkz. [[04_Port_Tarama|Nmap: Port Tarama]].

---

## 🧱 SQL (Structured Query Language) Veri Tabanları
Verileri **tablolar** halinde düzenleyen **ilişkisel** bir model kullanır.

- Her tablo, benzer veri türlerini depolayan **sütunlara (alanlara)** bölünür.
- **Tablolar arası ilişkiler**, veri bütünlüğünü ve tutarlılığını sağlar.

**Özellikler:**
- **ACID uyumluluğu:** İşlemlerin güvenilirliğini ve tutarlılığını artırır.
- **Sıkı şema:** Veri tabanı yapısı **önceden tanımlanmalı**, veriler bu yapıya uygun saklanmalıdır.
- **Sorgulama gücü:** SQL dili karmaşık sorgular ve veri analizi için güçlü bir araçtır.

| ACID | Türkçesi | Anlamı |
|---|---|---|
| **A**tomicity | Atomiklik | İşlem ya **tamamen** gerçekleşir ya da **hiç** gerçekleşmez |
| **C**onsistency | Tutarlılık | İşlem veri tabanını bir geçerli durumdan **başka bir geçerli duruma** taşır |
| **I**solation | İzolasyon | Eşzamanlı işlemler birbirini **etkilemez** |
| **D**urability | Dayanıklılık | Onaylanan (commit) işlem, sistem çökse bile **kalıcıdır** |

> [!NOTE]
> Kaynak metinde "C" için **"Tutarsızlık"** yazıyor; doğrusu **Tutarlılık** (Consistency).

**Popüler SQL veri tabanları:** MySQL, PostgreSQL, Oracle, Microsoft SQL Server

### 🐬 MySQL
- **LAMP** (Linux, Apache, MySQL, PHP/Python/Perl) yığınının parçası olarak popülerdir.
- **Replication**, **sharding** ve **yüksek erişilebilirlik** sunar.
- **Port:** `3306`
- **Kullanım alanları:** Web siteleri, forumlar, **CMS** sistemleri (ör. [[00_WordPress_İndeks|WordPress]]), küçük-orta ölçekli uygulamalar.

```sql
SELECT * FROM users WHERE age > 18;
```

### 🐘 PostgreSQL
- **Nesne-ilişkisel** bir DBMS.
- Gelişmiş özellikler: kompleks sorgular, **dış anahtarlar (foreign keys)**, **transactional integrity**, **MVCC** (multiversion concurrency control).
- **Genişletilebilirlik** ve standartlara **uyumluluk** ile bilinir.
- **Port:** `5432`
- **Kullanım alanları:** Finansal işlemler, büyük ölçekli **CRM** ve **ERP** sistemleri, **coğrafi bilgi sistemleri (GIS)**.

```sql
INSERT INTO books (name, author) VALUES ('Animal Farm', 'George Orwell');
```

### 🔴 Oracle
- Kapsamlı özellikleri, yüksek güvenilirlik ve genişletilebilirliğiyle dünya çapında **kurumsal düzeyde** tercih edilen bir RDBMS.
- Büyük ölçekli işletmelerin ve **kritik iş uygulamalarının** performans, güvenilirlik ve güvenlik standartlarını karşılamak üzere tasarlanmıştır.
- **Port:** `1521`
- **Kullanım alanları:** Finansal sistemler, ERP ve CRM, e-ticaret, **veri ambarları** ve büyük veri analizi.

```sql
UPDATE employees SET salary = salary * 1.05 WHERE department_id = 10;
```

### 🪟 Microsoft SQL Server
- Güçlü **analiz araçları**, kapsamlı güvenlik özellikleri ve kullanıcı dostu yönetim araçlarıyla kurumsal düzeyde tercih edilir.
- Özellikle **.NET ekosistemiyle** entegrasyon için tasarlanmıştır.
- **Port:** `1433`
- **Kullanım alanları:** .NET tabanlı uygulamalar, büyük veri depolama, **iş zekası (BI)** ve analiz.

```sql
UPDATE orders SET status = 'delivered' WHERE order_no = 100;
```

> [!WARNING]
> **Bağlantı: SQL Injection**
> Bu sorgulardaki `18`, `10`, `100` gibi değerler kullanıcıdan alınıp sorguya doğrudan eklenirse **SQL Injection** oluşur. Bkz. [[01_SQL_Injection_Temelleri|SQL Injection Temelleri]].

---

## 🍃 NoSQL Veri Tabanları
**İlişkisel olmayan**, **esnek şemalı** veri modelleri sunar. Büyük veri setleri ile **yapılandırılmamış** veya **yarı yapılandırılmış** verilerin depolanması ve yönetimi için daha uygun olabilir.

**Özellikler:**
- **Şema esnekliği:** Veriler önceden tanımlanmış bir şemaya uymak zorunda değildir → geliştirme hızlanır.
- **Ölçeklenebilirlik:** **Yatay** ölçeklenme (başka sunuculara genişleme) ile büyük veri hacimlerini ve yüksek trafiği destekler.
- **Veri modelleri:** Anahtar-değer, belge, grafik, sütun.

| Veri modeli | Örnek | Veriyi nasıl tutar? |
|---|---|---|
| **Belge (document)** | MongoDB | JSON benzeri belgeler |
| **Sütun (column-family)** | Cassandra | Sütun aileleri halinde |
| **Anahtar-değer (key-value)** | Redis | `anahtar → değer` çiftleri |
| **Grafik (graph)** | Neo4j | Düğümler ve aralarındaki ilişkiler |

### 🍃 MongoDB
- **JSON benzeri** belgelerle çalışır.
- **Schemaless** (şemasız) yapısı geliştirmeyi hızlandırır ve esneklik sağlar.
- **Port:** `27017`
- **Kullanım alanları:** Büyük ölçekli veri setleri, **doküman odaklı** depolama gerektiren uygulamalar, gerçek zamanlı analitik.

```javascript
db.users.find({name: "John"});
```

> [!TIP]
> **Pentest notu: NoSQL Injection**
> Sorgular JSON nesnesi olduğu için, kullanıcı girdisi doğrudan sorguya konursa `{"name": {"$ne": null}}` gibi **operatör enjeksiyonları** ile filtreler atlatılabilir (ör. giriş ekranında parola kontrolünü bypass etme).

### 👁️ Cassandra
- **Lineer ölçeklenebilirlik** ve **yüksek erişilebilirlik** sunan **sütun tabanlı** depolama sistemi.
- **Hata toleransı** yüksektir.
- **Port:** `9042` (CQL — Cassandra Query Language)
- **Kullanım alanları:** Büyük ölçekli yazma/okuma, **zaman serisi** verileri, dağıtık sistemler.

```sql
SELECT * FROM user_status WHERE status = 'active';
```

> [!NOTE]
> CQL, SQL'e benzese de aynı değildir: `status` sütunu birincil anahtarın parçası değilse veya üzerinde indeks yoksa bu sorgu `ALLOW FILTERING` olmadan hata verir.

### 🟥 Redis
- **Anahtar-değer (key-value)** tabanlı.
- Verileri **RAM'de** saklayarak yüksek performans sunar; **disk tabanlı** kalıcılık seçeneği de vardır.
- **Port:** `6379`
- **Kullanım alanları:** **Oturum yönetimi**, **önbellekleme**, mesaj kuyrukları, gerçek zamanlı uygulamalar.

```bash
SET session_536fb1022357d8c410 '{ "id":"d32d5b69-03a3-4783-a519-b55bdaea5e88", "name": "John", "role": "admin" }'
```

> [!NOTE]
> Kaynak metinde değer tırnaksız yazılmış; `redis-cli`'de boşluk içeren değerler **tırnak içine** alınmalıdır, aksi halde komut hata verir.

> [!WARNING]
> **Pentest notu**
> Örnekteki gibi oturum verileri (`"role": "admin"`) Redis'te tutulur. Redis varsayılan olarak **kimlik doğrulamasız** kurulabildiği için açık bir 6379 portu; oturumları okuma/değiştirme, hatta dosya yazarak **komut çalıştırma**ya kadar gidebilir. Lab örneği: [[03_Redis|Lab: Redis]].

---

## ⚖️ SQL ve NoSQL Arasındaki Temel Farklar

| Kriter | SQL | NoSQL |
|---|---|---|
| **Veri yapısı** | **Sıkı şema**, tablolar | **Esnek** veri modelleri (belge, anahtar-değer, sütun, grafik) |
| **Ölçeklenebilirlik** | Genellikle **dikey** (sunucuyu güçlendirme) | **Yatay** (sunucu ekleme) kolay |
| **İşlem güvenilirliği** | **ACID**'e sıkı sıkıya bağlı | Genellikle **eventual consistency** (nihai tutarlılık) |
| **Sorgu dili** | Standart SQL | Veri tabanına özgü (MongoDB sorguları, CQL, Redis komutları...) |
| **Örnekler** | MySQL, PostgreSQL, Oracle, MSSQL | MongoDB, Cassandra, Redis, Neo4j |

> [!TIP]
> **Terimler**
> - **Dikey ölçeklenme:** Aynı sunucuya daha fazla CPU/RAM/disk eklemek.
> - **Yatay ölçeklenme:** Yükü birden fazla sunucuya dağıtmak.
> - **Eventual consistency:** Bir güncelleme tüm sunuculara **anında değil ama sonunda** yansır; kısa bir süre farklı sunucular farklı veri gösterebilir.

---

## 🚀 Veri Tabanı Sunucusu Kurulumu ve Kullanımı
- **Kurulum:** Sunucu donanımının veya **bulut hizmetlerinin** yapılandırılması → **DBMS yazılımının** yüklenmesi → başlangıç yapılandırması.
- **Kullanım:** SQL veya NoSQL sorgulama dilleri ile veri **ekleme, güncelleme, silme ve sorgulama**.

---

## 🛠️ Pratik: Keşif ve Bağlantı

```bash
# Veri tabanı portlarını tara ve servis sürümlerini tespit et
nmap -sV -p 1433,1521,3306,5432,6379,9042,27017 <hedef_ip>

# İstemcilerle bağlanma
mysql -h <hedef_ip> -P 3306 -u <kullanici> -p
psql -h <hedef_ip> -p 5432 -U <kullanici> -d <veritabani>
mongosh "mongodb://<hedef_ip>:27017"
redis-cli -h <hedef_ip> -p 6379
cqlsh <hedef_ip> 9042
```

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve lab ortamlarında uygula.
