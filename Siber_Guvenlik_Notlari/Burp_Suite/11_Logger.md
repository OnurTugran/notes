---
title: "Bölüm 11 - Logger"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Logger
  - Logger
tags:
  - siber-guvenlik
  - web
  - burp-suite
---

# Bölüm 11 - Logger

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Logger Nedir?
**Logger**, Burp Suite kullanılırken yapılan **tüm istek ve yanıtların** kaydını tutar. Güvenlik testleri sırasında yapılan işlemlerin incelenmesi, **hata ayıklanması** ve potansiyel güvenlik açıklarının tespit edilmesi için önemlidir.

## 2. Logger ve HTTP History Farkı
**Logger**, Burp üzerinden geçen **her türlü trafiği** kaydeder ve daha geniş bir izleme sağlar. **HTTP history** ise daha çok **manuel test** sırasında, kullanıcı etkileşimiyle (tarayıcıda gezinerek) oluşan trafiğe odaklanır. İkisi de değerli bilgi sunar; kullanım amacına göre tercih edilir.

| | HTTP History ([Bölüm 5](05_Proxy.md)) | Logger |
|---|---|---|
| **Kaydettiği trafik** | Yalnızca **Proxy**'den geçen istekler (tarayıcı trafiği) | **Tüm araçların** istekleri: Proxy, Repeater, Intruder, Scanner, Sequencer, eklentiler |
| **Neyi gösterir?** | Tarayıcının gönderdiği istek | İsteğin **sunucuya gerçekte gittiği hali** (eklentiler veya oturum kuralları değiştirdiyse değişmiş haliyle) |
| **Ne zaman?** | Siteyi gezerken ne olduğunu görmek | "Intruder / Repeater / bir eklenti tam olarak ne gönderdi?" sorusunun cevabı, hata ayıklama |

```mermaid
flowchart LR
    T["Tarayıcı"] --> P["Proxy"]
    R["Repeater"] --> L["Logger<br/>(hepsini görür)"]
    I["Intruder"] --> L
    E["Eklentiler / Scanner"] --> L
    P --> L
    P --> H["HTTP history<br/>(sadece Proxy)"]
```

> [!TIP]
> Intruder saldırısı beklenen sonucu vermiyorsa Logger'a bak: Payload'ın gerçekten doğru yere ve doğru kodlamayla gidip gitmediği, sunucunun ne döndürdüğü burada görünür. Bir eklentinin arka planda hangi istekleri attığını görmek için de tek yer Logger'dır.

> [!NOTE]
> Logger çok hızlı dolar ve belleği kullanır. Üstteki filtre çubuğuyla araca, kapsama ya da metne göre süzülebilir; gerekmediğinde kayıt (capture) duraklatılabilir. Community sürümünde kayıtlar Burp kapanınca silinir ([Bölüm 2 - Temporary Project](02_Kurulum_ve_Ba%C5%9Flarken.md)).

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 10](10_Comparer.md) · ➡️ [Bölüm 12](12_Organizer.md)
