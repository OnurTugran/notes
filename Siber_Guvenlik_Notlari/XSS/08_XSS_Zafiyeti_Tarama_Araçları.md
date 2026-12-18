---
title: "Bölüm 8 - XSS Zafiyeti Tarama Araçları"
ana-not: "[[00_XSS_İndeks]]"
tarih: 2026-12-18
aliases:
  - XSS Tarama Araçları
  - XSStrike
  - XSSCon
  - BeEF
tags:
  - siber-guvenlik
  - web
  - xss
  - arac
---

# Bölüm 8 - XSS Zafiyeti Tarama Araçları

> 📚 [İndeks](00_XSS_%C4%B0ndeks.md)

XSS zafiyetlerini otomatize bir biçimde araçlar ile tespit etmek ya da istismar etmek de mümkündür. Bunun için ücretsiz ve ücretli birçok araç bulunmaktadır. Bunların bir kısmı da açık kaynak olarak paylaşılmıştır. Sık kullanılanlardan bazıları aşağıda verilmiştir.

| Araç | Dil | Ne yapar? |
|---|---|---|
| **XSStrike** | Python | Gelişmiş XSS tespiti: fuzzing, DOM XSS, filtre atlatma, payload üretme |
| **XSSCon** | Python | Basit ve hafif XSS tarayıcı |
| **BeEF** | Ruby | XSS ile ele geçirilen tarayıcıları kontrol etme (sömürü) |

## 1. XSStrike

XSStrike, gelişmiş bir XSS tespit aracıdır ve Python ile geliştirilmiştir. Fuzzing, DOM tabanlı XSS tespiti ve çeşitli filtrelerden/engellerden kaçınma gibi özelliklere sahiptir. XSStrike, bir URL'yi tarayabilir, parametreleri test edebilir ve XSS saldırı vektörlerini kullanarak Reflected ve Stored XSS zafiyetleri için otomatik testler gerçekleştirebilir. Ayrıca, açıkların sömürülebilirliğini doğrulamak için payloadlar üretebilir.

**GitHub Adresi:** https://github.com/s0md3v/XSStrike

### 1.1 Kurulum:

XSStrike, GitHub üzerinden indirilebilir. Python3 ve pip ile kurulum yapılabilir:

```bash
git clone https://github.com/s0md3v/XSStrike.git
cd XSStrike
pip3 install -r requirements.txt
```

### 1.2 Kullanım:

XSStrike'ı çalıştırmak için terminalde aşağıdaki gibi bir komut kullanılmalıdır:

```bash
python3 xsstrike.py -u "http://example.com"
```

Bu, belirtilen URL'deki XSS zafiyetlerini tespit etmek için çeşitli testler yapar.

## 2. XSSCon

XSSCon, basit ve hafif bir XSS tarama aracıdır. Python ile geliştirilmiştir ve komut satırı üzerinden çalıştırılır. Bu araç, belirli bir URL'deki XSS zafiyetlerini test etmek için kullanılır. Kullanıcı tarafından belirlenen parametreler üzerinden gönderilen isteklerde XSS açıklarını saptayarak, potansiyel güvenlik risklerini ortaya çıkarır.

**GitHub Adresi:** https://github.com/menkrep1337/XSSCon

### 2.1 Kurulum:

XSSCon, GitHub üzerinden indirilip kullanılabilir. Python ortamının kurulu olduğundan emin olunmalıdır (Python 3 önerilir).

**Gereksinimler:**

```bash
pip install bs4
```

```bash
pip install requests
```

**İndirme:**

```bash
git clone https://github.com/menkrep1337/XSSCon.git
chmod 755 -R XSSCon
cd XSSCon
python3 xsscon.py --help
```

### 2.2 Kullanım

XSSCon'u çalıştırmak için komut satırına gidilerek ve hedef URL ile birlikte aşağıdaki komut kullanılmalıdır.

```bash
python3 xsscon.py -u "http://example.com"
```

Bu komut, belirtilen URL'deki girdi alanlarını tarar ve XSS zafiyeti için testler gerçekleştirir.

## 3. BeEF (Browser Exploitation Framework)

BeEF, web tarayıcıları üzerinde çalışan bir güvenlik aracıdır ve genellikle XSS zafiyetlerini sömürmek için kullanılır. BeEF, bir kullanıcının tarayıcısına sızdırılan bir JavaScript kodu aracılığıyla kontrol edilebilir. Bu araç, zafiyetli bir site üzerinden kullanıcıların tarayıcılarını ele geçirme ve bu tarayıcılar üzerinden çeşitli güvenlik testleri yapma imkanı tanır.

**GitHub Adresi:** https://github.com/beefproject/beef

### 3.1 Kurulum:

BeEF, Ruby ile yazılmıştır. Öncelikle Ruby ortamının kurulu olduğundan emin olunmalıdır. Daha sonra aşağıda bulunan komutlar ile kurulum işlemi gerçekleştirilmelidir.

```bash
git clone https://github.com/beefproject/beef.git
cd beef
./install
```

### 3.2 Kullanım:

BeEF'i çalıştırdıktan sonra, web arayüzüne http://localhost:3000/ui/panel adresinden erişebilir ve yönetici girişi yapabilir(varsayılan parola 'beef'). Buradan, çeşitli modüller kullanılarak tarayıcılarda XSS saldırıları gerçekleştirebilir.

---

## Ek Notlar

> [!TIP]
> **Kendi bilgisayarında denemek:** Bu araçları gerçek sitelerde değil, kendi test sayfanda dene. Örneğin `xss_lab.py` çalışırken:
> ```bash
> python3 xsstrike.py -u "http://127.0.0.1:8000/home?search=test"
> ```
> XSStrike `search` parametresini bulup çalışan payload'ları listeler. Windows'ta `python3` yerine `python` yazılır.

> [!WARNING]
> **BeEF varsayılan parolası:** Güncel BeEF sürümleri varsayılan `beef` / `beef` kullanıcı adı ve parolasıyla **başlamayı reddeder**; ilk çalıştırmadan önce `config.yaml` içindeki `credentials` bölümünde kullanıcı adı ve parola değiştirilmelidir. BeEF paneli tarayıcıları uzaktan kontrol ettiği için asla internete açık bırakılmamalıdır. Kali Linux'ta `apt install beef-xss` ile hazır paket olarak da kurulabilir.

> [!NOTE]
> - Bir aracı kurmadan önce GitHub deposunun **resmi** olduğunu, en son ne zaman güncellendiğini ve kodunu kontrol et. XSStrike ve BeEF yaygın ve aktif projelerdir; XSSCon daha küçük ve az güncellenen bir projedir.
> - Otomatik araçlar hedefe binlerce istek gönderir ve kolayca fark edilir; yalnızca izinli hedeflerde kullanılmalıdır. Araçların bulduğu her sonuç Burp Repeater ile elle doğrulanmalıdır ([Burp Suite - Repeater](../Burp_Suite/07_Repeater.md)).

---
> 📚 [İndeks](00_XSS_%C4%B0ndeks.md) · ⬅️ [Bölüm 7](07_Oturum_Ele_Ge%C3%A7irme.md)
