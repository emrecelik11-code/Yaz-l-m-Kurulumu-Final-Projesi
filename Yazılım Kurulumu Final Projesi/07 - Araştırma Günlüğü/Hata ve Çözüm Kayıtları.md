
# Hata ve Çözüm Kayıtları

Bu not, Obsidian bilgi bankasının oluşturulması ve Git/GitHub sürüm kontrolü sürecinde karşılaşılan teknik sorunları ve uygulanan çözümleri düzenli biçimde kaydetmek için hazırlanmıştır. Her kayıt, sorunun ne olduğunu, neden kaynaklandığını ve nasıl giderildiğini netleştirecek şekilde tutulur.

## Kayıt 1: Obsidian'da Yeni Not Açarken Metnin Dosya Adına Yapışması
- **Sorun:** Yeni not oluşturulurken uzun metin veya özel karakter içeren ifade yanlışlıkla dosya adı alanına yapıştırıldığında geçersiz karakter uyarısı alındı.
- **Neden:** Dosya sistemlerinde `/`, `\`, `:`, `*`, `?`, `"`, `<`, `>` ve `|` gibi karakterlerin dosya adında kullanılmasına izin verilmez.
- **Çözüm:** Dosya adı alanı temizlenerek yalnızca geçerli ve kısa bir not başlığı girildi, asıl içerik ise notun metin düzenleme alanına yapıştırıldı.
- **İlgili Notlar:** [[2026-12-10]]

## Kayıt 2: Not İçinde Çift Başlık Görünümü
- **Sorun:** Notun en üstünde dosya adından gelen başlık ile not içeriğinin ilk satırındaki `# Başlık` ifadesi birlikte görünerek sayfada iki ayrı başlık oluşturdu.
- **Neden:** Obsidian, not başlığını dosya adından otomatik gösterir; metin içine ayrıca birinci seviye (`#`) başlık eklendiğinde ikisi üst üste veya peş peşe görünür.
- **Çözüm:** Görünümü sadeleştirmek için not gövdesindeki fazla başlık satırı düzenlendi veya kaldırıldı.
- **İlgili Notlar:** [[Havacılık Tarihi ve Gelişimi]]

## Kayıt 3: Git ve Branch İş Akışında Sürüm Takibi
- **Sorun:** İlk klasör ve not iskeleti `master` dalında kaydedildikten sonra yeni eklenecek notların doğrudan ana dala mı yoksa ayrı bir dala mı alınacağı konusunda karışıklık yaşandı.
- **Neden:** Yeni özellik veya içerik setlerini ayrı bir dalda geliştirip tamamladıktan sonra ana dalla birleştirmek daha kontrollü bir sürüm geçmişi sağlar.
- **Çözüm:** Yeni not ve şablon eklemeleri için `versiyon2-notlar` dalı oluşturularak değişiklikler bu dal üzerinde toplanmaya başlandı.
- **İlgili Notlar:** [[Havacılık Teknolojileri Bilgi Bankası]]

#hata-cozumu #uygulama #git
