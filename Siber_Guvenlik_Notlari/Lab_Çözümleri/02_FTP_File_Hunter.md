---
title: "FTP (File Hunter)"
ana-not: "[[00_Lab_Çözümleri_İndeks]]"
tarih: 2026-12-01
aliases:
  - File Hunter
  - FTP lab
tags:
  - siber-guvenlik
  - lab
  - ftp
  - anonymous
---

# FTP (File Hunter)

> 📚 [İndeks](00_Lab_%C3%87%C3%B6z%C3%BCmleri_%C4%B0ndeks.md)

FTP trafiği şifrelemez ve çoğu zaman anonim ya da zayıf hesaplarla açık bırakılır.

## Adımlar

1. Port 21'i bul: `nmap -sV -p 21 <HEDEF_IP>`
2. Bağlan: `ftp <HEDEF_IP>`
3. **Önce `anonymous` dene** (parola boş ya da e-posta biçimi). Çalışmazsa varsayılan kullanıcılara (`ftp`, `admin`, `user`) geç.
4. `help` ile kullanılabilir komutları gör.
5. `ls -la` ile dosyaları listele (gizli dosyalar `ls` ile görünmez).
6. `binary` moduna geç, sonra `get <dosya>` ile indir. Arşiv ve görsellerde `ascii` modu dosyayı bozar.
7. Çık: `bye`
8. Yerelde `file <dosya>` ile türünü kontrol et, sonra içeriğine bak. Bilinmeyen dosyayı çalıştırma.

## Çıkarımlar

- Anonim giriş açıksa herkes dosyalara erişebilir.
- Şifre tahmini yapmadan önce anonim girişi denemek zaman kazandırır.

## Savunma

- Anonim girişi kapat.
- FTP yerine SFTP ya da FTPS kullan.
- Paylaşılan dizinde hassas dosya tutma.
