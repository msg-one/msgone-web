# msgone.net — MSG One kurumsal sayfası

Tek sayfalık kurumsal vitrin. Dış bağımlılık yok: tek `index.html`, web fontu indirmez.

**Tasarım dili** `msgdeneme.com` ile aynı (Apple sistem yazı tipi yığını, aynı renk
değişkenleri ve yarıçaplar). Tek fark vurgu rengi: MSG One moru `#6A3DF5`.

## Vitrin alanına yeni ürün eklemek

`<section class="vitrin">` içindeki `.rail`'e ikinci bir `<article class="slide">`
ekleyin ve `--c` değişkenine ürünün rengini verin. Kaydırma, nokta göstergeleri ve
erişilebilirlik etiketleri kendiliğinden çalışır — JavaScript'e dokunmak gerekmez.

## Ürünler (sıra kurucunun, 17 Ara 2026)

Logo: kitap işareti (MSG Deneme logosundan), ürün başına gradyan; `<symbol id="isaret">` + `--isaret:url(#g-<ürün>)`.

| Sıra | Ürün | Renk (orta) | Alan adı |
|---|---|---|---|
| 1 | Deneme | `#0070F3` | msgdeneme.com — yayında |
| 2 | Kurs | `#F26A2E` | msgkurs.com — çok yakında (DNS henüz Hetzner'e bağlı değil) |
| 3 | Spor | `#19A64D` | msgspor.com — yayında |
| 4 | PDR | `#E8318A` | msgpdr.net — yayında |

Okul, Evrak ve Sanat sayfadan kaldırıldı.

## Yayın

GitHub Pages, `main` dalı kökünden. Özel alan adı `CNAME` dosyasında.
