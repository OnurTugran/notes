---
title: "Web Sunucusu"
ana-not: "[[00_Modern_Web_İndeks]]"
tarih: 2026-12-08
aliases:
  - Web Sunucusu
  - Web Server
tags:
  - siber-guvenlik
  - web
  - web-sunucusu
  - apache
  - nginx
  - iis
  - tomcat
  - ters-proxy
---

# Web Sunucusu

> ◀ [Veri Tabanı Sunucusu](07_Veri_Taban%C4%B1_Sunucusu.md) · 📚 [İndeks](00_Modern_Web_%C4%B0ndeks.md) · [Güvenlik ve Performans](09_G%C3%BCvenlik_ve_Performans.md) ▶

## 📌 Web Sunucusu Nedir?
**Web sunucusu**, kullanıcıların web tarayıcılarıyla erişebileceği web sayfalarını ve diğer içerikleri **barındıran** ve **dağıtan** bir sunucu türüdür. İnternetin temel taşlarından biridir.

- **Temel işlevi:** **HTTP** üzerinden gelen istekleri işlemek ve şu içeriklerle yanıt vermek:
  - HTML sayfaları
  - Görüntüler
  - Stil dosyaları (CSS)
  - JavaScript dosyaları

### 🗓️ Tarihçe
- **İlk web sunucusu:** **Tim Berners-Lee**, **CERN**, **1990** — World Wide Web projesinin parçası (CERN httpd).
- Başlangıçta yalnızca **basit HTML dokümanları** sunacak şekilde tasarlandı.
- Zamanla **karmaşık web uygulamalarını** ve **dinamik içerikleri** destekleyecek şekilde evrildi.

---

## 🧰 Web Sunucusu Yazılımları
Modern web sunucuları **statik** (değişmeyen) içeriklerin yanında **dinamik** içerikleri de işleyebilir. Bu işlevsellik çeşitli web sunucu yazılımlarıyla sağlanır.

> [!NOTE]
> **Web sunucusu konfigürasyonu**
> Web sunucusu yazılımları genellikle **yapılandırma dosyaları** ile özelleştirilir. Bu dosyalarda şunlar bulunur:
> - Sunucunun **dinleyeceği port**
> - Hangi **dizindeki dosyaların** sunulacağı
> - **Güvenlik** ayarları
> - **Erişim kontrol** kuralları

| Yazılım | Öne çıkan | Platform / ekosistem | Ana yapılandırma dosyası | Varsayılan port |
|---|---|---|---|---|
| **Apache HTTP Server** | Esnek yapılandırma, geniş modül desteği, `.htaccess` | Platformlar arası, açık kaynak | `httpd.conf` / `apache2.conf` | 80 / 443 |
| **Nginx** | Yüksek performans, ters proxy, yük dengeleme | Platformlar arası, açık kaynak | `nginx.conf` | 80 / 443 |
| **Microsoft IIS** | GUI ile yönetim, ASP.NET entegrasyonu | Windows Server | `web.config` / `applicationHost.config` | 80 / 443 |
| **Apache Tomcat** | Java Servlet ve JSP desteği | Java | `server.xml` | 8080 / 8443 |

### 🪶 Apache HTTP Server
**Açık kaynaklı** ve **platformlar arası** çalışabilen bir web sunucusudur. **Esnek yapılandırma** seçenekleri ve **geniş modül desteğiyle** öne çıkar.

**Özellikleri:**
- **Modüler yapı**, dinamik yüklemeyi destekler.
- **`.htaccess`** dosyası ile **dizin bazında** yapılandırma.
- **SSL/TLS** desteği ile güvenli bağlantılar.

**Yapılandırma örneği:** `httpd.conf` dosyasına basit bir **Virtual Host** eklemek.

