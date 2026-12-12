# dubbel.app

Dubbel'in sitesi. Düz HTML ve CSS; derleme adımı, paket, dış istek yok.
GitHub Pages'te yayınlanır (`CNAME` = `dubbel.app`).

| Dosya | Adres |
|---|---|
| `index.html` | `/` |
| `privacy.html` | `/privacy` (App Store Connect'te kayıtlı, ad değişmez) |
| `support.html` | `/support` (App Store Connect'te kayıtlı, ad değişmez) |
| `404.html` | yanlış adresler |
| `go/<ad>.html` | `/go/<ad>` yönlendirmeleri (kampanya bağlantıları); depodaki `ops/go-build.py` üretir, elle düzenlenmez |
| `style.css` | tek stil dosyası |
| `fonts/` | Kalam 400 ve Nunito 500 italik (latin), OFL; lisanslar yanında |
| `icon.svg`, `favicon-32.png`, `apple-touch-icon.png` | simge (uygulamanın simgesi, değiştirilmeden) |
| `og.png` | 1200×630 paylaşım görseli |

Yerelde önizleme: `index.html`'e çift tıkla. `404.html` köke göre yol kullanır,
yerelde stilsiz görünmesi normal.

Lansman günü: `index.html` içinde `LANSMAN ÖNCESİ` / `LANSMAN SONRASI` diye
işaretli iki yer ve `<head>`teki `apple-itunes-app` satırı.

`onizleme/` ve `NOTLAR.md` çalışma dosyalarıdır; yayına taşınmaları gerekmez.
