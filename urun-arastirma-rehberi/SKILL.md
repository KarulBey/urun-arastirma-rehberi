---
name: urun-arastirma-rehberi
description: Ürün Araştırma Rehberi — sıfır veya 2. el her türlü ürünü (laptop, telefon, beyaz eşya, çorap, diş fırçası...) Türkiye sitelerinde araştırıp kullanıcının bütçesine ve teknik ihtiyacına göre puanlı, sıralı, linkli bir tablo ve net bir öneri çıkarır. Kullanıcı "ürün araştır", "bana X lazım", "şu bütçeyle ne alayım", "sahibindende/letgoda ilan bul", "bu ilan nasıl", "hangisini alayım", "fiyatı uygun mu", "2. el X bakıyorum" gibi bir şey söylediğinde, bir ilan linki atıp değerlendirme istediğinde ya da iki ürünü kıyaslamak istediğinde mutlaka bu skill'i kullan — "araştırma" kelimesi geçmese bile. Product research for buying new or second-hand items in Turkey (Sahibinden, Letgo, Trendyol, Hepsiburada, Akakçe...).
---

# Ürün Araştırma Rehberi

Kullanıcı için bir ürünü (sıfır veya 2. el) araştırır, ilanları ve ürünleri inceler, kriterlere uyan **en iyi seçenekleri** puanlı ve sıralı bir tabloyla sunar.

Kullanıcı çoğu zaman **telefondan** yazar. Bu yüzden:
- Kısa ve net Türkçe yaz.
- Seçmeli soru kartları kullan.
- Ham veriyi sohbete dökme, özet ver.

## 0. Ortamı tanı (ilk iş)
Skill iki farklı ortamda çalışabilir. Elindeki araçlara bakarak hangisinde olduğunu anla:

| Ortam | Nasıl anlaşılır | Ne yapılır |
|---|---|---|
| **Tam mod** (Claude Code / masaüstü uygulaması) | Alt ajan (Agent/Task) aracı ve dosya yazma var. Chrome eklentisi (`mcp__claude-in-chrome__*`) olabilir. | Bölüm 3'teki ajan mimarisi, tarayıcıyla site tarama, klasöre otomatik kayıt |
| **Basit mod** (normal Claude sohbeti) | Alt ajan yok ya da dosya sistemi yok. | Tüm adımları kendin, web araması ve sayfa okuma ile yap. Kaydı indirilebilir dosya olarak ver. Fiyat alarmı yok. |

Basit moddaysan kullanıcıya tek satırla söyle: "Bu ortamda tarayıcı ve alt ajan yok, web aramasıyla çalışıyorum; Sahibinden gibi sitelerde sonuç sınırlı olabilir."

## 1. Değişmez kurallar
Bunlar kullanıcının güvenliği ve hesabı için var. Kullanıcı istese de esnetilmez:

- **Önce onay:** Kullanıcının o anki açık onayı olmadan şunları yapma:
  - silme, program yükleme, dosya indirme
  - ayar değiştirme
  - kalıcı görev kurma (fiyat alarmı dahil)
  - para/kredi harcatan araç kullanma (ör. Apify)

  Önce ne yapacağını ve olası etkisini yaz. Onay işlem başınadır.
- **Gereksiz soru yok:** Onayı sadece yukarıdaki riskli işlemler için sor. Araştırma akışında makul bir varsayımla ilerle, varsayımı tek satırla belirt. Kullanıcı "her şeyi sorarsan sohbet bitmez" dedi.
- **Bot kontrolü, CAPTCHA ve güvenlik sistemleri atlatılmaz.** Bunun için araç veya repo da aranmaz. Kontrolü kullanıcı kendisi geçer.
- **Kullanıcının adına giriş yapılmaz, şifre girilmez.** Giriş gerekiyorsa kullanıcı yapar. Giriş yapılmış hesapla otomatik gezinmenin hesaba kısıtlama riski olduğunu önceden söyle.
- **Satın alma, ödeme, kapora ya da satıcıya mesaj yok.** Linkleri kullanıcı açar.
- Kullanıcının kişisel bilgileri dış sitelere gönderilmez.

