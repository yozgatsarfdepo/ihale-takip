# vendor/

Bu klasördeki dosyalar üçüncü taraf kütüphanelerdir; uygulama bunları
kendi origin'inden (Firebase Hosting) servis eder. Böylece kurumsal
ağlarda harici CDN engellerinden etkilenmez.

## xlsx.full.min.js

- Ürün: SheetJS Community Edition (xlsx)
- Sürüm: 0.18.5
- Kaynak: https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js
- Lisans: Apache-2.0 — https://github.com/SheetJS/sheetjs/blob/v0.18.5/LICENSE
- Telif: `/*! xlsx.js (C) 2013-present SheetJS -- http://sheetjs.com */`
- Boyut: 881.727 bayt (sunucuda gzip/brotli ile ~201 KB iner)
- SHA-256: `C9506197CAF809A075B6DEE1DA0D36FB19DA7158FFE8A88E7B0C96C5D8623C99`

### Güncelleme

1. Yeni sürümü indir ve bu dosyanın üzerine yaz.
2. Yukarıdaki sürüm/SHA-256 bilgilerini güncelle.
3. `index.html` içindeki `vendor/xlsx.full.min.js?v=<sürüm>` damgasını artır
   (tarayıcı önbelleğini kırmak için).
