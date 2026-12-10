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

## Dosyalar
- `urun-arastirma-rehberi/SKILL.md`: ana talimatlar
- `urun-arastirma-rehberi/references/`: soru listesi, site kataloğu, erişim ve hız kuralları, ajan şablonları, çıktı şablonu, teslim kontrol listeleri
- `urun-arastirma-rehberi.skill`: yüklemeye hazır paket
