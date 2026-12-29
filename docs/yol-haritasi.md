# awCELL yol haritası

Kullanıcının istekleri ve öneriler tarihiyle buraya yazılır; kullanıcı açıkça istemeden uygulanmaz.

## Play Console önerileri (2026-12-29, üretim sürüm kontrol panelinden; öneri, kodlanmadı)

Kullanıcı: "diğer uygulamalarda da buna benzer öneriler varsa dikkate alalım gerekli olanları". Yayını
engellemiyorlar; kullanıcı istemeden uygulanmaz. Kilitlenme ve ANR yok.
- **Kenardan kenara ekran (Android 15, SDK 35+):** Play `EdgeToEdge.enable()` çağırmayan her uygulamaya bu uyarıyı
  veriyor. Uygulama Capacitor 8 (hedef SDK 36); Capacitor'ın SystemBars'ı içeriği sistem çubuklarının dışında
  tutuyor, telefonda çubuk altında kalan içerik görülmedi. Değerlendirme: şimdilik gerekli değil; Android 15+ bir
  cihazda (çentikli, gezinme çubuklu) bir kez bakılmalı.
- **R8 (minify) kapalı:** isteğe bağlı; paketin çoğu web dosyası olduğundan kazanç küçük, Capacitor eklentileri için
  keep kuralları ve cihazda deneme gerekir. Değerlendirme: gerekli değil.

## Debian paketi ve lintian (2026-12-28, kullanıcı isteği: drAW'daki düzeltmeler drAW2D, drAW3D, awPDF, awDOC ve awCELL'e de)

drAW'da yapılanın aynısı (Pardus Yazılım Merkezi başvurusu hazırlığı; bkz. drAW `docs/yol-haritasi.md`).
- `lintian` (Debian trixie, Docker'da) resmî 1.1.5 deb'inde: E boş kısa açıklama, telif dosyası yok, libc6 bağımlılığı
  yok, çalıştırılabilir `.so` dosyaları, soyulmamış `libvulkan.so.1`; ayrıca Electron'dan gelen `dir-or-file-in-opt` ve
  `embedded-library`.
- Düzeltmeler (`package.json` `build`): `deb.fpm` ile Türkçe kısa ve uzun açıklama (Play'de ve web'de yayında olduğu
  yazılı); `build/linux/copyright` (DEP-5; MIT, Electron/Chromium lisanslarının yeri; iletişim Adem VAROL
  <ademvarol@madematik.com>) → `/usr/share/doc/awcell/copyright`; `deb.depends`'e `libc6`;
  `scripts/after-pack-linux.cjs` (afterPack, yalnız Linux; drAW, drAW2D, drAW3D, awPDF, awDOC, awCELL'de aynı dosya):
  uygulama klasöründen grup/herkes yazma iznini kaldırır, `.so` dosyalarını 0644 yapıp soyar; `files`'a
  `!node_modules/@capacitor/**` (Capacitor yalnız Android'de, `dist/`'e zaten gömülü).
- awCELL'de LICENSE dosyası yoktu (`package.json`'da MIT yazıyordu): kardeşlerinkiyle bayt bayt aynı MIT metni
  eklendi, README'ye "Lisans" bölümü kondu (kullanıcı isteği 2026-12-28).
- Sonra: yalnız Electron'un iki hatası kalır (`/opt`'a kurulum, gömülü Chromium kitaplıkları). Kullanıcı kararı
  (2026-12-28): olduğu gibi kalır; Pardus deposundaki ~32 Electron uygulaması da böyle. Paketlenmiş uygulama
  denetlendi (açılış, temel işlevler).
- Bir sonraki sürümle GitHub paketlerine girer.

## Araç çubuğunu gruplama (2026-11-10, kullanıcı isteği)

**Uygulandı (2026-11-10).** Çubukta 13 öğe (bölünmüş düğmelerle 15 düğme). Kod: `index.html` `#control-panel`,
`app.js` "ARAÇ ÇUBUĞU GRUPLARI" (`setupToolbarGroups`, `fitToolbar`, `updateToolbarGroupState`), `style.css`
"Araç çubuğu grupları". Eski kaydırma okları, ayrı kenarlık penceresi ve "Diğer biçimler" penceresi kalktı;
renkler Yazı grubunda kutucuk, sayı biçimleri Sayı biçimi grubunda liste oldu (iç içe pencere yok).
Varsayılan seçenek (sola hizala, dikey orta) ana düğmeyi basılı göstermez. Satır/Sütun grubunda seçim
yokken "Önce satır numarasına dokunun" ipucu çıkar. Tarayıcıda 1400, 520 ve 380 piksel genişlikte denendi;
gerçek tahtada denenmedi.

**Sorun:** Araç çubuğunda 13 kümede 39 düğme var. Dar ekranda çubuk kayıyor; soldaki "‹" kaydırma düğmesi Geri Al
simgesinin üstüne biniyor. Bu işlevlerin hepsi üstteki Biçim, Veri ve Ekle menülerinde de var.

**Kullanıcı kararı:** drAW2D'deki gibi açılır gruplar olsun. Kalın / İtalik / Altı çizili ve iki renk de Yazı grubuna
girsin. Taşma düğmesi "⋯" değil, awPDF'teki gibi üç çizgi (☰) olsun ve açıkken ✕'e dönsün. ☰ menüsünün içi aşağıdaki
"karışık" düzende olsun. Bu stil awPDF ve drAW kardeşlerde de uygulanacak (aşağıdaki "Ortak araç çubuğu stili").

### Çubukta kalacak 13 düğme

| Düğme | İçindekiler |
|---|---|
| Geri Al, Yinele | — |
| Yakınlaştırma (%100) | — |
| **Satır ▾** | Üste ekle, alta ekle, sil |
| **Sütun ▾** | Sola ekle, sağa ekle, sil |
| **Yazı ▾** | Kalın, İtalik, Altı çizili, Üstü çizili, büyüt, küçült, yazı rengi, dolgu rengi |
| **Hizalama ▾** | Üst sırada 4 yatay, alt sırada 3 dikey seçenek |
| **Kenarlık ▾**, Birleştir | — |
| **Sayı biçimi ▾** | Para, yüzde, ondalık azalt/artır, diğer |
| **Sırala ve süz ▾** | A-Z, Z-A, filtre |
| **Satır/Sütun görünümü ▾** | Gizle, göster, dondur |
| Grafik | — |
| **☰ / ✕** | Ekran darsa sığmayan gruplar |

### Ayrıntılar

- **Bölünmüş düğme (öneri):** Hizalama, Kenarlık ve renklerde düğmenin büyük kısmı son seçilen işi doğrudan yapar,
  yanındaki ▾ grubu açar. Düğmenin simgesi son seçimi gösterir.
