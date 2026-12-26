---
title: "Bölüm 1 - Command Injection Giriş"
ana-not: "[[00_Command_Injection_İndeks]]"
tarih: 2026-12-26
aliases:
  - Command Injection Giriş
  - Bind Shell
  - Reverse Shell
tags:
  - siber-guvenlik
  - web
  - command-injection
---

# Bölüm 1 - Command Injection Giriş

> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md)

## Command Injection Nedir?
Command Injection, saldırganların bir uygulamanın sunucusunda komut çalıştırmasına imkan tanıyan bir güvenlik açığıdır. Bu zafiyet, uygulamanın girdileri güvenli bir şekilde işleyememesi sonucu ortaya çıkar. Komutlar, genellikle uygulamanın bir kullanıcı girdisini (örneğin, bir form veya URL parametresi) kullanarak işletim sistemine talimat göndermesiyle icra edilir. Saldırganlar, bu eksiklikten faydalanarak kendi zararlı komutlarını çalıştırır ve sunucunun tam kontrolünü ele geçirebilir.

## Command Injection'ın Çalışma Mekanizması
Uygulamalar, farklı girdileri kullanarak işletim sistemine komutlar gönderebilir. Bu komutlar, genellikle sunucuda dosya işlemleri yapmak, sistem bilgisi elde etmek veya dış sistemlerle iletişim kurmak için kullanılır. Eğer girdi doğru şekilde doğrulanmazsa, saldırganlar bu açığı kullanarak kendi komutlarını sisteme iletebilirler. Komut enjeksiyonu aşağıdaki basit adımlarla gerçekleşebilir:

1. Saldırgan, savunmasız bir girdi alanını belirler.
2. Bu alana özel olarak hazırlanmış bir komut ekler.
3. Sunucu, bu komutu olduğu gibi çalıştırır ve saldırganın amaçladığı işlemi gerçekleştirir.

## Command Injection Saldırılarının Etkileri
Command Injection saldırıları, aşağıdaki etkilere yol açabilir:

* **Uzaktan Kod Yürütme (Remote Code Execution):** Saldırganlar, uzaktan hedef sistemde istedikleri kodu yürütebilirler. Zararlı yazılım yükleyebilir veya hedef sistemde istedikleri işlemleri gerçekleştirebilirler.
* **Yetki Yükseltme (Privilege Escalation):** Saldırganların sistemdeki yetkilerini artırmasına olanak tanır.
* **Veri Sızıntısı (Data Breach):** Hassas bilgilerin sızdırılmasına neden olabilir. Saldırganlar, veritabanı parolaları, kullanıcı kimlik bilgileri ve diğer hassas veriler gibi önemli bilgilere erişebilirler.
* **Hizmet Reddi (Denial of Service):** Sistemde hizmet kesintilerine neden olabilir. Sistem çökmesi veya hizmetlerin durması gibi sonuçlar yaşanabilir, bu da iş sürekliliğini ve kullanıcı deneyimini olumsuz etkileyebilir.

## Temel Kavramlar
* **İşletim Sistemi (Operating System - OS):** Bir bilgisayarın temel yazılım bileşenidir ve donanım ile yazılım arasındaki iletişimi sağlar. Bilgisayarın kaynaklarını yönetir, kullanıcıların ve diğer yazılımların bilgisayarı etkin bir şekilde kullanmasını sağlar. İşletim sistemi, temel olarak beş ana işlevi yerine getirir: Kaynak Yönetimi, Dosya Yönetimi, İşlem Yönetimi, Giriş/Çıkış Yönetimi, Kullanıcı Arabirimi.
* **Shell:** Bir işletim sisteminde kullanıcı komutlarını kabul edip işleyen bir arayüz veya kabuk programıdır.
* **Bind Shell:** Saldırganın hedef makinede bir port açarak doğrudan bağlantı kurup komut çalıştırdığı shell türüdür.
* **Reverse Shell:** Hedef makinenin, saldırganın kontrolündeki bir makineye bağlandığı ve komut çalıştırma imkanı sunduğu shell türüdür.
* **Payload:** Saldırganın Command Injection zafiyetini kullanarak hedef sistemde çalıştırmak istediği kötü amaçlı kod parçasıdır. Örneğin, sistem komutları veya uzaktan kod yürütme için kullanılabilir.
* **Exploit:** Bir güvenlik açığını kullanarak bir sistemde istenmeyen davranışları tetikleyen bir yazılım veya kod parçasıdır. Command Injection gibi zafiyetler, saldırganların bu tür exploit'leri kullanmasına olanak tanır.
* **Input Validation:** Kullanıcı girişlerinin doğrulanması sürecidir. Bu, alınan girişlerin beklenen format ve kriterlere uygun olduğunu kontrol etmek için kullanılır. Command Injection zafiyetini önlemek için giriş doğrulaması önemlidir.
* **Blacklisting:** Giriş doğrulamasında kullanılan bir yaklaşımdır. Belirli zararlı karakterlerin veya komutların engellenmesiyle Command Injection gibi saldırıları engellemeyi amaçlar. Ancak, bu yöntem tamamen güvenilir değildir.
* **Whitelisting:** Giriş doğrulamasında kullanılan bir başka yaklaşımdır. İzin verilen karakterlerin veya giriş biçimlerinin belirli bir listeyle sınırlanmasıdır. Bu, Command Injection gibi saldırıları önlemeye yardımcı olabilir.
* **Code Injection:** Command Injection'a benzer bir saldırı türüdür. Ancak, Code Injection genellikle programlama dillerinde veya kod içinde gerçekleşirken, Command Injection genellikle sistem komutları üzerinde gerçekleşir.
* **Sandboxing:** Uygulamaların veya işlemlerin, belirli bir izole ortamda çalıştırılmasıdır. Bu, kötü amaçlı kodun diğer sistem bileşenlerine zarar vermesini önlemeye yardımcı olabilir.
* **Input Sanitization:** Kullanıcı girişlerinin temizlenmesi veya filtrelenmesi sürecidir. Bu, zararlı karakterlerin veya komutların girişlerden kaldırılması veya etkisiz hale getirilmesi için kullanılır. Command Injection saldırılarını önlemek için kullanışlı bir yöntemdir.

> [!TIP]
> **Ek not (kaynak metne ait değil)**
> - **Komutlar hangi yetkiyle çalışır:** Enjekte edilen komutlar, uygulamayı çalıştıran kullanıcının yetkisiyle çalışır (Linux web sunucularında çoğunlukla `www-data`). Sunucunun tam kontrolü için genellikle ayrıca [yetki yükseltme](../Yetki_Y%C3%BCkseltme/00_Yetki_Y%C3%BCkseltme.md) gerekir.
> - **En sağlam önlem:** Kullanıcı girdisini shell'e hiç göndermemek, yani komut çalıştırmak yerine dilin kendi fonksiyonunu veya kütüphanesini kullanmaktır. Girdi temizleme ve kara liste tek başına yeterli değildir. Örnek: [OWASP A05 Injection](../OWASP_Top_10/06_A05_Injection.md).

---
> 📚 [İndeks](00_Command_Injection_%C4%B0ndeks.md) · ➡️ [Bölüm 2](02_Command_Injection_Shell_Temelleri.md)
