---
title: "Bölüm 8 - Sequencer"
ana-not: "[[00_Burp_Suite_İndeks]]"
tarih: 2026-12-12
aliases:
  - Burp Sequencer
  - Sequencer
  - Token Rastgelelik Analizi
tags:
  - siber-guvenlik
  - web
  - burp-suite
  - session
---

# Bölüm 8 - Sequencer

> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md)

## 1. Sequencer Nedir?
**Sequencer**, web uygulamalarında kullanılan **oturum anahtarlarının (token)** ve benzeri verilerin **ne kadar güvenli** olduğunu test etmek için kullanılan bir araçtır. Bu belirteçlerin **rastgeleliğini** ve **tahmin edilemezliğini** analiz eder; böylece bir saldırganın **session hijacking** (oturum ele geçirme) gibi saldırıları yapma olasılığını değerlendirir.

> [!NOTE]
> **Neden önemli?** Oturum token'ı, giriş yapmış kullanıcının kimliğinin yerine geçer. Token tahmin edilebiliyorsa (ör. sıralı sayılar `1001`, `1002`, `1003` ya da zaman damgası), saldırgan parola bilmeden **başka bir kullanıcının oturumuna** girebilir. Bu, OWASP'ta kimlik doğrulama hataları kapsamındadır: [A07 Authentication Failures](../OWASP_Top_10/08_A07_Authentication_Failures.md)

## 2. Sequencer ile Veri Toplama
1. **Proxy aracılığıyla trafik yakalama:** Burp'ün **Proxy** özelliğiyle uygulamanın trafiği yakalanır. Bu genellikle **oturum açma** veya diğer hassas işlemler sırasında üretilen token değerlerini içerir ([Bölüm 5 - Proxy](05_Proxy.md)).
2. **Sequencer'a veri gönderme:** Yakalanan isteklerden birine sağ tıklanıp **Send to Sequencer** seçilir; ilgili veri Sequencer'a gönderilir.

> [!TIP]
> Sequencer'a gönderilecek istek, **yanıtında yeni bir token üreten** istek olmalıdır; örneğin `Set-Cookie: session=...` dönen giriş isteği ya da her açılışta yeni CSRF token'ı içeren form sayfası. Sequencer bu isteği tekrar tekrar gönderip her seferinde gelen yeni token'ı toplar.

## 3. Analiz Süreci

| Adım | Açıklama |
|---|---|
| **1. Token seçimi** | Sequencer arayüzünde analiz edilecek veri seçilir: bir oturum anahtarı, CSRF token'ı veya başka bir veri. Burp çerezleri ve form alanlarını otomatik önerir; gerekirse **Custom location** ile yanıttaki herhangi bir yer elle işaretlenir |
| **2. Veri toplama** | Güvenliği değerlendirebilmek için yeterli sayıda örnek gerekir. **Start live capture** ile Sequencer token örneklerini toplamaya başlar. İstatistiksel olarak geçerli sonuç için genellikle **binlerce** örnek gerekir |
| **3. Analiz** | Toplanan veriye rastgelelik ve tahmin edilemezlik testleri uygulanır. Sequencer bu testlerin sonuçlarıyla belirteçlerin ne kadar güvenli olduğuna dair ayrıntılı bir rapor üretir |

```mermaid
flowchart LR
    R["Token üreten istek"] -->|"Send to Sequencer"| C["Start live capture<br/>(isteği tekrar tekrar gönderir)"]
    C --> T["Binlerce token örneği"]
    T -->|"Analyze now"| A["Karakter ve bit düzeyinde testler"]
    A --> E["Etkili entropi (bit)<br/>ve genel değerlendirme"]
```

> [!TIP]
> - Analiz en az **100** örnekle başlatılabilir (**Analyze now**), ama bu kadar az örnekle sonuç güvenilir değildir. Burp, güvenilir sonuç için yaklaşık **20.000** örneğe kadar toplamayı önerir.
> - Token'lar başka bir yerden (ör. bir dosya) elde edildiyse **Manual load** sekmesiyle doğrudan yapıştırılıp analiz edilebilir.

## 4. Sonuçları Yorumlama
Rapordaki en önemli değer **effective entropy** (etkili entropi), yani token'ın tahmin edilmesi açısından **gerçekte kaç bitlik rastgelelik** taşıdığıdır.

| Analiz | Ne kontrol eder? |
|---|---|
| **Character-level analysis** | Token'ın her karakter pozisyonunda karakterlerin ne kadar eşit dağıldığı (ör. bir pozisyon hep aynı harf mi?) |
| **Bit-level analysis** | Token bitlerinin rastgeleliği; FIPS ve benzeri istatistiksel testlerden geçip geçmediği |

| Etkili entropi | Değerlendirme |
|---|---|
| Yüksek (ör. 100+ bit) | İyi; tahmin edilmesi pratikte imkânsız |
| Orta | Uzun vadede risk taşıyabilir |
| Düşük (ör. birkaç on bit veya altı) | Zayıf; token'lar tahmin edilebilir, oturum ele geçirme riski var |

> [!NOTE]
> Token'ın **uzun** olması güvenli olduğu anlamına gelmez. 32 karakterlik bir token, içinde sadece artan bir sayaç ve sabit bir ön ek varsa çok düşük etkili entropiye sahip olur. Sequencer tam olarak bunu ortaya çıkarır. Güvenli rastgele sayı üretimi ve hash'lerin rolü için: [Kriptoloji](../Kriptoloji/00_Kriptoloji_%C4%B0ndeks.md)

> [!WARNING]
> Live capture, hedefe binlerce istek gönderir (her biri yeni bir oturum açabilir). Yalnızca izinli hedeflerde ve kendi lab ortamında kullan.

---
> 📚 [İndeks](00_Burp_Suite_%C4%B0ndeks.md) · ⬅️ [Bölüm 7](07_Repeater.md) · ➡️ [Bölüm 9](09_Decoder.md)