- **Yazı grubu açık kalır:** Kalın'a basınca pencere kapanmaz; kalın, italik ve renk art arda seçilebilir. Hücreye
  dokununca, ✕'e basınca ya da Esc ile kapanır.
- **Renkler:** Pencerede hazır renk kutucukları; sistemin renk seçicisi yalnız "Diğer renk…" ile açılır (tahtada
  sistem seçicisi kullanışsız).
- **Durum gösterimi:** Seçili hücre kalınsa ya da renkliyse Yazı düğmesinde küçük bir işaret; hizalama düğmesi
  hücrenin hizasını gösterir.
- Ctrl+B/I/U ve öteki kısayollar aynen kalır. Üstteki Dosya, Düzenle, Görünüm, Ekle, Veri, Biçim, Yardım menüleri
  değişmez.
- "‹" / "›" kaydırma düğmeleri kalkar; yerine ☰ gelir.
- **☰'ye geçiş sırası (öneri, açık soru):** düğmeler sondan başlayarak menüye geçer. Önerilen çubuk sırası: Geri Al,
  Yinele, Yakınlaştırma, Yazı, Hizalama, Kenarlık, Birleştir, Sayı biçimi, Satır, Sütun, Sırala ve süz, Satır/Sütun
  görünümü, Grafik. Yani dar ekranda önce Grafik, sonra görünüm ve sıralama menüye geçer.

## Ortak araç çubuğu stili (2026-11-10, kullanıcı isteği; awCELL, awPDF, drAW, drAW2D, drAW3D)

Kullanıcı: "Bu menü sistemini awPDF ve drAW kardeşlerde de uygulayabileceğimiz bir şey olmalı. Aynı stile
çekebilmek için." Kurallar beş projenin yol haritasında aynıdır; birinde değişirse ötekiler de güncellenir.

1. **Taşma menüsü ☰ / ✕:** Sığmayan düğmeler sondan başlayarak ☰ menüsüne geçer. Menü açıkken düğme ✕ olur, adı
   "Menüyü Aç" / "Menüyü Kapat" diye değişir. "⋯" ve kaydırma okları kullanılmaz. Pencere boyutu değişince yeniden
   hesaplanır. Örnek uygulama: awPDF `src/ui/toolbar.ts` (`mountOverflowMenu`).
2. **Kapanma:** ✕, dışarıya dokunma, Esc, Android geri düğmesi, menüden bir iş seçme. İstisna: art arda seçim
   yapılan gruplar (awCELL'de Yazı) iş seçilince açık kalır.
3. **Gruplar:** Çubukta grup başına tek düğme ve ▾. Tıklayınca açılır, üstüne gelince açılmaz (tahtada fare yok).
   Aynı anda tek pencere açık olur.
4. **Son kullanılan:** Grup düğmesi son seçilen aracı ya da işi gösterir (drAW2D'deki gibi).
5. **Durum gösterimi:** Grubun içindeki seçimin etkin olduğu (kalın yazı, açık mıknatıs…) grup düğmesinden de anlaşılır.
6. **☰ menüsünün içi:**
   - Grup başlıkları her zaman simge ve etiketle görünür ve yerinde (akordeon gibi) açılır, yana yeni pencere açmaz.
     Aynı anda tek grup açık olur.
   - Herkesin tanıdığı simgeler (K/İ/A, hizalama okları, kenarlık çizgileri, renk kutucukları) grup açılınca yalnız
     simge olarak yan yana dizilir.
   - Yanlış anlaşılabilecek simgeler (üste/alta ekle, gizle/göster/dondur, para/yüzde…) simge ve etiketle durur.
   - Tek düğmeler (Grafik, Birleştir…) awPDF'teki gibi simge ve etiketle durur ve doğrudan iş yapar.
   - Gerekçe: dokunmatikte ipucu (`title`) çıkmaz; anlamı belirsiz bir düğme etiketsiz bırakılmaz. Yalnız simge
     düzeninin tek kazancı menünün kısalması, o da yalnız yatay telefonda önemli.
7. Dokunma alanları çubukta ve menüde aynı büyüklükte kalır.

Ortak kod (tek paket) şimdilik yok; her proje kendi kopyasını yazar, davranış aynı tutulur. awCELL'de
uygulandı (2026-11-10); ötekiler sonra, kullanıcı onayıyla.

## Dört paket ve Google Play (2026-11-10, kullanıcı isteği)

Kullanıcı: awCELL de kardeşleri gibi dört paketle (Linux .deb ve AppImage, Windows .exe, Android .apk)
çıksın ve ileride Play Store'da yayımlanabilsin. Değerlendirme: düz HTML/JavaScript engel değil; Electron ve
Capacitor web sayfasını paketler. Önce altyapı, sonra uyarlamalar gerekir.

**Sıra (kullanıcı onayı 2026-11-10):**

1. **Vite ve paketleme altyapısı:** `npm run build` → `dist/`; kod JavaScript kalır (TypeScript sonraya).
   `release.yml` ve `scripts/release-assets.mjs` drAW ailesi ve awPDF ile birebir aynı (beşi birlikte değişir).
   `electron/` (pencere, dosya pencereleri), `capacitor.config.json`, `android/`, `build/icons` (logodan),
   `appId` `com.madematik.awcell` (öneri). Canlıya yükleme `dist/`'ten. Android imza secret'ları awCELL
   deposuna da eklenmeli.
   **Yapıldı (2026-11-10):** kaynaklar `src/` (ES modülleri), `public/` (simgeler, `sw.js`, manifest); Chart.js
   npm paketi (4.5.1), `vendor/` kalktı; `?v=` etiketleri yerine içerik özetli dosya adları. `electron/main.js`:
   `awcell://app/` adresi, CSP, sandbox, tek pencere, F11, bağlantılar sistem tarayıcısında, sistem başlık
   çubuğu (kardeşlerdeki kendi başlık çubuğu sonraya). `package.json` sürüm 0.0.1, `appId`
   `com.madematik.awcell`. `release.yml` ve `release-assets.mjs` awPDF'tekinin birebir kopyası (yorumdaki
   "drAW, drAW2D, drAW3D ve awPDF" listesine awCELL, beş dosya birlikte değişirken eklenecek). Service worker
   yalnız web'de (`https:` ve Capacitor değil). Satır içi `onsubmit` CSP yüzünden `app.js`'e taşındı.
   Denendi: 22 birim testi, tarayıcıda (vite preview) ve Electron'da arayüz denemesi, Linux paketleri.
   **Ertelendi:** `capacitor.config.json` ve `android/` 4. adıma kaldı: `release.yml`, `android/` klasörü
   görünce APK'yı da yayımlıyor; dosya kaydetme Android'e uyarlanmadan yarım bir APK çıkmasın.
2. **Masaüstü paketleri:** .deb, AppImage, .exe; GitHub Releases, sürüm numarasız adlar.
   **Yapıldı (2026-11-10), sürüm bekliyor:** kendi başlık çubuğu (kullanıcı isteği; drAW ailesi ve awPDF ile aynı
   görünüm, açık dosyanın adını gösterir), çerçevesiz pencere. Dosya pencereleri Electron'dan (`electron/files.js`):
   sayfa yolu hiç görmez, yalnız kullanıcının seçtiği dosyaya numarayla okur/yazar; `src/desktop.js` tarayıcının
   dosya erişim arayüzünü bunlarla sağlar, uygulamanın açma/kaydetme kodu tek kaldı. Ctrl+S açık `.awc`'nin
   üstüne yazar. Masaüstünde "Farklı kaydet" önce biçimi sorar (sistem penceresi seçilen filtreyi bildirmez).
   "Birlikte aç": Linux'ta `.awc` kendi türü (`application/x-awcell`), `.xlsx`/`.ods`/`.csv` yalnız "Birlikte aç"
   listesinde (sistem türlerinin tanımı değişmez); Windows'ta yalnız `.awc` (kurulum ilişkilendirdiği uzantının
   varsayılanı olur). İkinci açılış dosyayı var olan pencereye verir. GitHub Actions'ta yalnız paket üreten
   çalıştırmada Linux ve Windows paketleri üretildi (2026-11-10). Denendi: Electron'da ve paketlenmiş Linux
   uygulamasında (pencere gizli; sistem dosya pencereleri betikle yanıtlandı). Denenmedi: yazdırma (sistem
   penceresi), gerçek kurulum (.deb, .exe), Windows'ta çalıştırma.
