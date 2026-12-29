# Academic AI Detector

**SSD 3264 – Akademik Yapay Zekâya Giriş (2026–2027 Güz)** final projesi kapsamında geliştirilen; üniversiteler, enstitüler, bilimsel dergiler, akademisyenler ve öğrenciler için tasarlanmış **yapay zekâ destekli akademik araştırma, analiz ve denetim platformudur.**

---

## Proje Amacı ve Kapsamı
Academic AI Detector, yalnızca metin üreten basit bir araç değil; bilimsel çalışmaların araştırılmasını, kaynakça-atıf uyumunun incelenmesini, kurumsal yazım kurallarına göre denetlenmesini ve güvenilirlik analizlerinin yapılmasını tek bir çatı altında toplayan bütünleşik bir denetim motorudur.

## Temel ve Özgün Özellikler
* **Kaynakça ve Metin İçi Atıf Analizi:** Metinde atıf yapılan ancak kaynakçada bulunmayan, kaynakçada yer alan ancak metinde atıf yapılmayan ve eşleşen kaynakları bağlamlarıyla birlikte raporlar.
* **Dinamik Kural ve Standart Denetim Motoru:** Üniversite, enstitü ve dergilerin kendi yazım kurallarını (özet kelime sınırı, anahtar kelime sayısı, zorunlu bölümler, atıf stili vb.) tanımlayıp yüklenen dokümanları bu kurallara göre denetlemesini sağlar.
* **Halüsinasyon ve Bilgi Doğrulama:** Doğrulanamayan iddiaları doğrudan "yanlış" olarak işaretlemez; *Doğrulanamadı / Belirsiz — Ek İnceleme Gerekli* etiketi ve güvenilirlik notuyla belirsizliği açıkça belirtir.
* **Yapay Zekâ Kullanım Analizi:** Kesin bir akademik ihlal kararı üretmez; sözcük çeşitliliği, cümle uzunluğu değişkenliği ve kalıp ifade yoğunluğu gibi dilsel göstergelere dayalı destekleyici bir risk oranı sunar.
* **Canlı Literatür Tarama:** **Crossref REST API** entegrasyonu ile gerçek akademik yayınları tarar, atıf sayılarını ve DOI bağlantılarını listeler.
* **Rapor Geçmişi:** Geçmiş denetimleri uyum yüzdesi, atıf hatası ve risk göstergeleriyle kayıt altında tutar.

## Sistem Mimarisi (Akış)
```text
[Doküman Yükleme (PDF / TXT / Metin)]
                │
                ▼
     [Metin ve Bölüm Ayrıştırma]
                │
     ┌──────────┼──────────┬──────────────┐
     ▼          ▼          ▼              ▼
[Atıf &     [Dinamik    [Bilgi         [YZ Risk
Kaynakça    Kural       Doğrulama /    Göstergesi
Eşleştirme] Motoru]     Crossref API]  Analizi]
     └──────────┼──────────┴──────────────┘
                ▼
   [Etkileşimli Görsel Rapor & Geçmiş]