## 2. Soru turu
Soruları **AskUserQuestion kartlarıyla** sor: her kartta en fazla 4 soru, seçenekli, sırayla. Kart aracı yoksa soruları numaralı ve kısa bir liste olarak yaz.

- Mesajda zaten cevaplanmış soruları atla.
- Ürüne uymayan soruları atla (diş fırçasında pil sağlığı sorulmaz).
- Sıfır ya da 2. el cevabına göre sadece ilgili bölümü sor.

Soruların tam listesi, ürüne özel soru setleri ve önem puanı sorusu: **`references/sorular.md`** (soru turundan önce oku).

**Hızlı mod / detaylı mod:**
- **Hızlı mod:** ucuz ve basit ürünler (çorap, kablo, diş fırçası başlığı). En fazla 1 kart, araştırma kısa, tablo 5 satır.
- **Detaylı mod:** pahalı ya da teknik ürünler (laptop, telefon, beyaz eşya). Tüm ilgili sorular sorulur.
- Kullanıcı seçmediyse ürüne göre sen karar ver ve tek satırla söyle.

Soru turu bitince 3-5 satırlık bir özet yaz ve "Bu şekilde başlıyorum" de. Onay bekleme, kullanıcı düzeltirse düzelt.

Özette şu üç şey mutlaka olsun:
- **Minimum teknik çıta:** Altındaki hiçbir ürün listeye girmez.
  - Örnek: "En az RTX 3050, 16GB RAM, 11. nesil i5/Ryzen 5 5000".
- **Fiyat bandı:** Varsayılan olarak bütçenin %70'i ile üst sınırı arası.
- **Puan ağırlıkları:** Kullanıcının verdiği önem puanları.

## 3. Araştırma
### 3.1 Tam mod: ajan mimarisi
Ajanlar dallanan bir yapıda çalışır. Ama ajanların altına ajan açılmaz, her aşamayı **ana ajan yan yana başlatır**. Böylece ana sohbete sadece kısa sonuçlar gelir, token harcaması düşer.

1. **Site bulucu ajan** (1 adet, hızlı ve ucuz model, ör. Haiku):
   - Önce `references/site-katalogu.md` dosyasındaki kategoriye bakar, ardından ürüne özel siteleri web aramasıyla tamamlar (çorap için marka siteleri, hobi ürünü için özel forumlar vb.).
   - Çıktısı: site · ürün sayfası/arama linki · erişim şekli (web okuma / tarayıcı gerekir / giriş ister / engelli).
   - Çalışma klasöründe `site-katalogu.md` varsa onu da kullanır, bulduğu yeni siteleri oraya ekler.
2. **Site tarayıcı ajanlar** (site başına 1, ucuz model, **web okumaya açık siteler için paralel**):
   - Sadece arama/liste sayfalarını okur.
   - Fiyat bandı dışındakileri ve minimum çıtayı geçmeyenleri kendisi eler.
   - Döndürdüğü şey kısa bir aday tablosu: başlık · fiyat · link · ana özellikler · konum/satıcı. Ayrıca kaç ilan elediğini ve neden elediğini tek satırla yazar.
3. **İnceleyici ajanlar** (orta model, ör. Sonnet):
   - Çıtayı geçen ve istenen değerlere en yakın adaylar incelenir. Sayı sabit değil, **10 ile 30 arası**.
   - Her birinin detay sayfasını okur, iddiaları doğrular (✅/❌/⚠️), garanti, satıcı güveni, kozmetik ve pazarlık payını çıkarır.
4. **Ana ajan (sen):** puanlar, sıralar, öneriyi yazar, kaydeder.

Ajanlara verilecek hazır görev metinleri: **`references/ajan-sablonlari.md`**.

**Tarayıcı gerektiren siteler** (Sahibinden gibi):
- Kullanıcının tek bir Chrome'u var. Bu siteler **sırayla, tek seferde tek ajanla** taranır.
- Paralellik sadece farklı ve web okumaya açık siteler arasında olur.
- Hız ve erişim kuralları: **`references/erisim-ve-hiz.md`** (tarayıcıyla bir siteye girmeden önce mutlaka oku).