```apache
<VirtualHost *:80>
    ServerName www.example.com
    DocumentRoot "/www/example"
    <Directory "/www/example">
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

| Satır | Anlamı |
|---|---|
| `<VirtualHost *:80>` | Tüm IP adreslerinde **80 portunu** dinleyen sanal sunucu |
| `ServerName www.example.com` | Bu sanal sunucunun yanıt vereceği **alan adı** (`Host` başlığıyla eşleşir) |
| `DocumentRoot "/www/example"` | Sunulacak dosyaların bulunduğu **kök dizin** |
| `AllowOverride All` | Bu dizindeki **`.htaccess`** dosyalarının tüm ayarları değiştirebilmesine izin verir |
| `Require all granted` | Herkesin erişimine izin verir |

> [!TIP]
> **Virtual Host = bir sunucu, birçok site**
> Aynı IP üzerinde birden fazla site barındırılabilir; sunucu hangi siteyi döneceğine isteğin [[04_Hypertext_Transfer_Protocol_HTTP|`Host` başlığına]] bakarak karar verir. Pentestte bu yüzden **vhost/subdomain taraması** yapılır (ör. `ffuf -H "Host: FUZZ.example.com"`).

> [!WARNING]
> **Pentest notu**
> `AllowOverride All` açıkken dosya yükleme özelliği olan bir uygulamaya **`.htaccess`** yüklenebiliyorsa, örneğin `.jpg` uzantılı dosyaların PHP olarak çalıştırılması sağlanabilir. `Options +Indexes` açıksa da **dizin listeleme** (directory listing) ile dosyalar görünür hale gelir.

### ⚡ Nginx
**Yüksek performanslı** bir web sunucusu, **ters proxy** ve **e-posta proxy'si** olarak çalışır. **Asenkron olay yönetimi** ile çok sayıda **eşzamanlı bağlantıyı** destekler.

**Özellikleri:**
- **Düşük bellek** kullanımı ve **yüksek eşzamanlılık**.
- **Yük dengeleme** ve **ters proxy**.
- **HTTP/2**, **WebSocket** ve **SSL/TLS** desteği.

**Yapılandırma örneği:** Basit bir **ters proxy**.

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

| Satır | Anlamı |
|---|---|
| `listen 80;` | **80 portunu** dinle |
| `server_name example.com;` | `example.com` için gelen istekleri karşıla |
| `location / { ... }` | Kök (`/`) ve altındaki tüm yollar için kurallar |
| `proxy_pass http://localhost:3000;` | İsteği arka plandaki **3000 portunda** çalışan uygulamaya ilet (ör. [[05_Frontend_ve_Backend\|Fiber / Node.js uygulaması]]) |
| `proxy_set_header Host $host;` | Orijinal `Host` başlığını backend'e aktar |
| `proxy_set_header X-Real-IP $remote_addr;` | İstemcinin **gerçek IP adresini** backend'e aktar |

```mermaid
flowchart LR
    C["💻 İstemci"] -- "HTTP :80" --> N["⚡ Nginx<br/>(ters proxy)"]
    N -- "proxy_pass :3000" --> A["⚙️ Uygulama<br/>localhost:3000"]
    A --> N --> C
```

> [!TIP]
> **Ters proxy (reverse proxy) nedir?**
> İstemcinin önünde değil, **sunucuların önünde** duran aracıdır. İstemci yalnızca Nginx'i görür; arkadaki uygulama sunucusu internete doğrudan açılmaz. TLS sonlandırma, önbellekleme ve yük dengeleme genellikle bu katmanda yapılır.

> [!WARNING]
> **Pentest notu**
> - Backend, `X-Real-IP` / `X-Forwarded-For` başlıklarına **körü körüne güveniyorsa**, saldırgan bu başlıkları kendisi göndererek IP tabanlı kısıtlamaları veya rate limiting'i atlatabilir.
> - Nginx'te `location /files { alias /data/; }` gibi **sonda `/` eksik** yapılandırmalar `/files../` ile **path traversal**'a yol açabilir (off-by-slash).

