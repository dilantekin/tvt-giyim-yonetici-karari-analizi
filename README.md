# TVT Giyim — Yönetici Kararı ve Senaryo Analizi

TVT Giyim kurgusal ve sentetik perakende verisi üzerinde Ağustos 2026 ürün–kanal katkısını, 90 günlük stok sayım güvenilirliğini (`stok.csv`) ve 5 yüzde puan indirim azaltma senaryosunu (%10 hacim kaybı dahil) inceleyen karar destek çalışmasıdır. Katkı sabit giderleri kapsamaz ve net kâr değildir.

## Öne Çıkan Bulgular
- **Ana kayıp kalemi:** `Sneaker / Pazaryeri` kombinasyonu 110 siparişte **-19.802,0 TL** katkı (oran `-0,170`) üretmiştir.
- **Senaryo sonuçları:** İndirimi 5 puan azaltmak katkıyı **-6.102,0 TL** seviyesine (%10 hacim kaybında **-5.491,8 TL**) taşır; katkı negatif kalmaya devam eder.
- **Stok riski:** `P05 (Depo)` son sayım tarihi (`2026-05-28`) 90 günlük güvenilirlik penceresinin dışındadır.

## Sınırlılıklar ve Sonraki Adımlar
- Katkı ile net kâr ayrımı korunmalı, fiyat esnekliği ölçülmeden kesin kâr iddiası kurulmamalıdır.
- Kasım planı öncesi `P05 (Depo)` yeniden sayılmalı; kanal bazlı trafik, dönüşüm oranı ve iade tarihleri veri setine eklenmelidir.

## Depo Yapısı
- `notebooks/tvt_giyim_executive_decision_analysis.ipynb` — Temizlenmiş analiz defteri
- `requirements.txt` — Gerekli Python paketleri
- `.gitignore` — Arşiv, çıktı ve yerel veri dosyası hariç tutma kuralları
