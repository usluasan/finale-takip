# Finale Takibi — Sürümler

Bu dosya sürüm geçmişidir: hangi sürümde ne var, hangi commit'ler o sürüme ait ve o sürüme nasıl dönülür.
Yeni sürüm EN ALTA eklenir. Güncel sürüm ayrıca `SURUM` dosyasında tek satır olarak durur.

## Sürüm numarası nasıl okunur

`vBÜYÜK.ORTA.KÜÇÜK Kodad` — örnek: `v0.1.0 Heisenberg`

| Basamak | Ne zaman artar | Kodad |
|---|---|---|
| KÜÇÜK (v0.1.**1**) | Hata düzeltme, küçük görünüm düzeltmesi, belge | Aynı kalır |
| ORTA (v0.**2**.0) | Yeni özellik, yeni ekran, yeni modül | Yeni bilim insanı |
| BÜYÜK (v**1**.0.0) | Veri yapısı değişimi, geriye uyumsuz değişiklik, büyük dönüm noktası | Yeni bilim insanı |

Kodadlar ünlü bilim insanlarının soyadlarıdır. Her git etiketi (`v0.1.0`) GitHub'da "Releases" sayfasında da görünür.
Not: claude.ai artifact'ının kendi sayacı ("sürüm 56") ayrıdır; hangi artifact sürümüne denk geldiği her sürümde yazılır.

## Bir şeyi bulmak ve geri dönmek

Tüm komutlar `~/Projects/finale-takip` klasöründe çalıştırılır.

| Amaç | Komut |
|---|---|
| Sürümleri listele | `git tag -n1` |
| Commit geçmişini kısa gör | `git log --oneline` |
| Bir kaydın (ör. C021) commit'ini bul | `git log --grep=C021` |
| Bir commit'te ne değişti | `git show <commit>` |
| İki sürüm arasında ne değişti | `git diff v0.1.0 v0.2.0 --stat` |
| Eski sürüme sadece bakmak | `git switch --detach v0.1.0` (geri gelmek için: `git switch main`) |
| Tek bir commit'i geri almak (geçmişi silmeden) | `git revert <commit>` |

Geri alma her zaman `git revert` ile yapılır; geçmiş silinmez (`git reset --hard` ve zorla push kullanılmaz).
Veri (`veri/finale.db`) git'te olmadığı için sürüm değiştirmek veriyi geri almaz; veri yedeği ayrıca `veri/` klasörü kopyalanarak alınır.

---

## v0.1.0 Heisenberg — 13 Ekim 2026

İlk sürüm. claude.ai artifact **sürüm 56** + bağımsız uygulama paketi (pkg1).