3. **Dokunmatik uyarlama:** tablo fare olaylarıyla çalışıyor; telefonda ve tahtada sürükleyerek aralık seçme,
   sütun/satır boyutlandırma, doldurma tutamacı ve sağ tık menüsü (uzun basma) çalışmıyor. Bugün web
   sürümünde tahtada da geçerli.
   **Yapıldı (2026-11-10):** dokunmak seçer, çift dokunmak düzenler, parmakla sürüklemek kaydırır; seçimin köşesindeki
   yuvarlak tutamaçla aralık seçilir (kenara gelince tablo kayar); satır numarası / sütun harfi üzerinde sürüklemek
   birden çok satır/sütun seçer; boyutlandırma tutamacı dokunmada yalnız seçili satırın/sütunun başlığında, geniş;
   uzun basmak sağ tık menüsünü açar; formül yazarken dokunulan hücre başvuru olur; dondurma çizgisi ve grafik
   penceresi parmakla taşınır. Pencere düzeyindeki sürüklemeler pointer olaylarına geçti (fare aynı).
   Dar ekran (telefon): üst çubuk sığar (küçük logo, menü şeridi yana kayar, menüler düğmenin altına), yükseklik
   `100dvh` (adres çubuğu yüzünden sayfa sekmeleri görünmüyordu). Farede de bir hata düzeltildi: formülde
   tıklanan başvuru, fare üstünden geçen hücrelerle değişmeye devam ediyordu.
   Denendi: masaüstü Chromium'da dokunma taklidiyle ve telefonda (Xiaomi, Chrome 156) adb ile gerçek dokunuşla.
   Denenmedi: akıllı tahta (ETAP). Yapılmadı: sayfa sekmelerini dokunarak sürükleyip sıralama, seçimi kenarından
   tutup taşıma (ikisi farede var).
4. **Android (.apk):** dosya kaydetme/açma (indirme bağlantısı Android'de çalışmaz; awPDF'teki gibi dosya ve
   paylaşma eklentisi), yazdırma, "Birlikte aç".
   **Yapıldı (2026-11-10):** Capacitor 8.5.3, `android/` (sürüm `package.json`'dan, imza secret'lardan, deneme kopyası
   `.deneme` / "awCELL Deneme"), internet izni yok. `AwCellNativePlugin.java` + `src/android.js`: Aç ve Farklı kaydet
   Android'in dosya ekranlarıyla (Farklı kaydet önce biçimi sorar), Kaydet açık dosyanın üstüne yazar (izin yoksa
   kaydet ekranı), "Birlikte aç" (.xlsx/.ods/.csv türleriyle, .awc adıyla), yazdırma Android'in yazdırma hizmetiyle
   (sayfa görüntüleri), geri tuşu önce açık menü/pencere/düzenlemeyi kapatır, yoksa uygulamayı arka plana alır.
   Android simgeleri `npm run icons` ile. Telefonda (Xiaomi, Android 13) gerçek dokunuşla denendi: veri ve formül,
   .awc kaydetme, Kaydet, Aç, geri tuşu, yazdırma önizlemesi, "Birlikte aç" (.xlsx). Son tam denemede kaydetme
   ekranında zaman aşımı oldu (önceki iki tam deneme geçmişti; telefon kullanıcıya geri verildi) — gerçek
   kullanımda kaydetme bir kez daha denenmeli. Paylaş (başka uygulamaya gönder) yok.
