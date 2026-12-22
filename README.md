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

Dosya adının sonundaki 12 karakter, dosyanın SHA-256 özetinin başıdır. Veri değişirse yeni adla eklenir; eski dosyalar
silinmez, eski telefon sayfaları çalışmayı sürdürür.

İşlem adımları, girdi dosyalarının özetleri ve uyarılar `KAYNAKLAR.txt` dosyasındadır.

Bu veri yalnız bilgi içindir; sit alanı sınırı değildir. Arkeolojik ve sit alanlarında izinsiz kazı, sondaj ve dedektör
kullanımı 2863 sayılı Kanun'a göre suçtur.

Bu depoda yalnız bu açık veri vardır; program kodu ya da anahtar yoktur.