**İçerik**
- Sayfa: kredi takibi, gelen/giden fatura, nakit akışı, kâr/zarar, düzenli giderler, personel masrafları ve onay, cariler, özgeçmişler, sözleşmeler, banka, kredi kartları, iki şirket seçici, roller, takım lideri kapsamı, mobil ve kenar menü görünümü.
- Bağımsız paket: `server/` (Node 22.5+, node:sqlite, REST + SSE), `web/shim.js`, `desktop/` (Electron), Docker ve başlatma betikleri.
- Altyapı: `build.py`, `CLAUDE.md`, sürüm ve commit kuralları, bu dosya.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `defa23f` | C001–C014 | İlk yükleme: zip'teki 28 dosya |
| `c16b496` | C015, C016 | `CLAUDE.md` kalıcı kurallar |
| `d4bd206` | C017 | `build.py` ve OKU-BENI build bölümü |
| `f3f6582` | C018, C019 | `desktop/package-lock.json` |
| `93ab87b` | C020 | Repo adresi belgelere işlendi |
| `4ba2c41` | C022 | `.claude/launch.json` (önizleme için sunucu başlatma ayarı) |
| `fb377b1` | C021 | Sürüm sistemi, `SURUMLER.md`, `SURUM` — **`v0.1.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi: sunucu gerçek veriyle açıldı; 17 ekranın tamamı hatasız yüklendi; veri sayıları doğru (12 kredi, 2 cari, 2 şirket, 2 kullanıcı); Word önizleme; yerel xlsx; `build.py` çıktısı bayt bayt aynı.
- Test edilmedi: kayıt ekleme/düzenleme/silme, Excel'e aktar, dosya yükleme, PDF önizleme, OCR, parola ile giriş ve roller, mobil görünüm, Electron, Docker.

**Bilinen eksikler ve açıklar**
- Banka bakiyesi ve kart ödemeleri nakit akışına bağlı değil.
- Roller yalnızca arayüzde; `APP_KEY` bilen tüm veriyi okur/yazar.
- Giriş çerezi anahtarın kendisini saklıyor; giriş denemesi sınırı yok.
- Başlatma dosyalarındaki yer tutucu anahtarlar değiştirilmezse sunucu onlarla açılır.
- Kullanıcı parolaları tek tur SHA-256 ile özetleniyor.
- "Claude ile fiş/fatura oku" bağımsız pakette yok; haftalık kredi maili hâlâ claude.ai verisini okuyor.

**Etiketten sonraki belge düzeltmeleri** (yeni sürüm sayılmaz)

| Commit | Kayıt | Ne |
|---|---|---|
| `62ced6d` | C023 | Yalnızca kayıt dosyaları değişti; tablo düzeltmesi bir betik hatası yüzünden bu commit'e GİRMEDİ |
| C024 commit'i (`git log --grep=C024`) | C024 | Commit tablosuna gerçek commit kodları yazıldı (C023'ün eksiğini tamamlar) |

---

## v0.2.0 Curie — 13 Ekim 2026

Yeni modül: **Aktiviteler** (danışman efor girişi). claude.ai artifact'ı güncellenmedi; canlı sayfa hâlâ **sürüm 56**, bu sürüm yalnızca bağımsız uygulamada var.

**İçerik**
- Aktivite girişi: danışman, tarih, proje, tür, modül, talep no, çalışma yeri, saat, açıklama, faturalanabilir. Adam/gün = saat ÷ projenin "1 adam/gün kaç saat" değeri (varsayılan 8).
- İç onay: onay yetkisi olmayan rolün girdiği kayıt "onay bekliyor" olur; yönetici onaylar, neden yazarak reddeder, onayı geri alır, hepsini birden onaylar.
- Projeler: müşteri carisi, faturalama birimi (adam/gün, saat, faturalanmaz), birim ücret, para birimi, KDV, durum.
- Faturalama: seçilen ayda proje bazında onaylı tutar; "Fatura taslağı oluştur" Giden faturalar'a numarasız kayıt açar ve aktiviteleri kilitler. Dövizli projede kur elle girilir, fatura TL yazılır.
- Excel'e aktarma, Özet'te onay uyarısı, Ayarlar > Listeler'de aktivite türleri ve modüller.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `b97746c` | C027 | Aktiviteler sekmesi |
| C028 commit'i (`git log --grep=C028`) | C028 | Sürüm v0.2.0 Curie — **`v0.2.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi (boş test veritabanında): proje ve aktivite ekleme, doğrulamalar, personel girişi ve onay akışının tamamı, TL ve EUR fatura taslağı, taslak silinince aktivitenin serbest kalması, Excel içeriği, 18 sekmenin hatasız açılması, mobil genişlik.
- Test edilmedi: gerçek veriyle açılış, claude.ai artifact'ı, ekip lideri kapsamı, birden çok şirket, Electron, Docker.