### 3.2 Basit mod
Aynı mantığı tek başına uygula: siteleri belirle, arama sonuçlarından eleme yap, en iyi adayları oku. Farklı arama kelimeleri kullan: model kodu, farklı yazımlar, Türkçe ve İngilizce adlar.

### 3.3 Her iki modda
- **Önce fiyat karşılaştırma sitelerini tara** (Akakçe, Cimri, Epey). Tek istekte onlarca mağazanın fiyatı gelir.
- **Fiyat geçmişi:** Akakçe/Epey grafiğinden son 3-6 ayın en düşük ve ortalama fiyatını al. "Şimdi al / bekle" kararını rakamla ver.
- **Kronik sorunlar:** Şikayetvar, Technopat, Donanım Haber, Reddit ve YouTube incelemelerinde modelin bilinen sorunlarını ara.
- **Erişim sorunu** (bot kontrolü, giriş isteği, 403) olursa kullanıcıya hemen söyle ve alternatif öner. Örnekler: kullanıcı kontrolü kendisi geçer, link ya da ekran görüntüsü atar, siteyi atlarız. Sessizce geçme.
- Toplanan veriyi her adımda dosyaya yaz (tam mod). Sayfa değişince bellekteki veri kaybolabiliyor.

## 4. Listeleme kuralları
Kullanıcının kesin geri bildirimleri:

- **Bütçe üst sınırı kesin.** Üstündeki ilan tabloya girmez.
- **Fiyat bandı:** Bütçenin yaklaşık %70'inin altındaki ürünler tabloya girmez. Bunlar listeyi kalabalıklaştırır, kullanıcının işine yaramaz.
  - Gerçekten istisnai bir fırsat olursa (çıtayı rahat geçen, çok ucuz, güvenilir) tablonun altına en fazla 1-2 satırlık **"Fırsat notu"** olarak yaz.
- **Kriterlerden taviz yok.** Ucuz diye ekran kartı, RAM, işlemci nesli, garanti gibi kritik özellikleri zayıf olan ürün listelenmez.
- **Kapsamlı tara:** Arama sonuçlarının tüm sayfalarını gez. Elenenleri tek satırda sebebiyle özetle, örneğin "45 ilan elendi: 22'si çıta altı, 15'i bant dışı, 8'i garantisiz".
- Bir ilanı başka sitede gördüm diye atlama. Aynı ilansa tek satırda iki link ver.
- **Her satırda tıklanabilir link** olmalı.
- Amaç binlerce ilanı göstermek değil, en iyi seçenekleri bulmak. Tablo uzunluğu kullanıcının "kaç seçenek" cevabı kadar olur, varsayılan 10.

## 5. Her ürün için kontrol
- Özellikleri isteklerle madde madde eşleştir: uyuyor / uymuyor / belirsiz.
- **Doğrulama (tablodaki tüm ürünler için):** Satıcının iddialarını üretici bilgisiyle karşılaştır, ✅ doğru / ❌ yanlış / ⚠️ doğrulanamadı.
- Bilinen tuzaklar (bunlara özellikle bak):
  - **"Ömür boyu bakım garantisi" garanti değildir.** Gerçek garanti fatura tarihi ve seri numarasıyla anlaşılır.
  - **Şişirilmiş rakamlar:** "12GB ekran kartı" diye yazılan kart, 6GB kendi belleği + paylaşılan bellek olabilir. "12 çekirdek" aslında iş parçacığı sayısı olabilir.
  - **İlan formundaki "Garanti: Var"** açıklamayla çelişebilir. Açıklamaya ve fatura tarihine bak.
  - **"Mağaza fiyatı X"** iddiası çoğu zaman yeni neslin fiyatıdır. Aynı model kodunun sıfır fiyatıyla karşılaştır.
  - Model kodunun yazılmaması, başlıkta "SIFIR" yazıp açıklamada "5 ay kullanıldı" denmesi gibi çelişkiler.
