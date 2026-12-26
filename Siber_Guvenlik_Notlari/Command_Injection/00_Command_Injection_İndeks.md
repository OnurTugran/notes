---
title: "Command Injection (İndeks)"
ana-not: "[[Siber_Güvenlik_Ana_Sayfa]]"
tarih: 2026-12-26
aliases:
  - Command Injection
  - OS Command Injection
  - Komut Enjeksiyonu
tags:
  - siber-guvenlik
  - web
  - command-injection
  - moc
---

# Command Injection

> 📚 [Ana Sayfa](../Siber_G%C3%BCvenlik_Ana_Sayfa.md)

> [!NOTE]
> **Bu klasör**
> Command Injection dersi notları. Bölümler geldikçe eklenir.
> Kaynak: [Siber Vatan Atölye](https://atolye.sibervatan.org/trainings/command-injection)

> [!WARNING]
> **Yasal uyarı**
> Yalnızca izinli hedeflerde ve kendi lab ortamında dene.

| Bölüm | Not | İçerik |
|---|---|---|
| 1 | [Giriş](01_Command_Injection_Giri%C5%9F.md) | Command Injection nedir, çalışma mekanizması, etkileri, temel kavramlar (shell, bind/reverse shell, payload, girdi doğrulama, beyaz/kara liste) |
| 2 | [Shell Temelleri](02_Command_Injection_Shell_Temelleri.md) | Linux ve Windows'ta sık kullanılan komutlar, shell operatörleri (pipe, yönlendirme, `;`, `&&`, `&`, komut değiştirme, gruplama) |
| 3 | [Result-based Command Injection](03_Result-based_Command_Injection.md) | Çıktısı görünen komut enjeksiyonu, DNS Lookup örneği ve payload'lar, zafiyetli ve güvenli PHP kodu (`escapeshellarg`) |
| 4 | [Blind Command Injection](04_Blind_Command_Injection.md) | Çıktısı görünmeyen komut enjeksiyonu, `sleep` ile yanıt süresinden tespit, `User-Agent` örneği, zafiyetli ve güvenli PHP kodu |
| 5 | [Command Injection ile Reverse Shell Almak](05_Command_Injection_Reverse_Shell.md) | Reverse shell mantığı, netcat ile dinleme, `nc` ve `bash` payload'ları, farklı diller için reverse shell payload'ları |
| 6 | [Filtre Atlatma Teknikleri](06_Command_Injection_Filtre_Atlatma.md) | Boşluk (`${IFS}`), tırnak, `$()` ve backtick ile kelime bölme, alternatif ayırıcılar (`%0a`), değişkenle komut kurma, teknikleri birleştirmek |
| 7 | [Command Injection Zafiyeti Tarama Araçları](07_Command_Injection_Tarama_Ara%C3%A7lar%C4%B1.md) | Commix: özellikleri, kurulumu, temel kullanımı ve parametreleri |

## İlgili Notlar
- Injection kategorisi ve kısa bir command injection örneği: [OWASP A05 Injection](../OWASP_Top_10/06_A05_Injection.md)
- Linux ve Windows shell komutları: [Shell Temelleri](../Unrestricted_File_Upload/02_Shell_Temelleri.md)
- Linux komutlarının ayrıntılı anlatımı: [Linux Komutları](../Linux_Komutlar%C4%B1/00_Linux_Komutlar%C4%B1.md)
- İstekleri yakalayıp değiştirmek: [Burp Suite - Repeater](../Burp_Suite/07_Repeater.md)
