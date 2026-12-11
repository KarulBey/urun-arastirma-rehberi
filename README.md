# Ürün Araştırma Rehberi (Claude Skill)

Claude için bir ürün araştırma yeteneği (skill). Sıfır ya da 2. el her türlü ürünü Türkiye'deki sitelerde araştırır: laptop, telefon, beyaz eşya, çorap, diş fırçası...

Sonuç olarak şunları verir:
- bütçene ve teknik ihtiyacına göre puanlı, sıralı, linkli bir tablo
- net bir öneri
- pazarlık ipuçları
- teslim alırken yapılacak kontroller

## Neler yapar?
- **Soru turu:** Ne istediğini seçmeli kartlarla sorar. Örnek sorular:
  - bütçe ve fiyat bandı
  - teknik çıta
  - garanti
  - kozmetik durum
  - konum
  - "hangisi senin için ne kadar önemli" puanları
- **Alt ajanlarla araştırma:** Önce ürünün satıldığı siteleri bulur, sonra her siteyi ayrı bir ajanla tarar, en iyi adayları detaylıca inceler.
- **Bot banına karşı yavaş ve kurallı tarama:** Sahibinden gibi sitelerde sayfalar arasında bekler, ilan sınırına uyar, uyarı görürse durur. Güvenlik kontrollerini asla atlatmaya çalışmaz.
- **İlan doğrulama:** Satıcının iddialarını üretici bilgisiyle karşılaştırır (✅ / ❌ / ⚠️).
- **Fiyat geçmişi:** "Şimdi al mı, bekle mi?" kararını rakamla verir.
- **İsteğe bağlı:** elindeki cihazla kıyas, toplam maliyet, fiyat alarmı.

Claude satın alma yapmaz, ödeme yapmaz, satıcıya mesaj göndermez ve senin adına giriş yapmaz.

## Kurulum
### Claude.ai (web / masaüstü / telefon uygulaması)
1. Bu sayfadaki **`urun-arastirma-rehberi.skill`** dosyasını indir.
2. Claude'da **Ayarlar → Capabilities (Yetenekler) → Skills** bölümüne git ve dosyayı yükle.

### Claude Code
`urun-arastirma-rehberi` klasörünü kişisel skill klasörüne kopyala:
- Windows: `%USERPROFILE%\.claude\skills\urun-arastirma-rehberi\`
- macOS / Linux: `~/.claude/skills/urun-arastirma-rehberi/`

Ardından yeni bir oturum aç.

## Kullanım
Normal bir şekilde yazman yeterli. Örnekler:
- "Bana 2. el laptop lazım, bütçem 40 bin"
- "Annem için elektrikli diş fırçası bakıyorum"
- "Şu Sahibinden ilanı nasıl? <link>"

## Ortamlar
| Ortam | Çalışma şekli |
|---|---|
| Claude Code / masaüstü uygulaması | **Tam mod:** alt ajanlar, Chrome eklentisiyle tarama, araştırmanın otomatik olarak dosyaya kaydedilmesi |
| Normal Claude sohbeti | **Basit mod:** web araması ile çalışır. Bot korumalı sitelerde sonuçlar sınırlı olabilir. |

## Sürüm ve otomatik güncelleme kontrolü
Güncel sürüm: **1.4** (`VERSION` dosyasında yazar).

Skill her çalıştığında bu repodaki `VERSION` dosyasını okur ve yüklü sürümle karşılaştırır. Repodaki daha yeniyse sana sorar:
- **Evet** dersen ve ortamda kabuk/ağ erişimi varsa (ör. Claude Code), güncel dosyaları indirip o çalıştırmada onlarla devam eder.
- Telefonda ve normal sohbette dosyalar birebir indirilemez; skill bunu söyler, yüklü sürümle devam eder ve indirme linkini verir.
- Kalıcı güncelleme için `urun-arastirma-rehberi.skill` dosyasını indirip yeniden yüklemen gerekir. Claude yüklü skill'i kendisi değiştiremez. Yeniden yükleyene kadar skill her çalıştırmada aynı soruyu sorar.

Sürüm kontrolü için repo **herkese açık (public)** kalmalıdır.

### Yeni sürüm yayınlarken (sadece repo sahibi)
1. `urun-arastirma-rehberi/SKILL.md` içindeki **Sürüm** satırını artır (ör. 1.1 → 1.2).
2. `VERSION` dosyasına aynı numarayı yaz.
3. `urun-arastirma-rehberi.skill` paketini yeniden oluştur (klasörün zip'i, uzantısı `.skill`).
4. Hepsini aynı commit'te gönder.

Üç yer de aynı numarayı göstermezse kontrol yanlış sonuç verir.

## Dosyalar
- `VERSION`: güncel sürüm numarası (sürüm kontrolü bunu okur)
- `urun-arastirma-rehberi/SKILL.md`: ana talimatlar
- `urun-arastirma-rehberi/references/`: soru listesi, site kataloğu, erişim ve hız kuralları, ajan şablonları, çıktı şablonu, teslim kontrol listeleri
- `urun-arastirma-rehberi.skill`: yüklemeye hazır paket

## Skill'i düzeltme (1.2 ile)
- Repo sahibi herhangi bir sohbette "skill'i düzelt / güncelle" dediğinde Claude repoya yazmayı dener (gerekirse onay kartı çıkar), sürümü üç yerde artırır ve yayınlar. Diğer kullanıcılar bir sonraki çalıştırmada "yeni sürüm var" uyarısını görür.
- Repoya yazılamayan bir sohbetteyse düzeltme hafızaya "bekleyen düzeltme" olarak not edilir ve repoya yazılabilen ilk sohbette uygulanır.
- Repo sahibi dışındakilerin düzeltme istekleri repoya yazılmaz; sahibine iletilecek öneri metni verilir.

## Güncelleme kurulumu (1.3 ile)
Yeni sürüm varsa skill sorar: "Güncel sürümü senin için hazırlayayım mı?" Evet dersen Claude paketi sohbete gönderir; dosya kartından "skill olarak kaydet" (varsa) ya da indirip Ayarlar → Skills'ten yükleyerek tek adımda kurarsın. Claude yüklü skill'i kendi başına değiştiremez; son onay her zaman kullanıcıdadır.

## Özellik doğrulama (1.4 ile)
Teknik ürünlerde tablodaki ve öneride geçen her özellik, tam model koduyla üreticinin kendi sayfasından doğrulanır; doğrulanamayan ⚠️ ile işaretlenir. Benzer isimli varyantlarda (Pro / X / HyperSpeed vb.) bilginin doğru modelden geldiği ayrıca kontrol edilir. Basit ürünlerde (çorap, kablo) sadece önemli birkaç özellik kontrol edilir.
