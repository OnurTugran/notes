---
title: "Bölüm 7 - Command Injection Zafiyeti Tarama Araçları"
ana-not: "[[00_Command_Injection_İndeks]]"
tarih: 2026-12-26
aliases:
  - Commix
  - Command Injection Tarama Araçları
tags:
  - siber-guvenlik
  - web
  - command-injection
  - commix
---

# Bölüm 7 - Command Injection Zafiyeti Tarama Araçları

> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 6](06_Command_Injection_Filtre_Atlatma.md)

> [!WARNING]
> **Yasal uyarı**
> Tarama araçlarını yalnızca kendi lab ortamında veya izinli hedeflerde çalıştır.

## Commix
Commix (Command Injection Exploiter), web uygulamalarındaki Command Injection zafiyetlerini tespit edip istismar etmeye yarayan otomatik bir araçtır. Güvenlik araştırmacıları ve sızma testi uzmanları için oldukça faydalıdır.

### Commix Özellikleri
1. **Tespit ve İstismar:** Commix, web uygulamalarındaki command injection açıklarını otomatik olarak tespit eder ve istismar eder.
2. **Çeşitli Enjeksiyon Teknikleri:** Klasik, kör (blind) ve zaman tabanlı enjeksiyon tekniklerini destekler.
3. **Özelleştirme ve Gelişmiş Özellikler:** Geniş özelleştirme seçenekleri sunar ve OOB (Out-of-Band) enjeksiyon, manipülasyon ve payload kodlama gibi gelişmiş özellikler içerir.
4. **Uyumluluk:** Unix-benzeri ve Windows sistemlerinde çalışır ve birçok web sunucusu ve framework'ü destekler.

### Kurulum
Commix, Git kullanarak kolayca kurulabilir. İşte adım adım kurulum rehberi:

1. **Depoyu Klonlayın:**

```bash
git clone https://github.com/commixproject/commix.git commix
```

2. **Dizine Geçiş Yapın:**

```bash
cd commix
```

3. **Aracı Çalıştırın:**

```bash
python commix.py
```

### Temel Kullanım
Commix, hedef web uygulamasının URL'sine ve isteğe bağlı olarak potansiyel olarak savunmasız bir parametreye ihtiyaç duyar. İşte Commix'in kullanımına dair bir örnek:

```bash
python commix.py <params>
```

### Parametre Seçenekleri
* **URL Belirtme:**

```bash
--url="http://example.com/index.php"
```

* **Veri Parametresi Belirtme:**

```bash
--data="command=test"
```

* **İstek Yöntemi:**

```bash
--method=POST
```

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **Seçenekler birlikte kullanılır:** Yukarıdaki üç seçenek tek komutta şöyle yazılır:
>
>   `python3 commix.py --url="http://example.com/index.php" --data="command=test" --method=POST`
> - **Python sürümü:** Commix Python 3.7 veya üstünü ister. Bazı Linux dağıtımlarında `python` komutu bulunmaz, yerine `python3` yazılır. Bütün seçenekleri görmek için: `python3 commix.py -h`
> - **Aracın bulduğunu elle doğrula:** Otomatik araçlar yanlış sonuç verebilir ve hedefe çok sayıda istek gönderir. Elle tespit yöntemleri: [Bölüm 3](03_Result-based_Command_Injection.md) ve [Bölüm 4](04_Blind_Command_Injection.md).
> - SQL Injection tarafındaki benzer araç: [SQLMap](../SQLMap/00_SQLMap_%C4%B0ndeks.md).

---
> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md) · ⬅️ [Bölüm 6](06_Command_Injection_Filtre_Atlatma.md)