5. **Play Store:** imzalı .aab (`play-Android` artifact'ı), gizlilik politikası (awPDF `gizlilik.html` örnek),
   mağaza simgesi ve ekran görüntüleri.
   **Hazırlandı (2026-11-10):** `public/gizlilik.html` (canlıda madematik.com/awCELL/gizlilik.html),
   `docs/play/magaza.md` (ad, kısa ve tam açıklama, kategori, beyan önerileri, 1.1.0 sürüm notu; `node
   scripts/play/sinirlar.mjs` sınırları denetler), `docs/play/` simge, öne çıkan görsel ve telefon / 7" / 10" tablet
   ekran görüntüleri (`npm run play:gorseller`; uydurma not çizelgesi). İmzalı AAB: son sürüm iş akışının
   `play-Android` artifact'ı (yerelde `release/awCELL-android.aab`, depoya girmez).
   Görsellerde bulunan hata düzeltildi: yeni grafik penceresi dar ekranda taşıyor, kaydırılmış tabloda görünmeyen
   yere açılıyordu.
   **Kullanıcının Play Console'da yapacakları** (awPDF'teki sırayla, bir seferde bir adım):
   1. Uygulama oluştur: ad "awCELL: Elektronik Tablo", dil Türkçe, Uygulama, Ücretsiz.
   2. Uygulama bütünlüğü → Uygulama imzalama → "Anahtarı değiştir" → "Bu geliştirici hesabındaki başka bir uygulamayla
      aynı anahtarı kullan" → awPDF (PEPK gerekmez). Doğrulama: SHA-256 `84:F7:8D:F0:…`.
   3. Mağaza kaydı ve uygulama içeriği beyanları (`docs/play/magaza.md`).
   4. Dahili test: AAB'yi yükle, telefonda Play'den kurup dene.
   5. Kapalı test: en az 12 testçi, kesintisiz 14 gün (awPDF'teki testçi listesi kullanılabilir).
   6. Üretim erişimi başvurusu ve yayın.
   Kapalı test awPDF'inkiyle aynı anda yürüyebilir (her uygulamanın 14 günü ayrı sayılır).
   **Kullanıcı kararı (2026-11-10):** awCELL şimdilik Play'e yüklenmiyor; awPDF Play'de yayına girdikten sonra
   kullanıcı duruma göre karar verecek. Hazırlık bitti; o gün yeni bir sürüm çıkmışsa AAB son sürümün
   `play-Android` artifact'ından alınır (artifact 30 gün saklanır; süresi geçmişse iş akışı `yayinla=false` ile
   yeniden çalıştırılır) ve `magaza.md`'deki sürüm notu güncellenir.

**Kullanıcı kararı (2026-11-10):** APK de GitHub sürümünde, kardeşlerle aynı imzayla yayımlanır; bütün
paketler (deb, AppImage, exe, apk) GitHub sürümünde. Sürüm 1.0.0'dan başlar (yalnız awCELL), gerekli
değişiklikler (Android uyarlaması) bittikten sonra. İmza: `ANDROID_KEYSTORE_BASE64` ve `ANDROID_KEY_ALIAS`
secret'ları Claude yükleyebilir; iki parola (`ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_PASSWORD`) kullanıcı
tarafından `gh secret set` ile girilir.

**v1.0.0 yayımlandı (2026-11-10, kullanıcı yetkisiyle):** https://github.com/200709078/awCELL/releases/tag/v1.0.0 —
`awCELL-android.apk` (3 MB), `awCELL-linux-amd64.deb`, `awCELL-linux-x86_64.AppImage`, `awCELL-win-x64.exe`,
`SHA256SUMS.txt`. APK imzası kardeşlerle aynı (sertifika SHA-256 `84f78df0…b856f1fa96`, iş akışı kaydında doğrulandı).
Play için imzalı AAB `play-Android` artifact'ı olarak 30 gün saklanır (`gh run download --name play-Android`).
Web sürümü aynı gün canlıda. Sıradaki: 5. adım (Play Store) ve "Daha çok satır ve sütun".

**Ayrıntılar ve açık sorular:**
- "Birlikte aç": `.awc` awCELL'in kendi dosyası. `.xlsx`, `.ods`, `.csv` yalnız "Birlikte aç" listesine girsin,
  varsayılan program olmasın (LibreOffice'in yerini almasın) — öneri.
- Çevrimdışı önbellek (`sw.js`) yalnız web sürümünde; paketli uygulamada kayıt edilmez.
- Tahtada çok yazı yazılacağı için awPDF / drAW'daki ekran klavyesi awCELL'e de alınmalı.
- Play: awPDF yayına girdikten sonra kullanıcı karar verecek (2026-11-10).

## Daha çok satır ve sütun (2026-11-10, kullanıcı isteği)

Kullanıcı: varsayılan 100 satır; mümkün olduğunca satır ve sütun sayısı artırılsın.

- Bugün: varsayılan 100 satır × 26 sütun; içe aktarımda en çok 5000 satır × 200 sütun. Tablo bütün hücreleriyle
  DOM'a çiziliyor; 2000 satırda tam yeniden çizim ~0,5 sn (masaüstü). Telefonda/tahtada birkaç kat yavaş (tahmin).
- **Seçenek 1 (küçük):** varsayılan 200 × 52 (A–AZ); kaydırarak sona yaklaşınca 100 satır / 26 sütun kendiliğinden eklenir.
- **Seçenek 2 (büyük, öneri):** yalnız görünen hücreleri çizmek (sanal kaydırma). 10.000 × 200 bile hızlı olur; çizim,
  birleştirme, dondurma, seçim ve satır yükseklikleri yeniden yazılır, kapsamlı test gerekir.
- Önerilen sıra: Android ve v1.0.0 şimdiki sayılarla; ardından seçenek 2 ayrı adım. Karar kullanıcıda.
- Ölçüm (2026-11-10): asıl darboğaz bellek — her boş hücre ayrı nesne (biçim ve kenarlık nesneleriyle) ve geri alma
  her işlemde bütün tablonun kopyasını saklar (60 adım). Aşamalar: (1) varsayılan 200 × 52, kaydırdıkça büyüme,
  geri alma kopyalarında boş hücreler saklanmaz; (2) yalnız görünen satırları çizmek; (3) seyrek veri ve farkla
  geri alma (100.000+ satır).
- **Kullanıcı kararı (2026-11-10):** 1 ve 2 yeterli; ardından Play Store.
- **1 ve 2 yapıldı (2026-11-10):** varsayılan 200 × 52 (A–AZ); kaydırarak sona yaklaşınca 100 satır / 26 sütun eklenir
  (en çok 5000 satır, 200 sütun, 300.000 hücre). Geri alma kopyalarında boş hücreler saklanmaz. 300 satırı geçen
  tabloda yalnız ekrandaki satırlar ve 30'ar satır pay çizilir (20'lik dilimler; aradaki satırların yerini aynı
  yükseklikte boş satır tutar); dondurulmuş satırlar hep çizilir, pencere kenarındaki birleştirmeler bütünüyle
  içeride kalır; uzak hücreye gidince (ok tuşları, Ad kutusu, Bul, düzenleme) önce oraya kaydırılır; düzenleme
  sürerken kaydırma yeniden çizmez. 3000 satırda kaydırma başına çizim ~13 ms (masaüstü). Denendi: 3000 satırlık CSV
  ile fare, klavye, Ad kutusu, geri alma, tümünü seç, dondurma, birleştirme ve dokunma taklidi. Bu sırada eskiden
  beri olan bir hata düzeltildi: Ad kutusuna "C5" yazıp Enter'a basınca C6 seçiliyordu.

## Hakkında penceresi (2026-11-10, kullanıcı kararı; awCELL'de uygulandı)

