# KOBİ Online Randevu Sistemi — Kod Olarak Bulut Mimarisi

Bu proje, küçük ve orta ölçekli işletmeler (KOBİ) için tasarlanan bir online randevu sisteminin bulut bileşenlerini yapılandırılmış bir veri modeli (`mimari.json`) üzerinden temsil eder; bileşenler arası bağlantıları graf modeliyle analiz ederek **tek hata noktalarını (Single Point of Failure - SPOF)** tespit eder ve veri yerleşimi açısından **KVKK** uyumluluk uyarıları üretir.

## Proje Yapısı ve Dosyalar

- `mimari.json`: Bulut bileşenlerini (`yuk_dengeleyici`, `web_sunucusu`, `veritabani`, `depolama`, `yz_servisi`, `yedek`), bölge/konum bilgilerini, kişisel veri (`pii`) durumunu ve aralarındaki bağlantı ilişkilerini tanımlar.
- `kobi_bulut_mimarisi.ipynb`: Mimarinin yüklenmesi, `networkx` ile graf oluşturulması, tek hata noktası analizi, KVKK kontrolü ve çıktı dosyalarının üretilmesini içeren çalışma not defteri.
- `requirements.txt`: Analiz ve görselleştirme için kullanılan Python kütüphane bağımlılıklarını listeler.
- `mimari_diyagram.png`: Bulut bileşenleri ve bağlantı yapısını gösteren mimari diyagram görseli.
- `tek_hata_noktasi_raporu.json`: Tek hata noktası analizinin ve bulguların JSON formatındaki çıktısı.
- `tek_hata_noktasi_raporu.csv`: Tek hata noktası analizinin ve bulguların CSV formatındaki çıktısı.

## Kurulum ve Çalıştırma

1. Gerekli Python paketlerini yükleyin:
   ```bash
   pip install -r requirements.txt 
