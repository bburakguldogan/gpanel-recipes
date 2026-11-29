# gpanel tarifleri (recipes)

Oyun paneli için hazır oyun sunucusu tarifleri. Panel bu depoyu okur; yönetici "Tarifler" ekranından içe aktarır,
paketlere atar, müşteri sunucu kurarken tarif seçer. Format: `espor-panel/docs/TARIF_FORMATI.md` (format 1).

| Tarif | Açıklama |
|---|---|
| `cs2-kus` | kus/cs2-modded-server: 20+ mod, !rtv oylaması, harita önekine göre otomatik mod |

## Kurallar
- Kabuk komutu çalıştıran adım yoktur; yalnız `steamcmd, download (https), extract, copy, move, delete, mkdir, write, gameinfo_metamod, chmod`.
- Tüm yollar sunucu dizinine görelidir; `..` ve mutlak yol reddedilir.
- Yeni tarif eklerken `version` alanını güncelleyin; panel sürüm değişikliğini "güncelleme var" olarak gösterir.

## assets/
- `PanelBridge/`: panelin canlı oyuncu listesi için CounterStrikeSharp eklentisi (kaynak: gpanel deposu `cs2-plugin/PanelBridge`). 5 sn'de bir `persist/panel/players.json`, ayrıca bağlantı/ayrılma/sohbet/harita olaylarını `persist/panel/events-YYYYMMDD.jsonl` dosyasına yazar (IP kaydetmez, 14 gün saklar).
