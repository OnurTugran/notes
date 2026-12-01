---
title: "Servis Keşfi Akışı"
ana-not: "[[00_Lab_Çözümleri_İndeks]]"
tarih: 2026-12-01
aliases:
  - Lab tarama akışı
tags:
  - siber-guvenlik
  - lab
  - nmap
  - kesif
---

# Servis Keşfi Akışı

> 📚 [İndeks](00_Lab_%C3%87%C3%B6z%C3%BCmleri_%C4%B0ndeks.md)

Her labda aynı sırayla ilerlenir.

1. **Hızlı tarama**: `nmap <HEDEF_IP>`
2. **Sonuç boş dönerse**: hedef ping'e yanıt vermiyor olabilir. `-Pn` ile host keşfi atlanır.
   ```bash
   nmap -Pn <HEDEF_IP>
   ```
3. **Standart dışı port olabilir**: tüm portları tara.
   ```bash
   nmap -Pn -p- <HEDEF_IP>
   ```
4. **Bulunan portta sürüm tespiti**:
   ```bash
   nmap -sV -p <PORT> <HEDEF_IP>
   ```
5. Servise uygun istemciyle bağlan (FTP için `ftp`, Redis için `redis-cli`).

> [!TIP]
> Varsayılan taramada ilk 1000 port taranır. Servis bu aralığın dışındaysa yalnızca `-p-` ile görünür.

İlgili: [[04_Port_Tarama]] · [[12_Servis_Versiyon_Tespiti]]
