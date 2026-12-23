# izlek-katman

Tarihi Alanlar haritasındaki bilgi katmanlarının açık verisi (İzlek Süzgeç Haritası telefon sayfası ve SURFER
FİLTRELEME VE İZLEK ÜRETME programı). Telefon sayfası bu dosyaları yalnız katman açılınca indirir, SHA-256 özetini
denetler ve telefonda saklar. Bilgisayar programında aynı veri programla gelir.

| Dosya | İçerik | Kaynak | Lisans |
|---|---|---|---|
| `roma_yollari_tr-b30c0de93e0d.json` | Türkiye'deki Roma yolları: 2079 yol, yaklaşık 41.000 km | Itiner-e, https://doi.org/10.5281/zenodo.17122148 | CC BY 4.0 |
| `antik_yerler_tr-3c2886a4e580.json` | Türkiye'deki antik yer adları: 3346 yer | Pleiades, https://pleiades.stoa.org | CC BY |
| `antik_darphaneler_tr-412d775e32b9.json` | Türkiye'deki antik darphaneler: 526 darphane, 485 işaret (sikkenin basıldığı yer; buluntu yeri değildir) | Nomisma.org, https://nomisma.org | CC BY 3.0 |
| `tarihi_yerler_osm_tr-5c0fe6f3c726.json` | Türkiye'deki tarihi yerler (höyük, nekropol, antik kent, kale, kilise, köprü ve ötekiler): 7.284 yer | © OpenStreetMap katkıcıları, https://www.openstreetmap.org/copyright | ODbL 1.0 |
| `tarihi_yerler_pleiades_tr-d4f2c070daa9.json` | Türkiye'deki antik yerler, tür ve dönemleriyle: 2.464 yer | Pleiades, https://pleiades.stoa.org | CC BY |
| `tarihi_yerler_osm_tr-b60a4765d37a.json` | Türkiye'deki tarihi yerler, tür, dönem, uygarlık: 7.395 yer (1.8.0) | © OpenStreetMap katkıcıları, https://www.openstreetmap.org/copyright | ODbL 1.0 |
| `tarihi_yerler_pleiades_tr-0e88fa11fe31.json` | Antik yerler: 2.606 yer (1.8.0) | Pleiades, https://pleiades.stoa.org | CC BY |
| `tarihi_yerler_dare_tr-13177ac8c418.json` | Roma dönemi yerleri: 2.275 yer (1.8.0) | Digital Atlas of the Roman Empire (Johan Åhlfeldt), https://github.com/johaahlf/dare | Apache 2.0 |
| `tarihi_yerler_oteki_tr-fc06a72315db.json` | Öteki açık kaynaklar: 676 yer (1.8.0) | Syriaca.org; C-Turkey; Rough Cilicia Survey (Open Context); al-Ṯurayyā | CC BY / CC0 (kayıtta yazılı) |
| `tarihi_ek_osm_tr-acb1980a76b9.json` | Eski olduğu doğrulanmamış kayıtlar: 3.656 (1.8.0) | © OpenStreetMap katkıcıları | ODbL 1.0 |
| `tarihi_ek_overture_tr-9a015cada02f.json` | Eski olduğu doğrulanmamış kayıtlar: 1.263 (1.8.0) | Overture Maps Foundation, https://overturemaps.org | CDLA-Permissive 2.0 / Apache 2.0 |
| `tarihi_sinirlar_osm_tr-67c67e65b2cb.json` | Tarihi yerlerin kaynakta çizilmiş alanları: 1.785 (1.8.0) | © OpenStreetMap katkıcıları | ODbL 1.0 |
| `tarihi_yollar_osm_tr-e9ee1a3b0990.json` | Eski yollar: 33 parça (1.8.0) | © OpenStreetMap katkıcıları | ODbL 1.0 |
| `tarihi_yollar_erken_islam_tr-40d5b628ddf5.json` | 9-10. yüzyıl yolları (şematik): 78 parça (1.8.0) | al-Ṯurayyā, https://github.com/althurayya/althurayya.github.io | CC BY 4.0 |
| `iskender_yolu_tr-042b6afa109e.json` | Büyük İskender'in Anadolu yolu: 36 durak (1.8.0) | Konumlar Pleiades; sıra ve notlar Arrianos, İskender'in Seferi 1-2 | CC BY |
| `tarihi_yerler_osm_tr-e6840f0387ad.json` | Türkiye'deki tarihi yerler, tür, dönem, uygarlık: 7.391 kayıt (1.9.0, düzeltilmiş) | © OpenStreetMap katkıcıları, https://www.openstreetmap.org/copyright | ODbL 1.0 |
| `tarihi_yerler_pleiades_tr-dc11935b2c31.json` | Antik yerler: 2.588 kayıt (1.9.0, düzeltilmiş) | Pleiades, https://pleiades.stoa.org | CC BY |
| `tarihi_yerler_dare_tr-0b86434ebd17.json` | Roma dönemi yerleri: 2.275 kayıt (1.9.0, düzeltilmiş) | Digital Atlas of the Roman Empire (Johan Åhlfeldt), https://github.com/johaahlf/dare | Apache 2.0 |
| `tarihi_yerler_oteki_tr-48356a6649c6.json` | Öteki açık kaynaklar: 676 kayıt (1.9.0, düzeltilmiş) | Syriaca.org; C-Turkey; Rough Cilicia Survey (Open Context); al-Ṯurayyā | CC BY / CC0 (kayıtta yazılı) |
| `tarihi_ek_osm_tr-689798bbca74.json` | Eski olduğu doğrulanmamış kayıtlar: 3.654 kayıt (1.9.0, düzeltilmiş) | © OpenStreetMap katkıcıları | ODbL 1.0 |
| `tarihi_ek_overture_tr-5f11d2ab4ce0.json` | Eski olduğu doğrulanmamış kayıtlar: 1.260 kayıt (1.9.0, düzeltilmiş) | Overture Maps Foundation, https://overturemaps.org | CDLA-Permissive 2.0 / Apache 2.0 |

Dosya adının sonundaki 12 karakter, dosyanın SHA-256 özetinin başıdır. Veri değişirse yeni adla eklenir; eski dosyalar
silinmez, eski telefon sayfaları çalışmayı sürdürür.

İşlem adımları, girdi dosyalarının özetleri ve uyarılar `KAYNAKLAR.txt` dosyasındadır.

Bu veri yalnız bilgi içindir; sit alanı sınırı değildir. Arkeolojik ve sit alanlarında izinsiz kazı, sondaj ve dedektör
kullanımı 2863 sayılı Kanun'a göre suçtur.

Bu depoda yalnız bu açık veri vardır; program kodu ya da anahtar yoktur.
