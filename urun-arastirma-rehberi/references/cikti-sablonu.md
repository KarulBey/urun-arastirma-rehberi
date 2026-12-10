# Çıktı şablonu

Bu şablonu kullan. Hücreleri kısa tut, telefondan okunacak.

```markdown
## <Ürün> araştırması (<tarih>)
<2-3 satır özet: kaç site, kaç ilan tarandı, ana bulgu>
**Minimum çıta:** <...> · **Fiyat bandı:** <alt>–<üst> TL · **Varsayım:** <varsa tek satır>

**Sıralama:** Ağırlıklı puana göre (eşitlikte ucuz olan önce). **Ağırlıklar:** <Konu A 9 · Konu B 7 · ...>

| # | Ürün | Fiyat | <teknik sütunlar...> | Garanti | Durum | Doğrulama | Puan |
|---|---|---|---|---|---|---|---|
| 1 | [Kısa ad](link) · <yer/satıcı> | 35.000 | ... | 2027'ye kadar | Temiz | ✅ 6 · ⚠️ 1 | 8,7 |

**Doğrulama notları**
- **#1:** ⚠️ Garanti bitişi faturayla teyit edilmeli
- **#3:** ❌ "12GB ekran kartı" → gerçekte 6GB (kalanı paylaşılan bellek)

**Elenenler:** <N ilan: X çıta altı, Y bant dışı, Z güven sorunu>
**Fırsat notu** (varsa, en fazla 2): <bant altı ama istisnai ürün + link + neden>

### Benim önerim
**#<n> – <ürün>.** <2-3 cümle: neden bu, neye dikkat>

### Kendi cihazınla kıyas (varsa)
| Özellik | Seninki | Önerilen | Fark |
<Sonuç: almaya değer mi, tek cümle>

### Toplam maliyet (gerekiyorsa)
<Fiyat + yıllık sarf/aksesuar/kurulum = toplam>

### Pazarlık ve satıcıya sorular (2. el)
- Önerilen teklif: <...> TL (tahmini pay: %<...>)
- Sorular: 1) ... 2) ... 3) ...

### Şimdi mi al, bekle mi?
<Son 3-6 ayın en düşük ve ortalama fiyatı · şimdiki konum · yaklaşan indirim dönemi · net karar>

### Teslim alırken kontrol et
<Ürüne özel kısa liste: teslim-kontrol.md>

*Araştırma tarihi: <tarih>. Fiyatlar ve ilanlar değişebilir. Kaynaklar: <siteler>. "Tahmini" işaretli fiyatların doğrudan kaynağı yok.*
```

## Ürün türüne göre teknik sütunlar
Sadece karar vermeyi etkileyen sütunları seç, en fazla 6 teknik sütun kullan:

| Ürün | Sütunlar |
|---|---|
| Laptop | İşlemci · Ekran kartı · RAM · Depolama · Ekran (boyut/Hz) |
| Masaüstü PC | İşlemci · Ekran kartı · RAM · Depolama · PSU |
| Telefon | Model/hafıza · Pil sağlığı · Kamera · Ekran · IMEI durumu |
| Tablet | Model · Hafıza · Ekran · Kalem/klavye desteği · Pil |
| Kulaklık | Tip · ANC · Pil süresi · Bağlantı · Mikrofon |
| Monitör | Boyut · Çözünürlük · Hz · Panel · Bağlantılar |
| Beyaz eşya | Kapasite · Enerji sınıfı · Ölçü · Gürültü · Özellik |
| Giyim/ayakkabı | Beden aralığı · Malzeme · Renk · Kalıp · İade |
| Kişisel bakım | Tip · Pil/şarj · Mod sayısı · Yedek başlık fiyatı · Garanti |
| Diğer | Ürünün 3-5 belirleyici özelliği |

2. el ürünlerde "Garanti" ve "Durum" sütunları zorunludur. Sıfır ürünlerde "Durum" sütunu yerine "Satıcı (puan)" sütunu kullanılır.
