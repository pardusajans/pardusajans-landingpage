# pardusajans.com — Landing Page

Pardus Ajans (Reklam Atölyesi) açılış/landing sayfası.

Pardus Ajans faaliyetlerine, birleştiği **Hermes Dijital** çatısı altında
(`https://hermesreklam.com/`) devam etmektedir. Bu site o geçiş dönemine ait
statik bir bilgilendirme sayfasıdır.

## İçerik

- `index.html` — Türkçe landing sayfası
- `en/index.html` — İngilizce landing sayfası
- `stylef3ee.css` — sayfa stili (ortak)
- `IMG_3139.gif` — arka plan görseli
- `Pardus_280x90cm_PNG_Format.png` — Pardus Ajans logosu
- `favicon.ico` — site ikonu
- `vercel.json` — Vercel yapılandırması

## Vercel

- Proje: `pardusajans-landingpage` (GitHub: `pardusajans/pardusajans-landingpage` bağlı)
- Prod: https://pardusajans-landingpage.vercel.app
- Bağlı alan adları: `pardusajans.com`, `www.pardusajans.com`
  (domain şu an DNS'te çözülmüyor; kayıt/DNS yönlendirmesi Vercel'e yapılmalı)

Statik site olarak, build adımı gerektirmeden yayınlanır:

```bash
vercel --prod
```

Proje ayarları: Framework Preset **Other**, Root Directory **.**,
Build Command yok, Output Directory **.** (proje kökü).