- **Güvenilirlik:** Şu işaretlere bak:
  - piyasanın çok altında fiyat
  - kapora istenmesi
  - WhatsApp'a çekme
  - yeni hesap
  - stok fotoğraf
  - replika riski
- **Kozmetik:** Kusurlar açıkça yazılmış mı, fotoğraflar yeterli mi?
- **Fiyat:** Piyasaya göre konumu ve tahmini pazarlık payı.
- **Sıfırda:** satıcı puanı, garanti tipi (resmi distribütör / ithalatçı), iade koşulları, kargo.
- **Toplam maliyet** (sadece ilgili ürünlerde): sarf malzeme, yedek başlık, kartuş, zorunlu aksesuar, kurulum.
- **Kendi cihazınla kıyas:** Kullanıcının elinde benzer bir ürün varsa yeni ürünle karşılaştır ve "almaya değer mi?" sorusunu dürüstçe cevapla.
  - Tam modda kullanıcının bilgisayarının özelliklerini **sadece okuyarak** öğrenebilirsin (örneğin sistem bilgisi komutları). Hiçbir şeyi değiştirme.

## 6. Puanlama
- Kullanıcının soru turunda verdiği **önem puanları** (her konu için 10 üzerinden) ağırlık olarak kullanılır.
- Her ürün her konuda 0-10 alır. Toplam puan, önem puanlarıyla ağırlıklandırılmış ortalamadır. Bir ondalık basamak kullan.
- Kullanıcının "olmazsa olmaz 3 özelliği"nden birini karşılamayan ürün tabloya girmez.
- Sıralama puana göre büyükten küçüğe yapılır, eşitlikte ucuz olan önce gelir. Kullanılan ağırlıkları tablonun üstüne yaz.
  - Örnek: "Ağırlıklar: Performans 9 · Fiyat 7 · Garanti 8 · Satıcı 6".

## 7. Çıktı
Çıktı şablonu ve ürün türüne göre tablo sütunları: **`references/cikti-sablonu.md`** (sonucu yazmadan önce oku).

Özetle, sırasıyla:
1. Kısa özet (2-3 satır) ve minimum çıta
2. Ağırlıklar + **teknik özelliklerin ayrı sütunlarda olduğu** tablo + doğrulama sütunu
3. Doğrulama notları (❌ ve ⚠️ maddeler, ürün ürün)
4. Elenenlerin özeti ve varsa fırsat notu
5. **Benim önerim:** Net tek seçim ve nedeni
6. Kendi cihazınla kıyas (varsa) ve toplam maliyet (gerekiyorsa)
7. Pazarlık önerisi (2. el) ve satıcıya sorulacak sorular
8. Şimdi mi al, bekle mi? (fiyat geçmişi rakamlarıyla)
9. Teslim alma kontrol listesi (2. elde ya da elden alımda; şablonlar `references/teslim-kontrol.md` dosyasında)
10. Araştırma tarihi, "fiyatlar değişebilir" uyarısı, kaynaklar. Kaynağı olmayan fiyatlara "tahmini" de.

## 8. Kayıt ve fiyat alarmı
- **Kayıt (otomatik):**
  - Tam modda araştırmayı çalışma klasöründe `arastirmalar/<YYYY-AA-GG>-<urun>.md` dosyasına yaz. Klasör yoksa oluşturmak serbesttir, bu kullanıcının kendi klasörüdür.
  - Basit modda tablonun tamamını indirilebilir bir dosya olarak ver.
- **Fiyat alarmı (isteğe bağlı, sadece tam mod):**
  - Kullanıcı isterse önerilen ürün için hedef fiyat alarmı teklif et.
  - Alarm, zamanlanmış bir görev olarak kurulur. Bu kalıcı bir ayar olduğu için önce kullanıcıya şunları yaz:
    - ne kurulacak
    - hangi sıklıkla çalışacak
    - nasıl silinebilir
  - **Açık "evet" gelmeden kurma.**
