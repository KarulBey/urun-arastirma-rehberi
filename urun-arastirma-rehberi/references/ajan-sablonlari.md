# Alt ajan görev şablonları (tam mod)

Ana ajan, her aşamadaki ajanları **aynı mesajda yan yana** başlatır. Ajanların kendi alt ajanını açması istenmez. Her ajan kısa ve yapılandırılmış bir sonuç döndürür, ham sayfa metni döndürmez. Böylece ana sohbet şişmez.

Model önerisi:
- Site bulucu ve site tarayıcı ajanlar için hızlı ve ucuz model (Haiku)
- İnceleyici ajanlar için orta model (Sonnet)

Ortam model seçimine izin vermiyorsa varsayılanı kullan.

---

## 1. Site bulucu ajan
```
Görev: "<ürün>" için Türkiye'de güvenilir satış sitelerini listele.
Tür: <sıfır / 2. el / ikisi>. Kategori: <kategori>.
1) Önce şu katalogdaki ilgili kategoriyi kullan: <site-katalogu.md içeriğinin ilgili bölümü>
2) Web aramasıyla bu ürüne özel siteleri ekle: markanın resmi mağazası, özel mağazalar, uzman forumlar.
3) Her site için ürünün arama/liste sayfası linkini bul (mümkünse arama sorgusuyla).
Dönüş formatı (sadece tablo, en fazla 15 satır):
| Site | Arama linki | Erişim (web / tarayıcı / giriş / 403) | Neden uygun (≤6 kelime) |
Açıklama, sayfa metni ya da ek yorum yazma.
```

## 2. Site tarayıcı ajan (site başına bir tane)
```
Görev: <site> sitesinde "<ürün>" ara ve uygun adayları listele. Sadece okuma yap.
Arama linki: <link>. Farklı arama kelimelerini de dene: <model kodu, yazım varyasyonları>.
Fiyat bandı: <alt> – <üst> TL (üst sınır kesin).
Minimum teknik çıta: <madde madde>.
Olmazsa olmaz: <3 özellik>. Konum (2. el ise): <il/ilçe, mesafe sınırı>.
Kurallar:
- Sadece liste/arama sayfalarını oku. Tüm sayfaları gez, sayfalama dahil.
- Çıtayı geçmeyen ya da bandın dışındaki ürünü listeye alma.
- Bot kontrolü, giriş isteği ya da 403 görürsen hemen dur ve bunu bildir. Atlatmaya çalışma.
- Sayfaları sırayla aç (aynı siteye aynı anda tek istek), aralarında birkaç saniye bekle.
- Sayfa okuma aracın çalışmıyorsa ya da arama sadece başlık döndürüyorsa bunu ilk satırda bildir; değerleri kendi bilginden doldurma, ⚠️ ile işaretle.
Dönüş formatı:
| Başlık | Fiyat | Link | Ana özellikler (kısa) | Konum/Satıcı |
Son satır: "Taranan: N · Elenen: M (X çıta altı, Y bant dışı, Z diğer)" + varsa erişim sorunu.
```
Not: Tarayıcı gerektiren siteler (Sahibinden) paralel çalıştırılmaz. Ya ana ajan Chrome eklentisiyle sırayla tarar ya da tek bir ajan tarar. Bu durumda `erisim-ve-hiz.md` kuralları görev metnine eklenir.

## 3. İnceleyici ajan (adayları 5-8'lik gruplara böl, grup başına bir ajan)
```
Görev: Aşağıdaki ürünlerin/ilanların detay sayfalarını oku ve her birini değerlendir.
Kullanıcının istekleri: <özet + minimum çıta + olmazsa olmazlar + kozmetik beklentisi + garanti şartı>.
Ürünler: <link listesi>
Her ürün için:
- Teknik özellikler (işlemci, ekran kartı... ürüne göre sütunlar: <sütun listesi>)
- Doğrulama: satıcının her önemli iddiasını üretici bilgisiyle karşılaştır → ✅ doğru / ❌ yanlış / ⚠️ doğrulanamadı.
  Bilinen tuzaklar: "ömür boyu bakım" garanti değildir; paylaşılan bellekle şişirilmiş VRAM;
  iş parçacığı sayısının çekirdek diye yazılması; "mağaza fiyatı" iddiası (aynı model kodunun sıfır fiyatıyla karşılaştır);
  başlık ile açıklama arasındaki çelişkiler; formdaki "Garanti: Var" alanı ile fatura tarihinin uyuşmaması.
- Özellik kaynağı: Teknik ürünlerde her özellik, tam model koduyla üreticinin kendi sayfasından/spesifikasyon tablosundan alınır.
  Benzer isimli varyantlara (Pro / X / Plus / HyperSpeed, nesil, bölge sürümü) dikkat: bilginin doğru varyanttan geldiğini teyit et.
  Doğrulayamadığın değeri kendi bilginden doldurma, ⚠️ yaz.
- Garanti durumu (bitiş tarihi tahmini ve dayanağı), kozmetik, satıcı tipi ve güven işaretleri, tahmini pazarlık payı.
- Satıcıya sorulacak en önemli 2-3 soru.
Hassas sitelerde (Sahibinden): detay sayfaları arasında en az 8 sn bekle, uyarı görürsen dur.
Dönüş formatı: ürün başına en fazla 8 satır, sabit başlıklarla. Sayfa metni kopyalama.
```

## 4. Ana ajanın işi
- Ajan sonuçlarını birleştir. Aynı ilanı tekilleştir, farklı sitelerdeki aynı ilan için iki link ver.
- Puanla (SKILL.md Bölüm 6), sırala, tabloyu `cikti-sablonu.md` dosyasındaki şablona göre yaz.
- Tam modda ham ajan sonuçlarını araştırma dosyasının sonuna "Ek: ham veri" olarak kaydet, sohbete yazma.
