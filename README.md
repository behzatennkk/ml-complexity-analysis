# Yapay Zekâ Algoritmalarında Zaman, Bellek, Enerji ve Performans Karmaşıklığının Deneysel Analizi

CSE303 / BYM303 / MEK351 Algoritma Analizi dersi dönem projesi kapsamında geliştirilen bu repoda, klasik makine öğrenmesi algoritmalarının aynı sınıflandırma problemi üzerindeki davranışları dört ana boyutta (çalışma süresi, bellek tüketimi, enerji harcaması ve tahmin başarısı) deneysel olarak incelenmiştir.

## Kullanılan Veri Seti
Deneylerde OpenML platformundan alınan **Students' Dropout and Academic Success** (ID: `46960`) veri seti kullanılmıştır. Veri seti 4.424 üniversite öğrencisine ait 36 öznitelikten oluşmakta olup öğrencilerin akademik durumunu 3 sınıfta (`Dropout`, `Enrolled`, `Graduate`) modellemektedir.

## Değerlendirilen Modeller
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM - RBF)
- Decision Tree
- Random Forest

## Deney Düzeni ve Ölçüm Yöntemi
- **Tekrar Sayısı:** Sonuçların tek koşuma bağlı kalmaması için her model ve veri boyutu kombinasyonu 5 farklı seed (`42, 100, 2024, 7, 99`) ile tekrarlanmış, ortalama ve standart sapma değerleri hesaplanmıştır.
- **Veri Ölçeklenmesi:** Modellerin veri büyüklüğüne bağlı maliyet değişimini görmek amacıyla eğitim setinin %20, %40, %60, %80 ve %100'lük dilimleri ayrı ayrı test edilmiştir.
- **Aşama Ayrımı:** Eğitim (`fit`) ve tahmin (`predict`) süreçleri birbirinden bağımsız olarak ölçülmüştür.
- **Kullanılan Araçlar:** Süre ölçümleri `time.perf_counter()`, anlık en yüksek bellek (Peak RAM) `tracemalloc`, enerji tüketimi (Joule/Wh) `CodeCarbon` ve sınıflandırma metrikleri (Accuracy, Precision, Recall, F1) `scikit-learn` ile alınmıştır.
## Kurulum ve Çalıştırma

Gerekli paketlerin kurulumu için:
```bash
pip install scikit-learn pandas numpy matplotlib seaborn psutil codecarbon