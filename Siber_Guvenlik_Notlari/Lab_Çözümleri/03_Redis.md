---
title: "Redis"
ana-not: "[[00_Lab_Çözümleri_İndeks]]"
tarih: 2026-12-01
aliases:
  - Redis lab
  - redis-cli
tags:
  - siber-guvenlik
  - lab
  - redis
  - kimlik-dogrulamasiz
---

# Redis

> 📚 [İndeks](00_Lab_%C3%87%C3%B6z%C3%BCmleri_%C4%B0ndeks.md)

Redis, bellekte anahtar-değer tutan bir veri deposudur. Varsayılan port **6379**. Kimlik doğrulaması olmadan ağa açılırsa tüm veri dışarıdan okunabilir.

## Adımlar

1. Port ve sürüm: `nmap -Pn -p- <HEDEF_IP>` sonra `nmap -sV -p 6379 <HEDEF_IP>`
2. Bağlantı testi:
   ```bash
   redis-cli -h <HEDEF_IP> -p 6379 PING
   ```
   `PONG` gelirse şifresiz erişim var. `NOAUTH` gelirse parola gerekir.
3. Sunucu bilgisi: `INFO`, `INFO server`, `INFO keyspace`
4. Anahtarları listele:
   ```bash
   redis-cli -h <HEDEF_IP> -p 6379 KEYS '*'
   redis-cli -h <HEDEF_IP> -p 6379 --scan
   ```
5. Tipi kontrol et ve oku:
   ```bash
   redis-cli -h <HEDEF_IP> -p 6379 TYPE 'anahtar'
   redis-cli -h <HEDEF_IP> -p 6379 GET 'anahtar'
   ```
   Tipe göre: `HGETALL` (hash), `LRANGE anahtar 0 -1` (list), `SMEMBERS` (set).

## Karşılaşılan hatalar

| Hata | Sebep | Çözüm |
|---|---|---|
| `wrong number of arguments for 'keys'` | Shell `*` karakterini dosya adlarına genişletti | `'*'` şeklinde tırnakla |
| `unknown command 'KEYS*'` | Boşluk yok, Redis tek komut sandı | `KEYS '*'` |
| `(nil)` | Anahtar adı eksik yazıldı | Önekle birlikte tam yaz (`session:admin-001` gibi) |

## Çıkarımlar

- Oturum anahtarları düz metin tutulursa, okunduğunda oturum ele geçirilebilir.
- `KEYS *` büyük veritabanında sunucuyu bloklar, `SCAN` tercih edilir.

## Savunma

- `bind` ile yalnızca gerekli arayüze dinlet, `protected-mode yes` açık kalsın.
- `requirepass` ya da ACL ile kimlik doğrulama iste.
- `KEYS`, `FLUSHALL`, `CONFIG` gibi komutları ACL ile kısıtla.
- Oturum token'larını kısa ömürlü tut ve sunucu tarafında doğrula.
