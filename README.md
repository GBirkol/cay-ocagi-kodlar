# cay-ocagi-kodlar

Çay Ocağı oyununun promosyon kodu listesi. Oyun bu dosyayı (`kodlar.json`) açılışta ve kod girildiğinde okur.

Listede kodların kendisi değil, sadece şifrelenmiş halleri (SHA-256) ve ödülleri durur:

```json
{"codes": [
  {"h": "<şifre>", "boncuk": 500, "reuse": false}
]}
```

- `boncuk`: kodun verdiği nazar boncuğu
- `reuse`: `true` ise aynı telefonda tekrar tekrar kullanılabilir, `false` ise her telefonda bir kez

Yeni kod eklemek için kod üretici sayfayı ya da `tools/promo_codes.py` aracını (ana oyun deposunda) kullan, verdiği satırı `"codes": [` satırının altına ekle. Kodların açık halini buraya yazma.