**Bilinen eksikler**
- Rolleri Ayarlar'da daha önce kaydettiyseniz "Aktiviteler" sekmesi yönetici dışındaki rollere elle işaretlenmelidir.
- Onay ve kilit yalnızca arayüzde; sunucuda yetki kontrolü yok (v0.1.0'daki genel eksikle aynı).
- Fatura miktarı 2 ondalığa yuvarlanır (12,5 saat = 1,56 adam/gün).
- Müşteri onayı izlenmez; projeye danışman ataması yok (her danışman tüm aktif projeleri görür); resmî tatil takvimi yok.
- v0.1.0'daki eksikler sürüyor.

---

## v0.3.0 Feynman — 13 Ekim 2026

Aktiviteler modülü, şirketin SAP'deki aktivite programları (ZFNL_AKTIVITE_YONETIMI, ZFNL_AKTIVITE_RAPOR) örnek alınarak genişletildi. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- Faturalama tipi (Ayarlar'da düzenlenir: kod, ad, kural), faturalama durumu ve faturalanmama nedeni.
- Efor statüsü: Eforlanacak, Proje kapsamında, Danışmanda bekliyor, Eforlanmayacak. Yalnızca onaylı ve "Eforlanacak" kayıtlar fatura taslağına girer.
- İş durumu (iptalde neden zorunlu) ve iş statüsü.
- Efor statüsü filtresi, Excel'de yeni sütunlar, projede varsayılan faturalama tipi.
- Onay akışı değişmedi; "Danışmanda bekliyor" kayıt onaylanınca "Eforlanacak" olur.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `321c639` | C029 | Faturalama tipi, efor statüsü, iş durumu, iş statüsü |
| C030 commit'i (`git log --grep=C030`) | C030 | Sürüm v0.3.0 Feynman — **`v0.3.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi (boş test veritabanında): tip kuralları ve alan görünürlüğü, zorunlu nedenler, tip 05 onay akışı, efor filtresi, eski kayıtların gösterimi, fatura tablosu, Excel sütunları, tip adı kaydı.
- Test edilmedi: gerçek veri, claude.ai artifact'ı, ekip lideri kapsamı, Electron, Docker.

**Bilinen eksikler**
- Faturalama tipi adları "Tip 01–07" olarak geliyor; iş durumu ve iş statüsü listeleri tahmini. Ayarlar'dan gerçek değerler yazılmalı.
- SAP'de olup henüz olmayanlar: ayrı faturalanacak efor (saat + gün), çalışılan / faturalanacak müşteri ayrımı, PYP öğesi, faturalanacak danışman, müşteri danışmanı, ek açıklama, aktivite numarası, danışmanın danışmanı onaylaması.
- v0.2.0'daki eksikler sürüyor.

---

## v0.3.1 Feynman — 14 Ekim 2026

Görünüm güncellemesi: marka rengi koyu yeşilden turkuaza geçti (Claude Design tuvalinde seçildi). Yeni özellik yok. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `a0774fc` | C031 | Marka rengi turkuaz, uygulama simgesi |
| C032 commit'i (`git log --grep=C032`) | C032 | Sürüm v0.3.1 — **`v0.3.1` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi: test sunucusunda açık ve koyu temada Aktiviteler sekmesi.
- Test edilmedi: gerçek veri, Electron, Docker.

**Bilinen eksikler**
- Finale tasarım sistemi (claude.ai) hâlâ eski yeşil renklerde.
- Birincil düğme degradesinin açık ucunda beyaz yazı 3,68:1 (eskisi 3,96:1).

---

## v0.4.0 Noether — 15 Ekim 2026

Aktiviteler: Claude Design tuvalindeki haftalık şerit ve telefondan hızlı giriş; SAP'deki aktivite programından kalan alanlar. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- Haftalık şerit (Pzt–Cum, 8 saate göre halka, önceki haftalar) ve 640px altında sade hızlı giriş.
- Proje kodu, fatura müşterisi, PYP öğeleri, müşteri danışmanı; aktivitede PYP, faturalanacak danışman, faturalanacak efor (saat + ek gün), ek açıklama, aktivite numarası.
- Fatura taslağı faturalanacak efordan ve fatura müşterisine kesilir.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `1e55f4e` | C033 | Haftalık şerit ve telefondan hızlı giriş |
| `f7d7de6` | C034 | SAP alanları |
| C035 commit'i (`git log --grep=C035`) | C035 | Sürüm v0.4.0 Noether — **`v0.4.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi (test sunucusunda): şerit ve hafta geçişi, mobilde hızlı giriş ve doğrulama, SAP alanlarının tamamı, efor hesabı, fatura taslağı, Excel.
- Test edilmedi: gerçek veri, personel rolüyle giriş, Electron, Docker.

