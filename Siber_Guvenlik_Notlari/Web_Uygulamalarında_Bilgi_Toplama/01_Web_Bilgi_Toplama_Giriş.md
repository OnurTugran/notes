---
title: "Bölüm 1 - Giriş"
ana-not: "[[00_Web_Bilgi_Toplama_İndeks]]"
tarih: 2026-12-11
aliases:
  - Web Bilgi Toplama Giriş
  - Aktif ve Pasif Bilgi Toplama
tags:
  - siber-guvenlik
  - web
  - bilgi-toplama
---

# Bölüm 1 - Giriş

> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md)

## 1. Web Sitelerinden Bilgi Toplama
Bu eğitimde, siber güvenlik alanında önemli bir yeri olan **web sitelerinden bilgi toplama** sürecini derinlemesine inceleyeceğiz. Amaç, bir web sitesi hakkında detaylı bilgi toplamanın temel **yollarını, tekniklerini ve araçlarını** öğrenmektir.

Bilgi toplama, siber güvenlik uzmanlarının:
- **saldırı yüzeylerini** anlamalarına,
- **potansiyel zayıflıkları** belirlemelerine,
- **saldırı ve savunma stratejilerini** geliştirmelerine

olanak tanır. Bu süreç genellikle **aktif bilgi toplama** ve **pasif bilgi toplama** olmak üzere iki ana kategori altında incelenir.

## 2. Aktif Bilgi Toplama
Bu yaklaşım, **hedef sistemle doğrudan etkileşimde bulunmayı** içerir. Bilgi toplama sırasında gönderilen sorgular veya yapılan istekler hedef sistem tarafından **algılanabilir ve iz bırakabilir**. Bu nedenle aktif bilgi toplama yöntemleri genellikle **daha agresif** kabul edilir ve dikkatli yapılmalıdır.

Örnekler:
- Port taramaları: [Nmap ile Port Tarama](../Nmap_ile_A%C4%9F_Tarama/04_Port_Tarama.md)
- Servis versiyon taramaları: [Servis Versiyon Tespiti](../Nmap_ile_A%C4%9F_Tarama/12_Servis_Versiyon_Tespiti.md)

> [!WARNING]
> Aktif bilgi toplama hedefin loglarında görünür. Yalnızca **yazılı izin alınmış** hedeflerde ve kendi lab ortamında uygula.

## 3. Pasif Bilgi Toplama
Pasif bilgi toplama ise hedef sistemle **herhangi bir doğrudan etkileşimde bulunmadan** yapılır. Bu yöntemler sistemde **iz bırakmadan** bilgi toplanmasını sağlar, bu da süreci çok daha **gizli** tutar.

Örnekler:
- **WHOIS** sorgulamaları: [OSINT: Whois](../OSINT/06_Web_Uygulamalar%C4%B1_ve_DNS_ile_Bilgi_Toplama.md#whois)
- **Sosyal medya** analizi: [OSINT: Sosyal Medya ve Görseller](../OSINT/05_Sosyal_Medya_ve_G%C3%B6rseller_ile_Bilgi_Toplama.md)
- **Üçüncü parti veri tabanlarının** incelenmesi: [OSINT: Shodan ve Censys](../OSINT/07_%C4%B0nternet_Arama_Motorlar%C4%B1_Shodan_ve_Censys.md)

## 4. Karşılaştırma

| | Aktif bilgi toplama | Pasif bilgi toplama |
|---|---|---|
| **Hedefle etkileşim** | Doğrudan | Yok |
| **İz bırakma** | Algılanabilir, iz bırakır | İz bırakmaz |
| **Gizlilik** | Düşük, daha agresif | Yüksek |
| **Örnekler** | Port tarama, servis versiyon tarama | WHOIS, sosyal medya analizi, üçüncü parti veri tabanları |

```mermaid
flowchart LR
    B["Bilgi toplama"] --> P["Pasif<br/>(iz bırakmaz)"]
    B --> A["Aktif<br/>(iz bırakır)"]
    P --> P1["WHOIS"]
    P --> P2["Sosyal medya"]
    P --> P3["Üçüncü parti veri tabanları"]
    A --> A1["Port tarama"]
    A --> A2["Servis versiyon tarama"]
```

> [!TIP]
> Pratikte önce **pasif**, sonra **aktif** bilgi toplama yapılır: Pasif aşamada iz bırakmadan hedefin genel resmi çıkarılır, aktif aşamada bu resim doğrulanır ve derinleştirilir.

## 5. Eğitimin Kapsamı
Eğitim boyunca **whois sorguları**, **web sitesi teknolojilerinin tespiti** ve **Google dorks** gibi teknik ve araçlar üzerinde durulacak. Her bölümde bu yöntemlerin nasıl uygulanacağı ve kullanım senaryoları ele alınacak.

İlerleyen bölümlerde aktif ve pasif bilgi toplama yöntemlerinin uygulanışına dair pratik bilgiler ve bu yöntemlerin nasıl kullanılması gerektiği anlatılacak. Bu araç ve teknikler, siber güvenlik uzmanının el kitabında yer alması gereken temel unsurlardır.

> [!NOTE]
> Google dork ile bilgi toplama için ayrıca bkz. [OSINT: Google Dork](../OSINT/04_Google_Dork_ile_Bilgi_Toplama.md)

---
> 📚 [İndeks](00_Web_Bilgi_Toplama_%C4%B0ndeks.md) · ➡️ [Bölüm 2](02_Whois.md)
