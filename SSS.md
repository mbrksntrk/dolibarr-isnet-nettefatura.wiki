# Sık Sorulan Sorular

**Fatura onaylandı ama İşNet'e gitmedi.**
Fatura kartı → e-Fatura sekmesi → ön kontrol uyarılarına bakın (VKN, vergi dairesi, il/ilçe, istisna kodu). "Gönderilemedi" ise düzeltip **Tekrar gönder**. Olaylar sekmesinde hata metni durur.

**e-Fatura mı e-Arşiv mi olduğuna kim karar veriyor?**
Modül, alıcının VKN'sini İşNet üzerinden GİB mükellef listesinde sorgular (`GetTaxPayer`). Mükellefse e-Fatura, değilse e-Arşiv. Sonuç cari kartına önbelleklenir (süre ayarlanabilir); cari kartından elle de sabitlenebilir.

**Durum "Gibe_Iletildi / Hedeften_Sistem_Yaniti_Gelmedi" kaldı.**
GİB'e teslim edilmiş, alıcının sistemi henüz sistem yanıtı dönmemiş. Test ortamında alıcılar yanıt vermez; canlıda genelde dakikalar içinde `Basariyla_Tamamlandi` olur.

**e-Arşiv faturayı iptal edebilir miyim?**
GİB günlük raporu kabul edilene kadar (ertesi güne kadar) sekmedeki 🗑 ile iptal edilir. Sonrasında iade faturası düzenlenir.

**İade faturası neden gönderilmedi?**
Alıcı e-Fatura mükellefiyse GİB kuralı gereği iadeyi **alıcı** keser; satıcı iade e-Faturası düzenleyemez. Alıcı mükellef değilse alacak dekontu e-Arşiv İADE olarak gider.

**Tevkifatlı fatura nasıl kesilir?**
Fatura ek alanlarında tevkifat kodu seçin (oran otomatik). [TRTevkifat](https://github.com/mbrksntrk/dolibarr-tevkifat) modülü kuruluysa oradaki tevkifat satırı otomatik tanınır ve UBL'ye `WitholdingTaxes` olarak aktarılır.

**Logo / şablon nasıl eklenir?**
Ayarlar → Görüntü şablonları: e-Fatura ve e-Arşiv için XSLT yükleyin (her belgeyle gönderilir) ya da İşNet'e firma şablonu tanımlatın.

**Canlıya geçiş için ne gerekir?**
Test ortamında başarıyla oluşmuş bir belgenin XML'i ve sunucunuzun sabit çıkış IP'si İşNet'e iletilir; İşNet prod URL'leri ve posta kutusu etiketlerini verir. Ayarlarda prod URL'ler + ortam **Prod**.

**Cron çalışmıyor, durumlar yenilenmiyor.**
Dolibarr zamanlanmış görevleri (`cron_run_jobs.php`) sistem cron'undan çağrılmalı; Docker için [Kurulum](Kurulum) sayfasındaki cron container örneğine bakın.

**Kontör bitince ne olur?**
İşNet gönderimi reddeder; fatura Dolibarr'da onaylı kalır, "Gönderilemedi" işaretlenir. Ayarlardaki eşik altına inince bağlantı testi ve MCP `isnet_balance` uyarır.