**Bilinen eksikler**
- SAP'deki gibi faturalanacak danışman için ikinci kayıt açılmaz; tek kayıtta alan olarak tutulur.
- Eski aktivitelerin numarası yoktur.
- Haftalık şerit resmî tatilleri bilmez.

---

## v0.4.1 Noether — 20 Ekim 2026

Sunucuya çıkış hazırlığı: güvenlik düzeltmeleri ve `https://apps.finale.com.tr/finale/` alt yolunda yayın. Yeni özellik yok. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- Oturum çerezi artık anahtarın kendisi değil, rastgele kod (`sessions` tablosu eklendi; eski veriye dokunmaz). Eski çerezler geçersiz: herkes bir kez yeniden anahtar girer.
- Hatalı anahtar sınırı (IP başına 15 dakikada 10), zayıf/yer tutucu anahtarla açılmama, riskli yüklenen dosyaların indirme olarak sunulması.
- Göreli yollar (uygulama kökte ve alt yolda çalışır), üretim Dockerfile'ı, `deploy/` (Compose, NPM bloğu, kurulum rehberi).
- GRIN oturumuyla ortak sunucu planı: ayrı gateway yok, NPM'deki tek kayda iki yol bloğu (`~/Projects/ortak-sunucu/CALISMA-NOTU.md`).

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `cb0cf44` | C037 | Güvenlik: oturum çerezi, deneme sınırı, anahtar denetimi |
| `15200e5` | C038 | Alt yolda yayın ve sunucu kurulum dosyaları |
| C039 commit'i (`git log --grep=C039`) | C039 | Sürüm v0.4.1 — **`v0.4.1` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi (yerel Docker, NPM taklidi): güvenlik kontrollerinin tamamı, imaj ve healthcheck, gerçek verinin kopyasıyla ilk açılış, `/finale/` alt yolu, giriş, SSE, tarayıcıda 18 sekme, GRIN yolu çapraz kontrolü, kapalı upstream'de nginx'in ayakta kalması.
- Canlı (20 Ekim 2026, sunucuda): https://apps.finale.com.tr/finale/ yayında; dışarıdan HTTPS ile sayfa, varlıklar, sağlık 200, anahtarsız API/SSE 401, /finale → 308, http → https doğrulandı; GRIN oturumu da bağımsız olarak doğruladı.
- Canlıda tarayıcıdan giriş: Hasan giriş yaptı, sunucuda sahip oturumu doğrulandı (20 Ekim 2026).
- Test edilmedi: canlıda kayıt ekleme/düzenleme, dosya yükleme, ekip üyesi (APP_KEY) girişi, Electron'un yeni adresle çalışması.

**Bilinen eksikler**
- ~~Sunucu saati ~36 dk geri~~ — 20 Ekim 2026'da düzeltildi (NTP: time.cloudflare.com, tr.pool.ntp.org; Hasan'ın sudo'suyla, GRIN oturumu tespit etti).
- Roller hâlâ yalnızca arayüzde; deneme sınırı bellekte (yeniden başlatmada sıfırlanır).
- `app.finale.com.tr` için DNS kaydı yok.

---

## v0.5.0 Turing — 20 Ekim 2026

Giriş artık **kullanıcı adı + şifreyle**; doğrulamayı sunucu yapıyor. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**; oradaki davranış değişmez).

