# Erişim, tarayıcı ve hız kuralları

## Bot banı neden olur?
İlk denemede Sahibinden'de kısa sürede çok fazla ilan sayfası açıldı. Sonuç sırasıyla şöyle oldu:
1. Güvenlik kontrolü çıktı.
2. Ardından giriş zorunluluğu geldi.
3. Yaklaşık 85 ilandan sonra "olağan dışı kullanım" uyarısı verildi.

Sorun yöntem değil, **istek sayısı ve hızdı**. Çözüm, siteyi kandırmak değil, daha az ve daha yavaş istek göndermektir.

## Bütün siteler için temel kural
Bu kural Aralık 2026'da Akakçe'de yaşanan engelden sonra eklendi: liste sayfasının 6 sayfası aynı anda istendi, site bütün istekleri reddetmeye başladı ve araştırma boyunca açılmadı.
- **Aynı siteye aynı anda tek istek.** Bir sitenin sayfaları sırayla açılır, aralarında birkaç saniye beklenir. Web okuma aracı (WebFetch) için de geçerlidir, sadece tarayıcı için değil.
- **Paralellik sadece farklı siteler arasındadır.** Örnek: Akakçe, Hepsiburada ve İncehesap aynı anda okunabilir; Akakçe'nin 1., 2. ve 3. sayfası aynı anda okunamaz.
- **Engel gelirse** (hata, 403, bot kontrolü) o siteyi bırak, kullanıcıya söyle, diğer sitelerle devam et. Aynı isteği art arda tekrar deneme.

## Otomatik okumaya kapalı siteler (telefonda da çalışan yedek yollar)
Bazı siteler otomatik okumayı kendi kurallarıyla (robots.txt) yasaklar. Bu aşılmaz, aşılmaya da çalışılmaz. Sırayla şunlar denenir:
1. Arama motorunda `site:<alan adı> <model adı>` araması; fiyat çoğu zaman arama özetinde görünür (Vatan ve MediaMarkt fiyatları bu yolla bulundu).
2. Arama sayfası yerine doğrudan ürün sayfasını okumak.
3. Aynı ürünü açık bir sitede doğrulamak.
4. Bilgisayarda Chrome eklentisi varsa siteyi tarayıcıyla açmak (telefonda bu imkân yok).
Sayfadan teyit edilemeyen fiyat tabloda "⚠️ tahmini" yazılır; okunamayan site çıktıda "Yapılamayanlar" bölümüne yazılır.

## İzinler
Bazı ortamlarda her yeni site için okuma izni sorulur. Kullanıcı o sırada telefonun başında değilse araştırma bekler. Bu yüzden izin gerektiren ilk istekler **soru turu sırasında** yapılır (SKILL.md Bölüm 2).

## Hassas siteler (Sahibinden ve benzerleri)
- Sayfalar arasında **en az 8 saniye** bekle.
- Site başına oturumda **en fazla 30 ilan detayı** aç. Önce liste sayfasında, başlık, fiyat ve konum bilgisiyle eleme yap. Detayına sadece en iyi adaylar için gir.
- Liste sayfasında görünüm 50 ilan olsun ve sayfalamayı kullan. Daha az istekle daha çok ilan görülür.
- Aynı siteye aynı anda **tek ajan** girer. Paralel istek yok, `fetch()` ile toplu istek de yok.
- Güvenlik kontrolü, giriş isteği ya da "olağan dışı kullanım" uyarısı görürsen **hemen dur**:
  1. O ana kadar toplananları kaydet.
  2. Kullanıcıya durumu söyle.
  3. Kontrol sayfasında bir şey yapmaya çalışma. Kontrolü kullanıcı kendisi geçer.
- Giriş gerekirse şifreyi kullanıcı girer. Önceden şunu söyle: "Giriş yapılmış hesapla otomatik gezinme hesabına geçici kısıtlama getirebilir."
- Toplanan veriyi her birkaç ilanda bir dosyaya yaz. Sayfa değişince bellekteki veri kaybolabiliyor.

## Kesin sınır
Bot korumasını kandırmaya yönelik hiçbir yöntem kullanılmaz:
- CAPTCHA çözme
- insan taklidi yapan rastgele beklemeler
- proxy ya da IP değiştirme
- tarayıcı parmak izi gizleme
- bu işler için GitHub reposu ya da araç arama

Kullanıcı izin verse de bu değişmez. Yukarıdaki hız kuralları sitenin normal kullanımına uymak içindir.

## Tarayıcı seçimi (tam mod)
1. **Web okumaya açık siteler:** Web okuma veya web arama araçlarını kullan. En hızlı ve en ucuz yol budur, paralel ajanlar burada çalışır.
2. **Bot kontrolü olan siteler:** Kullanıcının **Google Chrome**'unu ve **Claude in Chrome** eklentisini (`mcp__claude-in-chrome__*`) kullan.
   - Kullanmadan önce `anthropic-skills:chrome-browser` skill'i varsa oku.
   - Kendi sekme grubunda, yeni sekmede çalış.
   - Chrome kapalıysa açılabilir.
   - Eklenti Opera'da sekme grubu hatası veriyor, Google Chrome'da çalışıyor.
3. **Uygulamanın kendi tarayıcısı** (`mcp__Claude_Browser__*`): Letgo gibi sitelerde çalışır. Sahibinden'in bot kontrolü burada geçilemedi.
4. **Bilgisayar kontrolü** (computer-use): Tarayıcılarda sadece görüntüleme izni var, web sitelerinde tıklama için kullanılmaz.

## Site bazlı notlar
- **Sahibinden:**
  - Adres satırı filtreleri çalışıyor:
    - `address_city=34` (İstanbul; il plaka kodu)
    - `price_min=` / `price_max=`
    - `sorting=date_desc`
    - `pagingSize=50`
    - `pagingOffset=50, 100...`
  - Liste satırları `tr.searchResultsItem` (ilan numarası `data-id`, başlık `a.classifiedTitle`).
  - Açıklama `#classifiedDescription` içinde.
  - Kategori adresi örneği: `/dizustu-bilgisayar`, `/cep-telefonu` + `?query_text=...`
- **Letgo:** Adres satırı filtreleri 404 verdi. Arama kutusunu kullan, konumu sonuçlarda elle süz.
- **Epey / Teknosa:** Otomatik okumada 403 verdi. Arama motoru özetini, başka bir kaynağı ya da kullanıcının ekran görüntüsünü kullan.
- **Üretici sayfası kaldırılmışsa** (eski modeller): Mağaza ve karşılaştırma sitelerinden doğrula. Doğrulayamadığın bilgiyi "⚠️ doğrulanamadı" diye işaretle.

## Engel çıkınca kullanıcıya ne denir?
Kısa ve net söyle. Sorun ne, alternatifler neler (en fazla 3), ve sen ne yapacaksın. Örnek:

> Sahibinden güvenlik kontrolü gösterdi, durdum (topladığım 32 ilan kaydedildi). Seçenekler: (1) Chrome'da kontrolü sen geç, ben yavaş devam edeyim (2) Sahibinden'i bırakıp diğer sitelerle bitireyim (3) Bana ilan linklerini at, ben inceleyeyim.
