# MCP Araçları (Dolibarr 24 AI modülü)

Modül, AI modülünün MCP sunucusuna araçlar ekler (Kurulum → AI → araç yapılandırması; MCP kullanıcısının Dolibarr/modül yetkileriyle çalışır, yazma araçları *gönder* yetkisi ister ve asistan önce onay sorar):

| Araç | Ne yapar |
|---|---|
| `isnet_invoice_status` | Faturanın e-belge durumu: alıcı kararı, ön kontrol sorunları, tüm denemeler (no, ETTN, durum, hata) |
| `isnet_send_invoice` | Onaylı faturayı gönder (force ile yeni belge) |
| `isnet_refresh_status` | İşNet'ten durumu yenile, PDF indir |
| `isnet_list_documents` | Sonuca göre belge listesi: başarısız / bekleyen / tamamlanan / iptal |
| `isnet_check_taxpayer` | VKN/TCKN e-Fatura & e-İrsaliye mükellefi mi, posta kutuları |
| `isnet_list_incoming` | Gelen e-Fatura / e-İrsaliye listesi (aktarılmamışlar filtresi) |
| `isnet_sync_incoming` | Gelen belgeleri şimdi senkronize et |
| `isnet_import_incoming` | Gelen e-Faturadan taslak tedarikçi faturası oluştur |
| `isnet_reply_incoming` | Ticari e-Faturaya KABUL / RED yanıtı |
| `isnet_balance` | Ortam, gönderici VKN, kontör, sağlık kontrolü |

Örnekler: "Bu ay İşNet'e gidemeyen faturalar hangileri?", "IN2609-0016 GİB'e ulaştı mı?", "4810173324 e-Fatura mükellefi mi?", "Aktarılmamış gelen faturaları listele ve 9 numaralıyı aktar."


## Nasıl çalışır

Dolibarr 24 ile gelen **AI modülü** bir MCP (Model Context Protocol) sunucusu içerir (`/ai/server/mcp_server.php`). Bu modül, AI modülünün `addMcpTools` hook'u ile kendi araçlarını sunucuya kaydeder; ek kurulum gerekmez.

- Araçlar Kurulum → AI → araç yapılandırmasında listelenir; oradan izin verilir/kapatılır.
- Her araç, MCP anahtarının bağlı olduğu Dolibarr kullanıcısının **yetkileriyle** çalışır (fatura okuma, modülün *gönder* yetkisi vb.).
- Yazma araçları (`isnet_send_invoice`, `isnet_import_incoming`, `isnet_reply_incoming`) asistanın önce kullanıcıdan onay almasını ister.

## Claude Code ile bağlanma

```bash
claude mcp add --transport http dolibarr "https://<dolibarr-adresiniz>/ai/server/mcp_server.php" \
  -H "Authorization: Bearer <AI modülünde üretilen MCP anahtarı>"
```

Diğer MCP istemcileri (Claude Desktop, ChatGPT, Cursor…) için aynı URL ve `Authorization: Bearer` başlığı kullanılır.
