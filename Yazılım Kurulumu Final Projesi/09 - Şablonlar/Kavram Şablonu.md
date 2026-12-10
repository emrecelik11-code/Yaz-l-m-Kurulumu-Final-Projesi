
# Fly-by-Wire (Elektrikli Uçuş Kontrol Sistemi)

Fly-by-Wire (FBW), pilotun kumanda kolu ve pedallarla verdiği hareket komutlarının geleneksel çelik halatlar ve mekanik bağlantılar yerine elektrik sinyallerine dönüştürülerek uçuş bilgisayarları üzerinden kontrol yüzeylerine iletilmesidir. Bu sistem, uçağın aerodinamik kararlılığını sürekli denetleyerek pilotun kontrol yükünü azaltır ve güvenli uçuş sınırlarının dışına çıkılmasını engeller. Modern savaş uçaklarında ve ticari yolcu uçaklarında hassasiyet ve ağırlık tasarrufu sağlamak amacıyla temel standartlardan biri haline gelmiştir.

## Temel Özellikler ve Çalışma Mantığı
- **Temel ilke:** Pilot komutları sayısal sensörlerle okunur, uçuş kontrol bilgisayarlarında işlenir ve aktüatörler aracılığıyla kanatçık, dümen ve flap gibi yüzeylere elektriksel olarak iletilir.
- **Öne çıkan avantaj:** Mekanik bağlantı ağırlığını ortadan kaldırır, yüksek manevra kabiliyeti sunar ve aerodinamik olarak kararsız gövdelerin dahi stabil uçmasını sağlar.
- **Sınırlılık / dikkat edilmesi gereken nokta:** Yazılım ve sensör bütünlüğüne bağlı olduğu için çok katmanlı yedeklilik (triple/quadruple redundancy) gerektirir; geliştirme ve sertifikasyon süreci yüksek maliyetlidir.

## Bağlantılı Notlar
- [[Savaş Uçağı Nesilleri]]
- [[AESA Radar Sistemleri]]

## Somut Örnek veya Uygulama
4. ve 5. nesil savaş uçaklarında (örneğin F-16 ve [[Milli Muharip Uçak KAAN]]) pilotun ani manevra komutları uçuş bilgisayarları tarafından anlık olarak filtrelenip sınırlandırılarak uçağın stall veya aşırı G yüküne girmesi önlenir.

#kavram #aviyonik #ucus-kontrolu