**İçerik**
- "Sunucu giriş anahtarı" ekranı ve "Uygulama sahibi olarak parolasız gir" kaldırıldı; herkes kendi hesabıyla girer.
- Şifre özetleri hiçbir yanıtta tarayıcıya gönderilmez; yeni özetler scrypt, eskiler ilk girişte otomatik yükseltilir.
- Şifre en az 8 karakter; şifre değişince diğer cihazlardaki oturumlar kapanır; pasifleşen kullanıcının oturumu hemen kapanır.
- Acil durum: sunucuda `server/kullanici.js` ile şifre sıfırlama (bkz. `deploy/DEPLOY.md`).
- `APP_KEY` kaldırıldı; `ADMIN_KEY` yalnızca acil durum betikleri için.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `121e287` | C044 | Kullanıcı adı + şifreyle giriş, doğrulama sunucuda |
| `948c1cc` | C045 | Belgeler ve başlatma dosyaları |
| C046 commit'i (`git log --grep=C046`) | C046 | Sürüm v0.5.0 Turing — **`v0.5.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi (gerçek veri kopyası + test kullanıcıları, yerel): giriş/hatalı giriş/deneme sınırı, eski özetin yükseltilmesi, özet sızıntısı olmaması, şifre değiştirme, oturum kapanmaları, tarayıcıda form → uygulama → çıkış, acil durum aracı.
- Test edilmedi: yöneticinin verdiği geçici şifreyle ilk girişte zorunlu şifre değiştirme (mustChange), claude.ai artifact.