### 🪟 Microsoft IIS (Internet Information Services)
**Windows sunucular** için bir web sunucusu ve bir dizi internet hizmeti sunar. **ASP.NET** uygulamalarıyla derin entegrasyon sağlar.

**Özellikleri:**
- **Grafik kullanıcı arayüzü** ile kolay yönetim.
- Güçlü güvenlik özellikleri ve **kimlik doğrulama** mekanizmaları.
- **ASP.NET**, **Windows Authentication**, **URL Rewrite** gibi modüllerle zenginleştirilmiş.

**Yapılandırma örneği:** IIS genellikle GUI ile yönetilir, ama **komut satırı** veya **PowerShell** ile de yapılandırılabilir. `appcmd` ile site eklemek:

```powershell
appcmd add site /name:example /bindings:http/*:80:example.com /physicalPath:C:\inetpub\example
```

| Parametre | Anlamı |
|---|---|
| `/name:example` | Sitenin adı |
| `/bindings:http/*:80:example.com` | Protokol / IP (`*` = tümü) / port / host adı |
| `/physicalPath:C:\inetpub\example` | Dosyaların bulunduğu dizin (IIS'te varsayılan kök: `C:\inetpub\wwwroot`) |

> [!TIP]
> **Pentest notu**
> Eski IIS sürümlerinde **8.3 kısa dosya adı (tilde `~`) ifşası** ile gizli dosya/dizin adlarının ilk karakterleri tahmin edilebilir. Yanıt başlıklarındaki `Server: Microsoft-IIS/10.0` ve `X-Powered-By: ASP.NET` ise teknolojiyi ele verir.

### 🐱 Apache Tomcat
**Java Servlet**'lerini ve **JSP** sayfalarını destekleyen bir **web konteyneri**dir. Genellikle **Java web uygulamalarını** çalıştırmak için kullanılır.

**Özellikleri:**
- **Hafif** ve **modüler** yapı.
- **Java EE** özelliklerinin bir kısmını destekler.
- Java **Servlet** ve **JSP** teknolojileri için tam destek.

**Yapılandırma örneği:** `server.xml` dosyasında bir **connector**.

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />
```

| Özellik | Anlamı |
|---|---|
| `port="8080"` | Tomcat'in HTTP için dinlediği port |
| `protocol="HTTP/1.1"` | Kullanılan protokol |
| `connectionTimeout="20000"` | Bağlantı zaman aşımı: **20.000 ms = 20 saniye** |
| `redirectPort="8443"` | Güvenli (SSL/TLS) bağlantı gerektiğinde yönlendirilecek port |

> [!NOTE]
> Java EE, 2017'de Eclipse Vakfı'na devredildikten sonra adı **Jakarta EE** oldu; Tomcat 10+ sürümleri Jakarta EE isim alanlarını kullanır.

> [!WARNING]
> **Pentest notu**
> Tomcat'in `/manager/html` paneli **varsayılan / zayıf parolalarla** (`tomcat:tomcat`, `admin:admin`) açık bırakılırsa, saldırgan zararlı bir **WAR** dosyası yükleyerek sunucuda **komut çalıştırabilir**. Metasploit'te `tomcat_mgr_login` ve `tomcat_mgr_upload` modülleri bunun içindir. Bkz. [[03_Auxiliary|Metasploit: Auxiliary]], [[04_Exploits|Metasploit: Exploits]].

### 🧩 Özet
Her web sunucusu farklı ihtiyaçlara ve teknolojilere odaklanır:
- **Apache** ve **Nginx** → statik ve dinamik içerik sunumu için geniş kullanım alanı.
- **IIS** → **.NET** ekosistemiyle yakın entegrasyon.
- **Tomcat** → **Java** tabanlı uygulamalarla yakın entegrasyon.

Bu örnekler temel yapılandırma yaklaşımlarını gösterir; gerçek dünyada çok daha **karmaşık yapılandırmalar** gerekebilir.

---

## 🔄 İstek-Yanıt Döngüsü
1. **İstek:** Kullanıcı tarayıcıya bir URL girer → tarayıcı bu URL için bir **HTTP GET** isteği oluşturup web sunucusuna gönderir.
2. **İşleme:** Web sunucusu isteği alır, **URL'yi analiz eder**; istenen kaynağın HTML, resim, CSS veya JavaScript dosyası olup olmadığını belirler.
3. **Yanıt:** Sunucu kaynağı bulur ve **HTTP yanıtıyla** tarayıcıya gönderir. Kaynak bulunamazsa bir hata mesajı (ör. **`404 Not Found`**) döner.

```mermaid
sequenceDiagram
    participant T as 💻 Tarayıcı
    participant W as 🖥️ Web Sunucusu
    participant F as 📁 DocumentRoot
    T->>W: GET /style.css HTTP/1.1
    W->>W: URL'yi analiz et (kaynak türü: CSS)
    W->>F: /www/example/style.css var mı?
    alt Kaynak bulundu
        F-->>W: Dosya
        W-->>T: 200 OK + Content-Type: text/css
    else Kaynak yok
        W-->>T: 404 Not Found
    end
```

---

## 🛡️ Güvenlik ve Performans

### Güvenlik
Web sunucuları şu tehditlere karşı savunmasız olabilir:
- **DDoS** saldırıları
- **SQL enjeksiyonu** → bkz. [[01_SQL_Injection_Temelleri|SQL Injection Temelleri]]
- **XSS** (Cross-Site Scripting)

> [!NOTE]
> SQL enjeksiyonu ve XSS aslında web sunucusu **yazılımının** (Apache, Nginx...) değil, sunucuda çalışan **web uygulamasının** zafiyetleridir. Web sunucusunun kendisine özgü riskler daha çok **yanlış yapılandırma** (dizin listeleme, varsayılan sayfalar, açık yönetim panelleri), **eski sürümler** (bilinen CVE'ler) ve **bilgi ifşası** (`Server` başlığı, hata sayfaları) kaynaklıdır.

**Önlemler:**
| Önlem | Amaç |
|---|---|
| **Güvenlik duvarları** (ağ güvenlik duvarı, **WAF**) | Zararlı trafiği engelleme |
| **SSL/TLS şifrelemesi** | Trafiği şifreleme ([[04_Hypertext_Transfer_Protocol_HTTP\|HTTPS]]) |
| **Düzenli yazılım güncellemeleri** | Bilinen zafiyetleri kapatma |

### Performans
Yüksek trafikte performansı optimize etmek için:
| Teknik | Açıklama |
|---|---|
| **Caching (önbellekleme)** | Sık istenen içerikleri hazır tutarak sunucu yükünü azaltma |
| **Yük dengeleme (load balancing)** | Trafiği birden fazla sunucuya dağıtma |
| **CDN (İçerik Dağıtım Ağı)** | Statik içerikleri kullanıcıya coğrafi olarak yakın sunuculardan sunma |

---

## 🛠️ Pratik: Web Sunucusunu Tanıma

```bash
# Sunucu başlıklarını gör (Server, X-Powered-By)
curl -I http://<hedef>

# Servis ve sürüm tespiti
nmap -sV -p 80,443,8080,8443 <hedef_ip>

# Kullanılan teknolojileri tespit et
whatweb http://<hedef>

# Bilinen yanlış yapılandırma ve zafiyet taraması
nikto -h http://<hedef>
```

> [!TIP]
> **Bağlantı**
> Linux'ta Apache kurulumu ve dosya transferi için bkz. [[09_Web_Sunucusu_ve_Dosya_Transferi|Linux: Web Sunucusu ve Dosya Transferi]].

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve lab ortamlarında uygula.
