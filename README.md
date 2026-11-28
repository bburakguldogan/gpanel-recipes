# gpanel tarifleri (recipes)

Oyun paneli için hazır oyun sunucusu tarifleri. Panel bu depoyu okur; yönetici "Tarifler" ekranından içe aktarır,
paketlere atar, müşteri sunucu kurarken tarif seçer. Format: `espor-panel/docs/TARIF_FORMATI.md` (format 1).

| Tarif | Açıklama |
|---|---|
| `cs2-kus` | kus/cs2-modded-server: 20+ mod, !rtv oylaması, harita önekine göre otomatik mod |
| `cs2-deathmatch` | kus, açılışta Deathmatch FFA |
| `cs2-retake` | kus, açılışta Retake |
| `cs2-5v5` | kus, açılışta MatchZy 5v5 |
| `cs2-surf` | kus, açılışta Surf |
| `cs2-vanilla` | Saf CS2 + Metamod + CounterStrikeSharp |

## Kurallar
- Kabuk komutu çalıştıran adım yoktur; yalnız `steamcmd, download (https), extract, copy, move, delete, mkdir, write, gameinfo_metamod, chmod`.
- Tüm yollar sunucu dizinine görelidir; `..` ve mutlak yol reddedilir.
- Yeni tarif eklerken `version` alanını güncelleyin; panel sürüm değişikliğini "güncelleme var" olarak gösterir.