**Bilinen eksikler**
- Roller hâlâ yalnızca arayüzde: giriş yapan her kullanıcı teknik olarak tüm veriyi okuyabilir (sıradaki sürüm).
- Mevcut kısa şifreler (8'den az) bir sonraki değişikliğe kadar çalışır.
- Güncellemeden sonra herkes bir kez yeniden giriş yapar.

---

## v0.6.0 Lovelace — 21 Ekim 2026

Personel masraflarında **masrafı müşteriye fatura etme** işareti. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- Masraf girişinde "Müşteriye fatura edilecek" kutusu; işaretlenince proje seçilir, fatura müşterisi projeden gelir (projede ayrı fatura müşterisi varsa o).
- Listelerde (masraf kayıtları, Masraflarım, onay bekleyenler) "Fatura: müşteri · proje" etiketi; Excel'de üç yeni sütun.
- Personel kendi masrafını girerken işaretleyebilir; onaylayan düzenleyebilir.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| C048 commit'i (`git log --grep=C048`) | C048 | Masrafı müşteriye fatura etme |
| C049 commit'i (`git log --grep=C049`) | C049 | Sürüm v0.6.0 Lovelace — **`v0.6.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi (gerçek veri kopyası + test projeleri): yönetici ve personel akışı, müşteri seçimi, doğrulama, düzenleme, etiketler, onay listesi.
- Test edilmedi: Excel dosya içeriği, claude.ai artifact.

**Bilinen eksikler**
- Fatura edilecek masraflardan otomatik fatura taslağı oluşturulmuyor (yalnız işaretleme ve raporlama).
- Toplu masraf yükleme (Excel yapıştırma) bu alanları almıyor.
- v0.5.0'daki eksikler sürüyor (roller sunucuda kontrol edilmiyor).

---

## v0.7.0 Hopper — 21 Ekim 2026

**CV'yi Finale formatına çevirme.** claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- CV yüklenince orijinal kaydedilir, onay ekranı açılır; yapay zekâ (Claude, `claude-opus-5-5`) alanları doldurur (PDF, görsel, Word).
- Kullanıcı alanları düzeltir, proje ekler/siler/sıralar; "Finale PDF oluştur ve kaydet" ile Finale şablonundaki PDF ana CV olur.
- Orijinal dosya değişiklik geçmişinde "Orijinal" düğmesiyle açılır; "Orijinal kalsın" ile çevirmeden bırakılabilir.
- Sunucu: `/api/cv/durum`, `/api/cv/ayikla`, `/api/cv/pdf`; tek bağımlılık `@anthropic-ai/sdk` 0.131.0; Docker imajında Chromium.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `429e0fd` | C051 | CV'yi yapay zekâ ile Finale formatına çevirme |
| `dd0f894` | C052 | Kurulum notları |
| C053 commit'i (`git log --grep=C053`) | C053 | Sürüm v0.7.0 Hopper — **`v0.7.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi: sahte Claude API ile istek/yanıt; tarayıcıda yükleme → onay → düzenleme → PDF → geçmişte orijinal; PDF önizleme; Docker imajında Chromium ile PDF ve SDK.
- Test edilmedi: gerçek Claude API çağrısı ve ayıklama kalitesi (anahtar gerekiyor), canlı sunucu.

**Bilinen eksikler**
- Yapay zekâ için sunucuya `ANTHROPIC_API_KEY` eklenmeli; yoksa alanlar elle doldurulur.
- Eski .doc (Word 97-2003) dosyalarının içeriği okunamaz; alanlar elle doldurulur.
- Docker imajı Chromium yüzünden ~1,4 GB.
- CV başına yapay zekâ maliyeti oluşur; kullanım sınırı yok.

---

## v0.8.0 Meitner — 21 Ekim 2026

**Personel masraflarında iki aşamalı onay.** claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- Personel → ekip lideri ("Onayla, muhasebeye gönder") → muhasebe (son onay). Lideri olmayanın masrafı doğrudan muhasebeye gider.
- Son onaycı: onay yetkisi olan ve herkesin kayıtlarını gören roller; ekip lideri yalnız kendi ekibini görür.
- Her aşamada nedenli ret; personel masrafın aşamasını görür; onaycılar başka aşamada bekleyenleri bilgi olarak görür.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `1bff8a0` | C055 | İki aşamalı masraf onayı |
| C056 commit'i (`git log --grep=C056`) | C056 | Sürüm v0.8.0 Meitner — **`v0.8.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi: test rolleriyle personel → lider → muhasebe akışı, lideri olmayan personel, görünürlük, ret.
- Test edilmedi: canlı sunucudaki gerçek rol ayarları, lider aynı zamanda son onaycıysa.

**Ayar gereği (Ayarlar > Kullanıcılar ve roller)**
- Muhasebe rolü: onay yetkisi açık, "Herkesin kayıtları".
- Ekip lideri rolü: "Kendi kayıtları + ekibindekilerin kayıtları"; onay yetkisi kapalı da olabilir.
- Her personelin "Lider" alanına ekip lideri seçilmeli.

---

## v0.8.1 Meitner — 21 Ekim 2026

Düzeltme (v0.8.0 canlıya alınmadan): ekibini göremeyen bir roldeki lider (ör. rolü "Personel") masraf onayını tıkamaz; masraf doğrudan muhasebeye gider.

| Commit | Kayıt | Ne |
|---|---|---|
| `090231d` | C057 | Ekibini göremeyen lider |
| C058 commit'i (`git log --grep=C058`) | C058 | Sürüm v0.8.1 — **`v0.8.1` etiketi bu commit üzerinde** |

- Test edildi: canlıdaki rol yapısının taklidi. Test edilmedi: canlı sunucu (kurulum bu sürümle).

---

## v0.8.2 Meitner — 21 Ekim 2026

Düzeltme: konteyner `init: true` ile çalışır; CV PDF üretiminde açılan Chromium alt süreçleri temizlenir (canlıda zombi süreç birikmesi görülmüştü). İmaj içeriği v0.8.1 ile aynı.

| Commit | Kayıt | Ne |
|---|---|---|
| `23413ef` | C059 | Zombi süreç düzeltmesi |
| C060 commit'i (`git log --grep=C060`) | C060 | Sürüm v0.8.2 — **`v0.8.2` etiketi bu commit üzerinde** |

---

## v0.9.0 Pauling — 2 Kasım 2026

Role bağlı personel görünürlüğü ve iki dilli CV. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- Personel kendini, ekip lideri kendisi + bağlı personeli, muhasebe ve yönetici herkesi görür (masraf ve Özgeçmişler); Ayarlar > Roller'e bağlı.
- Masraf okuma sunucuda da role göre süzülür. Toplu masraf yükleme yalnız son onaycılarda.
- Personel başına Türkçe ve İngilizce CV; Finale dönüştürme seçilen dilde.

**Commit'ler**

| Commit | Kayıt | Ne |
|---|---|---|
| `ec41a56` | C062, C063 | Görünürlük ve iki dilli CV |
| C064 commit'i (`git log --grep=C064`) | C064 | Sürüm v0.9.0 Pauling — **`v0.9.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi: test rolleriyle sunucu yanıtı, lider ve personel ekranları, İngilizce CV ve PDF.
- Test edilmedi: gerçek yapay zekâ (sunucuda anahtar yok).

**Bilinen eksikler**
- Sunucu rol kontrolü yalnız masraf okumada; yazma ve diğer koleksiyonlar hâlâ arayüzde.
- Kullanıcı adı personel kartı adıyla eşleşmeyenler kendi CV'lerini göremez (kart adı düzeltilmeli).

---

## v0.10.0 Franklin — 2 Kasım 2026

Aktivite raporunda çoklu seçim; Excel'e aktar düzeltmesi. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

**İçerik**
- Danışman ve proje filtreleri çoklu seçim; liste, Excel ve onay bekleyenler aynı filtreyi kullanır.
- Onay bekleyenlerde Excel ve "Listelenenleri onayla".
- Düzeltme: bağımsız uygulamada Excel'e aktar ilk paketten beri dosya üretmiyordu.

| Commit | Kayıt | Ne |
|---|---|---|
| `4f0a7f9` | C066 | Excel'e aktar düzeltmesi |
| `b2f0364` | C067 | Çoklu seçimli aktivite raporu |
| C068 commit'i (`git log --grep=C068`) | C068 | Sürüm v0.10.0 Franklin — **`v0.10.0` etiketi bu commit üzerinde** |

**Test durumu**
- Test edildi: 18 test aktivitesiyle filtreler, toplu onay, Excel içerikleri. Test edilmedi: gerçek veri, telefon görünümü.

---

## v0.11.0 Bohr — 2 Kasım 2026

Açılışta rolüne göre kutulu **Ana sayfa**. claude.ai artifact'ı güncellenmedi (hâlâ **sürüm 56**).

| Commit | Kayıt | Ne |
|---|---|---|
| `b2b51aa` | C070 | Ana sayfa |
| C071 commit'i (`git log --grep=C071`) | C071 | Sürüm v0.11.0 Bohr — **`v0.11.0` etiketi bu commit üzerinde** |

- Test edildi: üç rolle kutular, geçişler, telefon genişliği. Test edilmedi: gerçek veri, açık tema.

---

## v0.11.1 Bohr — 2 Kasım 2026

Ekip lideri onayladığı masrafları göremiyordu: **Onayladığınız masraflar** bölümü eklendi.

| Commit | Kayıt | Ne |
|---|---|---|
| `d76fe43` | C073 | Onayladığınız masraflar |
| C074 commit'i (`git log --grep=C074`) | C074 | Sürüm v0.11.1 Bohr — **`v0.11.1` etiketi bu commit üzerinde** |

- Test edildi: yerel test verisiyle lider ve muhasebe görünümü. Test edilmedi: canlıda sbuyrucu ile.

---

## v0.11.2 Bohr — 2 Kasım 2026

Masraf kayıt listesi tüm durumları gösterir; personel filtresi onay listelerini de süzer.

| Commit | Kayıt | Ne |
|---|---|---|
| `e5bfb83` | C076 | Kayıt listesi ve filtre |
| C077 commit'i (`git log --grep=C077`) | C077 | Sürüm v0.11.2 Bohr — **`v0.11.2` etiketi bu commit üzerinde** |

- Test edildi: yerel test verisiyle muhasebe ve lider. Test edilmedi: canlıda gerçek hesapla.

---

## v0.11.3 Bohr — 2 Kasım 2026

Onay bekleyen masraflar her ayda listede; masraf tabloları ekrana sığar; sayfa genişliği 1600 piksel.

| Commit | Kayıt | Ne |
|---|---|---|
| `953e359` | C079 | Liste ve ekran düzeni |
| C080 commit'i (`git log --grep=C080`) | C080 | Sürüm v0.11.3 Bohr — **`v0.11.3` etiketi bu commit üzerinde** |

- Test edildi: yerel test verisiyle 1000 piksel genişlikte. Test edilmedi: canlıda gerçek hesapla, diğer sayfaların yeni genişliği.

---

## v0.11.4 Bohr — 3 Kasım 2026

Açılışta varsayılan olarak tüm şirketler; son seçim hatırlanmaz.

| Commit | Kayıt | Ne |
|---|---|---|
| `3f58753` | C082 | Varsayılan tüm şirketler |
| C083 commit'i (`git log --grep=C083`) | C083 | Sürüm v0.11.4 Bohr — **`v0.11.4` etiketi bu commit üzerinde** |

- Test edildi: yerel test verisiyle iki şirketli ve tek şirketli kullanıcı. Test edilmedi: canlıda gerçek hesapla.

---

## v0.11.5 Bohr — 3 Kasım 2026

Kullanıcı ve şirket kontrolleri üst çubukta.

| Commit | Kayıt | Ne |
|---|---|---|
| `21e9f12` | C085 | Üst çubuk |
| C086 commit'i (`git log --grep=C086`) | C086 | Sürüm v0.11.5 Bohr — **`v0.11.5` etiketi bu commit üzerinde** |

- Test edildi: yerel test verisiyle masaüstü ve telefon. Test edilmedi: canlıda gerçek hesapla, açık tema.

---

## v0.11.6 Bohr — 11 Kasım 2026

Masraf sekmesinde filtreli "Excel'e aktar".

| Commit | Kayıt | Ne |
|---|---|---|
| `2cf855f` | C088 | Masraf sekmesinde filtreli Excel'e aktar |
| `5f5d820` | C089 | Önizlemeye test verisiyle çalışan sunucu ayarı |
| C090 commit'i (`git log --grep=C090`) | C090 | Sürüm v0.11.6 Bohr — **`v0.11.6` etiketi bu commit üzerinde** |

- Test edildi: yerel test sunucusunda muhasebeci test kullanıcısıyla (tüm aylar, ay süzgeci, genel dışa aktarım değişmedi). Test edilmedi: canlıda gerçek muhasebeci hesabıyla, telefonda.

---

## v0.11.7 Bohr — 30 Kasım 2026

Aktivite özetinde faturalanacak ve onay bekleyen saat düzeltildi; aktivite tabloları bilgisayar ekranına sığar.

| Commit | Kayıt | Ne |
|---|---|---|
| `e6e2e09` | C092 | Özet kartları, danışman ve Faturalama tablosunda faturalanacak saat |
| `40cce9e` | C093 | Aktivite tabloları ekrana sığar |
| C094 commit'i (`git log --grep=C094`) | C094 | Sürüm v0.11.7 Bohr — **`v0.11.7` etiketi bu commit üzerinde** |

- Test edildi: geçici veritabanında 230 / 264 örneği, filtre, farklı faturalanacak danışman, onay sonrası toplamlar; 1280 ve 1366 piksel genişlik. Test edilmedi: canlıdaki gerçek veri, ekip lideri ve personel rolüyle giriş, 901-1279 piksel arası.

---

## v0.11.8 Bohr — 30 Kasım 2026

Aktivite özeti onay listesinin üstünde; uzun listeler bilgisayarda kendi içinde kayar.

| Commit | Kayıt | Ne |
|---|---|---|
| `3050e95` | C096 | Özet üstte, uzun listeler kendi içinde kayar |
| C097 commit'i (`git log --grep=C097`) | C097 | Sürüm v0.11.8 Bohr — **`v0.11.8` etiketi bu commit üzerinde** |

- Test edildi: 905 bekleyen kayıtla yönetici, ekip lideri ve personel; telefonda yönetici. Test edilmedi: canlıdaki gerçek veri.