Kullanıcı: "Hakkında yardım gibi ayrı pencerede açılsa nasıl olur?" → "tamam öyle yapalım. Diğer kardeşlere de bunu not et
(özellikle hakkında kısmı hepsinde olmalı)." Aile kuralı: drAW, drAW2D, drAW3D, awPDF ve awCELL'in **hepsinde** Hakkında olur.

- **Ayrı küçük pencere:** uygulamanın yardım/diyalog pencereleriyle aynı görünüş (başlık şeridi, ×). Kapanma: ×, dışarıya
  dokunma, Esc, Android geri tuşu.
- **İçerik:** uygulamanın simgesi, adı ve sürümü (`package.json`'dan otomatik), bir satırlık açıklama; mADEMatik Solutions ve
  madematik.com bağlantısı; indirme bağlantısı madematik.com'daki proje sayfasının indirme bölümüne (`https://madematik.com/projelerim/awcell#indirmeler`; kullanıcı kararı 2026-11-10, awCELL sayfasında bu bölüm henüz yok: önce sayfaya eklenir); lisans MIT; "İletişim: ademvarol@madematik.com" (seçilebilir düz yazı; e-posta bağlantıları tahtada ve telefonda çoğu zaman bir şey açmaz).
- **Bağlantılar** sistemin tarayıcısında açılır (Electron: `shell.openExternal`; Android: uygulamanın içinde değil, tarayıcıda).
- **Yer:** Dosya menüsünün en altı (drAW2D kararı); Yardım da hem çubukta hem Dosya menüsünde kalır.
- **awCELL'e uyarlama (öneri):** awCELL'in üst menüsünde "Yardım" menüsü var; Hakkında onun en altına girer. Sağ alttaki
  "mADEMatik Solutions" imzası kalabilir ya da Hakkında'ya taşınabilir; gizlilik politikası bağlantısı da Hakkında'ya eklenir.
- **Uygulandı (2026-11-10, kullanıcı isteği: "Dosya veya Yardım menüsüne en alta"):** Yardım menüsünün en altında çizgiyle
  ayrılmış "Hakkında". Ayrı küçük pencere (`#about-dialog`): simge, awCELL ve sürüm (`package.json`'dan, `__APP_VERSION__`),
  "Elektronik tablo", mADEMatik Solutions / madematik.com, İndir → madematik.com/projelerim/awcell#indirmeler (sayfadaki indirme
  bölümü site SQL'iyle eklenir), Lisans MIT, Gizlilik politikası, İletişim (seçilebilir yazı). Kapanma: ×, Esc, dışarıya
  tıklama, Android geri tuşu. Sağ alttaki imza yerinde kaldı.

## Yayın 1.1.2 (2026-11-10, kullanıcı izniyle)

GitHub sürümü v1.1.2 ve madematik.com/awCELL canlıda; içinde Hakkında penceresi. madematik.com/projelerim/awcell sayfasına indirme bölümü site SQL'iyle eklenir (`~/Masaüstü/madematik_indirmeler_2026-11-11.sql`, dört paket).

## "Son çalışmanız bulundu" uyarısı (2026-11-14, kullanıcı bildirdi; düzeltildi)

Kullanıcı: telefonda açılıştaki uyarı penceresi çok kötü; "Son çalışmanız bulundu (dosya adı). / Geri yüklemek ister misiniz? /
Geri Yükle  Kapat" biçiminde, toast tarzı olsun; tarih ve saate gerek var mı?

**Düzeltildi:** Uyarı `left: 50% + translateX` ile konumlandığı için telefonda ekranın yarısı genişliğe sıkışıyor, "Geri yükle"
yazısı bölünüyordu (aynı kusur `#app-toast`'ta da vardı, ikisi de düzeltildi: iki yandan 16 px payla ortalanır). Uyarı artık
iki satır (dosya adıyla) ve altında "Geri Yükle", "Kapat"; dokunmatikte 40 px düğmeler. Dosya adı otomatik kayda eklendi
(`fileName`, yalnız otomatik kayıtta; .awc dosyaları değişmedi); otomatik kayıttan yüklenince ve geri yüklenince pencere başlığına
döner. Tarih yalnız adı olmayan (hiç kaydedilmemiş) tabloda gösterilir: "kaydedilmemiş tablo, 14.11 19:22" (Android'in tr-TR
biçimi 14/11 olduğu için elle biçimlendirilir). Telefonda (awCELL Deneme) adlı ve adsız durum ile Geri Yükle denendi.

## Yayın 1.1.3 (2026-11-14, kullanıcı isteği)

Kullanıcı: "yeni sürüme geçerek yayınla. sql de hazırla." (Aynı sürüme dahil etme yerine.) GitHub sürümü v1.1.3 (apk, deb,
AppImage, exe) ve madematik.com/awCELL canlıda; içinde "Son çalışmanız bulundu" uyarısının düzeltmesi. Site indirme kayıtları
için SQL: `~/Masaüstü/madematik_awcell_1.1.3_2026-11-14.sql` (yerel veritabanında iki kez denendi).

## Google Play yayını başladı (2026-11-16, kullanıcı kararı)

Kullanıcı awPDF'in üretime geçmesini beklemeden awCELL'i de (drAW ailesiyle birlikte) Play'e çıkarmaya karar verdi. İlk
yüklenen sürüm 1.1.3 (kod 10103); mağaza metnine 1.1.3 notu eklendi (1.1.1 notu Play'e girmedi). Görseller yeniden
üretildi, yalnız grafik renkleri (rastgele) değişti; eskileri kaldı. AAB: v1.1.3 iş akışının `play-Android` artifact'ı.
Dosyalar `~/Belgeler/Play/awCELL/` (geçici; kullanıcı silecek). Play Console adımları yukarıdaki 5. maddedeki sırayla.

## Karşılama (giriş) ekranı (2026-11-17, kullanıcı isteği; henüz kodlanmayacak)

Kullanıcı: awPDF'teki karşılama / giriş ekranı awCELL'e de (ve awDOC'a) eklensin; "henüz kodlama".
awPDF'te bu ekran şöyle: ortada yalnız logo (ad yazısı yok), altında ana iş düğmeleri (ana düğme mavi), en altta
"Son Dosyalar" listesi ve "Listeyi Temizle". Ekran dosya açık değilken görünür (`#emptyState`).
- **Öneri (Claude):** düğmeler **Yeni Tablo** (ana düğme), **Aç**, belki **CSV / Excel Aç**; altında awCELL'in son
  dosyaları. Bugün awCELL doğrudan boş bir tabloyla açılıyor: karşılama ekranı açılışta mı gelsin, yoksa
  yalnız son tablo kapatılınca mı, karar kullanıcının. Kurtarma kopyası sorusu ("Son çalışmanız bulundu")
  ekranla çakışmamalı.
- Ailede ortak görünüm için awDOC'takiyle birlikte yapılır.
- **Ayrıntılı öneri (2026-11-17, kullanıcı "not olarak ekle" dedi; kodlama yok):**
  - Görünüm awPDF'teki gibi: yalnız logo, mavi ana düğme, çerçeveli öbür düğmeler, altta son dosyalar ve
    "Listeyi Temizle".
  - Düğmeler: **Yeni Tablo** (ana), **Aç**, dönüştürmeler **Excel → PDF**, **CSV → Excel**, **ODS → Excel**,
    **Excel → ODS**. awCELL bunları bugün okuyup yazabiliyor; awPDF'teki gibi dosya seçilir, dönüştürülür,
    kaydedilir, tablo açılmaz.
  - Ne zaman: açılışta. Uygulama bir dosyayla açılırsa ("Birlikte aç", Android) görünmez. ☰ menüsünde
    "Giriş ekranı" ile dönülür.
  - "Son çalışmanız bulundu" uyarısı ayrı pencere yerine giriş ekranında kart olur (Geri Yükle / Sil).
  - Tahmini iş: yaklaşık bir gün (testlerle).
  - awDOC'taki karşılama ekranıyla birlikte konuşulacak.
- **Kullanıcı kararı (2026-11-18): "hepsini yap"** (awDOC'taki giriş ekranından sonra awCELL'e de). Geri tuşu da
  awPDF'teki gibi ("geri düğmesi davranışı da awPDF deki gibi olsun mümkün olduğunca"). **Uygulandı (2026-11-18):**
  - **Ekran:** awPDF'in ilk ekranının düzeni: logo, aynı genişlikte alt alta düğmeler.
    - **Yeni Tablo** (mavi), **Tablo Aç**.
    - Dönüştürmeler: **Excel → PDF**, **CSV → Excel**, **ODS → Excel**, **Excel → ODS**. Dosya seçilir (seçicide
      yalnız o tür), açılır ve hedef biçimde kaydedilir ("notlar.csv" → "notlar.xlsx"); awPDF'in PDF → Word'ü gibi.
  - **"Son çalışmanız bulundu":** Ekran açıkken kart olarak orada çıkar (Geri Yükle / Sil). Kart dururken
    başka tablo açılırsa alttaki çubukta yine sorulur.
  - **"Açılışta bu ekranı göster" kutusu** (`awcell.girisEkrani`).
  - **Açılış:** Uygulama bu ekranla açılır. Sayfa yenilenince (çalışma sürerken) açılmaz. Bir dosyayla
    açılırsa ("Birlikte aç") ekran kendiliğinden kapanır: her dosya `openWorkbookFile`'dan geçer.
  - **Dosya → "Giriş ekranı":** Ekranı tablonun üstüne açar; "Tabloya Dön" geri getirir.
  - **Klavye:** Ekran açıkken tuşlar ve yapıştırma arkadaki tabloya gitmez.
  - **Android geri tuşu (awPDF'teki sırayla):**
    1. Pencere, düzenleme, menüler, Bul, grafik ayarları (önceki gibi).
    2. Tablonun üstüne açılmış giriş ekranı (tabloya döner).
    3. Tablo kapanır (içi doluysa sorulur), giriş ekranı gelir.
    4. Giriş ekranındayken uygulama arka plana geçer.
  - **Son dosyalar listesi:** awCELL'de yok (awPDF'te var); istenirse ayrıca yapılır.
  - **Bulunup düzeltilen eski hata:** Boş tablo denetimi (`isSheetEmpty`) tabloyu 100 × 26 sanıyordu;
    tablo f6d3dc6'dan beri 200 × 52 ve kaydırdıkça büyüyor. Bu yüzden her yeni tablo "dolu" sayılıyordu:
    "Yeni" boş tabloda da "kapatılsın mı" diye soruyordu; boş bir oturum da geri önerilebiliyordu. Boyut
    denetimden çıkarıldı.
  - **Denemeler:**
    - Chromium'da (awDOC'un Playwright'ıyla, geliştirme sunucusuna karşı) denendi: açılış, tuşların
      sızmaması, Tabloya Dön, kurtarma kartı, CSV → Excel ve Excel → PDF.
    - Android geri tuşu, köprü taklidiyle denendi.
    - Telefonda ve Electron'da denenmedi (kullanıcı: telefon denemesi sonra hepsi için).

## Kaydedilmemiş değişiklik uyarısı (2026-11-18, kullanıcı isteği: "tamam bunu düzelt"; uygulandı)

**Sorun:** Kullanıcı awPDF'in sekmeli açtığını, awCELL ve awDOC'un tek belgeyle açtığını sordu. Denetimde
awCELL'in başka bir dosya açarken kaydedilmemiş değişikliği hiç sormadığı görüldü: yazılan iş uyarısız
gidiyordu (Aç, giriş ekranı, "Birlikte aç", pencereyi kapatma). Yalnız "Yeni" soruyordu; o da "değişiklik var
mı" diye değil, "tabloda bir şey var mı" diye. Otomatik kayıt da kısa sürede açılan dosyayla değişiyordu.

**Düzeltme (awDOC'taki gibi):**
- Kaydedilen ya da açılan hâlin özeti tutulur. Özetin içinde metin, biçim, sütun genişliği, satır yüksekliği,
  gizleme, dondurma, süzgeç, grafikler ve sayfa adları var. Seçim, etkin sayfa, kaydırma ve tablonun
  kaydırdıkça büyümesi değişiklik sayılmaz.
- Özet cihazda saklanır (`awcell.kayitliOzet`); sayfa yenilenince değişikliğin kaydedilmediği bilinir.
- **Ne zaman sorulur:** Dosya açmadan önce (her yoldan), Yeni'den önce, giriş ekranından ve Android geri
  tuşuyla tablo kapanırken.
- **Seçenekler:** "Kaydet" (önce kaydeder) / "Kaydetmeden devam et" / "Vazgeç". Uygulamanın penceresine
  isteğe bağlı üçüncü düğme eklendi.
- **Pencereyi kapatma:** Masaüstünde "Kaydedilmemiş değişiklikler var — Kaydetmeden kapat / Vazgeç" sorulur.
  Tarayıcıda tarayıcının kendi sorusu çıkar.
- **Ne kaydetmiş sayılır:** `.awc`, `.xlsx`, `.ods`, `.xls`. PDF ve CSV (tek sayfa) dışa aktarma sayılır,
  değişikliği kaydedilmiş saymaz.
- **Denemeler:**
  - Chromium'da: boş tabloda soru yok; Vazgeç tabloyu korur; Kaydetmeden devam et açar; Kaydet önce kaydeder;
    gezinmek / kaydırmak değişiklik değil; yenileme sonrası bilinir; Yeni yalnız değişiklikte sorar.
  - Giriş ekranı denemeleri yeniden geçti.
  - Electron'da (geçici profille) kapatma sorusu, Vazgeç ve Kaydetmeden kapat denendi.
- **Ek (2026-11-18, kullanıcı bildirdi: "seçenekler arasında kaydet yok"):** Masaüstünde kapatma sorusu artık
  **Kaydet** / **Kaydetmeden kapat** / **Vazgeç**. Kaydet seçilince kabuk sayfaya "kaydet ve kapat" der
  (`window:save-and-close`); sayfa kaydeder (yer sorulursa ve vazgeçilirse pencere açık kalır), sonra
  pencereyi kapatır. Electron'da geçici profille denendi (Vazgeç pencereyi tutar; Kaydet `.awc`'yi yazar ve
  kapatır). awDOC'ta da aynısı yapıldı.

## Yazılı menüler ve logo kalktı; giriş ekranı awPDF gibi; son dosyalar (2026-11-18, kullanıcı kararı; uygulandı)

Kullanıcı üç uygulamanın giriş ekranlarını karşılaştırdı (awPDF: araç çubuğu görünür, belge gerektirenler
pasif; awDOC: görünür ama etkin; awCELL: hiç yok) ve eşitlenmesini istedi. Ardından "awCELL den bu menüyü
kaldıralım aynı zamanda awcelldeki en soldaki awCELL logosunu da kaldıralım ki butonlara yer açılsın. ayrıca
awCELLe son dosyalar gelsin" dedi.
- **Yazılı menüler kalktı.** Dosya, Düzenle, Görünüm, Ekle, Veri, Biçim ve Yardım menüleri, sol üstteki logo ve
  "Araç çubuğunu gizle" seçeneği gitti. Araç çubuğu artık tek satır ve hep görünür; daha önce "gizli" seçilmişse
  de görünür.
- **Menüden taşınanlar:**
  - Yeni, Aç ve Kaydet araç çubuğunun başına geldi.
  - Bul ve değiştir araç çubuğuna geldi; paneli araç çubuğunun altında, sağda açılır.
  - Farklı kaydet / Dışa aktar ve Yazdır sona geldi (dar ekranda önce ☰'ye geçerler).
  - Satır/sütun görünümü grubu "Görünüm ▾" oldu; içine Formül çubuğu ve Kılavuz çizgileri anahtarları
    eklendi (✓ ile).
  - ☰'nin sonunda hep Giriş ekranı, Formüller, Klavye kısayolları, Hakkında var (ailenin kuralı: Hakkında en
    sonda); ☰ düğmesi bu yüzden hep görünür.
  - Kes, Kopyala, Yapıştır, Temizle, sayfa ekle / sil / yeniden adlandır ve notlar sağ tık menüsünde (önceden
    de vardı); Biçim ve Veri menülerindekiler zaten araç çubuğundaydı.
- **Giriş ekranı (awPDF gibi):**
  - Ekran artık her şeyin üstünü kaplamıyor, yalnız tablonun yerini (formül çubuğu, tablo, sekmeler).
  - Araç çubuğu üstte görünür kalır. Tablo gerektirenler pasif ve soluk; Yeni, Aç ve ☰ etkin.
  - Ctrl+N ve Ctrl+O çalışır; öbür tuşlar tabloya gitmez.
- **Son dosyalar (yeni):** Giriş ekranında, awPDF ve awDOC'taki gibi.
  - Açılan ve kaydedilen tablolar, en yenisi üstte, en çok 12; yalnız bu cihazda (IndexedDB, `src/recent.js`).
  - Dokununca dosya yeniden açılır (kaydedilmemiş değişiklik önce sorulur). Bulunamayan ya da izni kalkan dosya
    söylenir ve listeden çıkar. "Listeyi Temizle" var.
  - Tarayıcıda (Chromium) dosya tutamacı saklanır.
  - Masaüstünde kabuk yolu `tablolar.json`'a rastgele bir anahtarla yazar (en çok 100); sayfa yolu görmez.
  - Android'de seçici ve "kaydet" ekranından gelen dosyalarda kalıcı izin alınır, `reopenFile` izin
    duruyorsa açar. Yeni Android izni yok; "Birlikte aç" çoğu zaman kalıcı izin vermez, o dosyalar listeye
    girmez.
- **Denemeler:**
  - Chromium'da: son dosyalar (OPFS tutamaçlarıyla) ve pasif araç çubuğu; giriş ekranı ve kaydedilmemiş
    değişiklik denemeleri yeniden geçti; telefon genişliğinde ☰ ve Bul paneli.
  - Electron'da geçici profille: kaydedilen dosya uygulama yeniden açılınca son dosyalardan açılıyor;
    kapatırken Kaydet.
  - Android Java derleniyor; telefonda denenmedi.
- **Temizlenecek:** Menülerin açma / kapatma kodu (`openTextMenu`, `hide*Menu`, `updateFormatMenuState`…) ve
  `.text-menu*` CSS'i artık hiç çalışmıyor. Öğeler olmadığı için sessizce geçiyor, zararsız; ayrı bir
  temizlik adımında silinebilir.

## Sağ alttaki "mADEMatik Solutions" bağlantısı kalktı (2026-11-18, kullanıcı isteği)

Kullanıcı: "awCELLde alttki madematik solutions bağlantısını da kaldır … bu bağlantı diğer uygulamalarda varsa
onlardan da kaldıralım. sadece hakkında kısmında kalsın madematik solutions."
- **Kaldırılan:** Sağ alttaki bağlantı ve sayfa sekmelerinin ona ayırdığı 170 piksellik boşluk. Marka yalnız
  Hakkında penceresinde.
- **Öbür uygulamalar:** drAW, drAW2D, drAW3D, awPDF ve awDOC'ta böyle bir bağlantı yoktu; marka yalnız
  Hakkında'da.

## Android: okunamayan dosya söylenir (2026-11-18)

Telefon denemesinde görüldü: "Birlikte aç" ile gelen bir dosya okunamazsa (izin yok, dosya yok) yalnız günlüğe
yazılıyordu. Artık "… açılamadı: dosyayı okuma izni yok ya da dosya bulunamadı." penceresi çıkıyor
(`setupAndroid` → `onOpenError`). awDOC'ta da aynısı.

## Kaydedilmemiş değişiklikler penceresi her yerde aynı (2026-11-18, kullanıcı isteği)

Kullanıcı: "kaydedilmemiş değişiklikler var ekranı hepsinde farklı farklı sanırım. bütün hepsinde awCELL deki gibi çıksın bu ekran", "sadece Kaydetme butonu hafif kırmızı olsun" (kırmızımsı). awCELL, awDOC ve awPDF'te uygulandı (drAW ailesinde bu pencere yok, otomatik kaydederler):

- Pencere awCELL'deki gibi küçük ve sade: başlık "Kaydedilmemiş değişiklikler", ileti `"<ad>" içinde kaydedilmemiş değişiklikler var.`, tek satırda **Vazgeç · Kaydetme · Kaydet** (Kaydet uygulamanın ana rengiyle, Kaydetme açık kırmızı; telefonda da tek satır).
- Masaüstünde (Electron) pencere kapatılırken artık sistemin kendi soru kutusu değil, uygulamanın bu penceresi çıkar (`will-prevent-unload` → `window:close-requested`; sayfa sorar, sonra `window:close-now`). awPDF'te kapanışta Kaydet seçeneği de böylece geldi; birden çok kaydedilmemiş sekme varsa her biri sırayla gösterilip sorulur.
- Tarayıcıda sekme/pencere kapatılırken tarayıcının kendi uyarısı çıkar; o değiştirilemez.

## Yayın 1.1.4 (2026-11-18, kullanıcı isteği)

Kullanıcı: "değişen uygulamaların hepsini github a gönder, yeni versiyon yayınla, play consola da yeni sürümle yükle." GitHub sürümü v1.1.4 (apk, deb, AppImage, exe; imza 84:F7:8D:F0… denetlendi). Play için imzalı AAB ve sürüm notu `~/Belgeler/Play/awCELL/1.1.4/`; bu oturumda tarayıcı aracı olmadığı için Play Console'a yüklemeyi kullanıcı yapar. Site indirme kayıtları için SQL: `~/Masaüstü/madematik_indirmeler_2026-11-18.sql` (yerel veritabanında iki kez denendi). Web sürümü madematik.com'a bu yayınla yüklenmedi; kullanıcıya soruldu.

## Yayın 1.1.5 (2026-11-18, kullanıcı isteği)

Kullanıcı: "bütün değişiklikler bittikten sonra değişenlerin hepsini playde ve githubda yeni sürüme geçirelim." İçinde
masaüstü düzeltmesi: Vazgeç'ten hemen sonra ✕ yeniden sorar (awDOC'taki düzeltme taşındı). GitHub sürümü v1.1.5; Play için
imzalı AAB ve sürüm notu `~/Belgeler/Play/awCELL/1.1.5/` (aynı günün önceki sürümünün yerine yüklenir; tarayıcı aracı yoktu,
yüklemeyi kullanıcı yapar). Site SQL'i: `~/Masaüstü/madematik_projelerim_2026-11-18.sql` (awDOC proje sayfası dahil,
yerelde iki kez denendi). Web sürümü bu küçük masaüstü düzeltmesi için yeniden yüklenmedi.

**Eşitleme (2026-12-13, kullanıcı isteği; sonraki sürümlerde yayınlanır):** Beş uygulamada (awCELL, drAW2D, drAW3D, awDOC,
awPDF) ☰ düğmesinin adı aynı: kapalıyken **"Menüyü Aç"**, açıkken **"Menüyü Kapat"** (ipucu ve ekran okuyucu; önce awCELL
"Menüyü aç/kapat", drAW2D, drAW3D ve awPDF "Diğer Araçlar" diyordu). Araç çubuğu ve menü düğmelerinin üstüne gelince
grileşmesi yalnız fareyle olur (`@media (hover: hover)`): dokunmatikte dokunulan düğme gri kalıyordu. drAW'da ☰ hâlâ
"Diğer Araçlar" (kullanıcı drAW'ı bu eşitlemenin dışında tuttu).

## Pardus Yazılım Merkezi başvurusu (2026-12-29)

Kullanıcı: "evet hazırla, sürümleri de çıkar. her yerde de yayınla. her birinin pardusa gönderme mesajlarını da hazırla
göreyim. benden onay almadan pardusa gönderme." drAW'ın başvurusu 2026-12-29'da webden gönderildi (ayrıntılar drAW'ın
yol haritasında); bu uygulamanınki hazırdı; kullanıcı onayıyla ("diğer uygulamaların formlarını da gönderelim beklemeyelim") **2026-12-29 09:50 webden gönderildi**, sunucu "Başarılı !" yanıtı verdi. Pardus art arda gönderimi sınırlıyor; formlar 15 dakika arayla gönderildi. Gönderilen öneriler hiçbir yerde listelenmez; yanıt ademvarol@madematik.com'a gelir.

- README: indirme bağlantıları (Google Play, web dahil) ve "Pardus'ta kurulum ve kaldırma" bölümü eklendi.
- Paket: awCELL 1.1.6 çıktı (GitHub, web, USB, Play incelemede, Projelerim SQL'i). GitHub deb'inde izinler 0755/0644, Türkçe açıklama, telif dosyası var; lintian'da yalnız
  `dir-or-file-in-opt` ve `embedded-library` kaldı (kullanıcı kararıyla kalıyor).
- Kaldırma denemesi (bu bilgisayarda): `apt remove awcell` ve `apt purge awcell` programı, komutu ve menü kaydını siler;
  `~/.config/awCELL` yerinde kalır; son sürüm temiz kuruldu, yazılabilir dosya yok, `.desktop` geçerli.
- Küçük bulgu: `.desktop` dosyasında `application/x-awcell` MimeType'ı iki kez yazılı (`desktop-file-validate` uyarısı, zararsız); bir sonraki sürümde düzeltilebilir.
- Öneri formu (apps.pardus.org.tr/suggestapp, webden): Uygulama Adı awCELL; Web Sitesi madematik.com; Adınız Adem VAROL;
  E-Posta ademvarol@madematik.com (telefon formda yok, yazılmaz). "Neden" taslağı (440 karakter, sınır 500;
  drAW'ın onaylanan metniyle aynı kalıpta, kullanıcıya gösterilecek):
  "awCELL, ücretsiz ve açık kaynaklı (MIT) bir elektronik tablo uygulamasıdır; Excel (.xlsx) ve LibreOffice (.ods) dosyalarını açıp kaydetme, Türkçe işlev adlarıyla formüller, grafikler, Türkçe alfabe sırasıyla sıralama ve büyük tablolar gibi özellikler sunar. Reklam ve veri toplama yoktur. Android sürümü Google Play'de, web sürümü madematik.com/awCELL adresinde yayınlanmıştır. Kaynak kodu ve deb paketi: https://github.com/200709078/awCELL"
