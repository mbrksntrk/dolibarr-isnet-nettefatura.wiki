# Dolibarr İşNet e-Fatura Modülü — Wiki

Dolibarr ERP/CRM için İşNet (Nette Fatura) özel entegratörü üzerinden **e-Fatura, e-Arşiv ve e-İrsaliye** entegrasyonu. Topluluk projesidir; İşNet veya GİB ile resmi bağı yoktur.

## Sayfalar

- **[Kurulum](Kurulum)** — gereksinimler, adım adım kurulum, Docker/cron notları, güncelleme ve kaldırma
- **[Ayarlar](Ayarlar)** — ayar sayfasındaki her seçeneğin anlamı ve varsayılanı
- **[Kullanım](Kullanım)** — günlük akış: fatura, iade, ihracat, sevkiyat, gelen belgeler, hata kontrol listesi
- **[MCP Araçları](MCP-Araçları)** — Dolibarr 24 AI modülü / Claude, ChatGPT vb. asistanlar için araçlar
- **[İşNet API Notları](İşNet-API-Notları)** — geliştiriciler için SOAP servis davranışları ve tuzaklar
- **[Geliştirme](Geliştirme)** — kod yapısı, ilkeler, yerel geliştirme akışı, yol haritası
- **[SSS](SSS)** — sık sorulan sorular

## Hızlı başlangıç

1. `htdocs/custom/isnetefatura/` altına kopyalayın ya da Releases'tan ZIP ile kurun, modülü aktif edin.
2. Şirket kartında Prof ID 1 = VKN, Prof ID 2 = vergi dairesi.
3. Modül ayarlarında ortam **Test**, İşNet test VKN'si, **Bağlantı testi**.
4. Bir fatura onaylayın → fatura kartındaki **e-Fatura** sekmesinde sonucu görün.

## Destek

Sorular ve hatalar için [GitHub Issues](https://github.com/mbrksntrk/dolibarr-isnet-nettefatura/issues).

Yazar: **M. Burak Şentürk** — [buraksenturk.net](https://buraksenturk.net) · Lisans: GPL-3.0-or-later + yazar atfı şartı.
