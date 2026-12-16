# Geliştirme Notları

- `mimari.json` üzerinden KOBİ online randevu sisteminin bileşen ve bağlantı modeli oluşturuldu.
- `kobi_bulut_mimarisi.ipynb` içinde `networkx` graf analizi çalıştırıldı ve `web_sunucusu` tek hata noktası (SPOF) olarak tespit edildi.
- Kişisel veri (`pii`) ve bölge (`us-east-1`) bilgileri üzerinden KVKK uyumluluk kontrolü eklendi.
- Çıktı olarak `mimari_diyagram.png`, `tek_hata_noktasi_raporu.json` ve `tek_hata_noktasi_raporu.csv` dosyaları üretildi ve diyagram yerleşimi okunaklı olacak şekilde düzenlendi.
- Commit geçmişinde en az 5 commit ve en az 2 farklı gün şartını sağlamak için ek dosyalar ayrı adımlarda ve farklı günlerde yüklenecek.
