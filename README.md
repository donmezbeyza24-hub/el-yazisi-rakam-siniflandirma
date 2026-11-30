# El Yazısı Rakam Sınıflandırma (Handwritten Digit Classification)

Bu proje, `scikit-learn` kütüphanesindeki **Digits** veri setini kullanarak el yazısı rakamların (0–9) makine öğrenmesi algoritmaları ile sınıflandırılmasını, model karşılaştırmalarını ve hata analizini içeren uçtan uca bir veri bilimi çalışmasıdır.

## Veri Seti Hakkında
* **Kaynak:** `sklearn.datasets.load_digits`
* **Örnek Sayısı:** 1.797 adet gri tonlamalı görüntü
* **Boyut ve Özellikler:** Her bir görüntü 8x8 piksel boyutundadır (düzleştirilmiş 64 sayısal özellik). Piksel yoğunluk değerleri `0.0` ile `16.0` arasında değişmektedir.
* **Sınıf Dağılımı:** 0'dan 9'a kadar 10 farklı rakam sınıfı dengeli bir şekilde (sınıf başına 174–183 örnek) dağılmıştır ve veri setinde eksik değer bulunmamaktadır.

## Proje Adımları ve Metodoloji
1. **Keşifçi Veri Analizi (EDA):** Veri boyutları, sınıf dağılımları, piksel değer aralıkları incelenmiş ve örnek görüntüler görselleştirilmiştir.
2. **Veri Bölme (Train-Test Split):** Sınıf oranları korunarak (`stratify=y`) veri seti %80 eğitim (1.437 örnek) ve %20 test (360 örnek) olarak ayrılmıştır.
3. **Model Karşılaştırması:** Eğitim seti üzerinde 5 katlı çapraz doğrulama (`StratifiedKFold`) uygulanarak iki farklı yaklaşım değerlendirilmiştir:
   * **Lojistik Regresyon** (`StandardScaler` ön işlemesi ile)
   * **Random Forest Sınıflandırıcı** (200 karar ağacı ile)
4. **Test Değerlendirmesi ve Hata Analizi:** Çapraz doğrulamada daha yüksek başarı gösteren Random Forest modeli test seti üzerinde değerlendirilmiş; karmaşıklık matrisi (confusion matrix), yanlış tahmin edilen örneklerin görselleştirilmesi ve sınıfların ortalama piksel şablonları analiz edilmiştir.

## Elde Edilen Sonuçlar

### 5 Katlı Çapraz Doğrulama (Eğitim Seti)
| Model | Ortalama Doğruluk (Accuracy) | Ortalama Macro F1 Skoru |
| :--- | :---: | :---: |
| Lojistik Regresyon (StandardScaler) | %96.80 | 0.9679 |
| **Random Forest (200 Ağaç)** | **%97.63** | **0.9762** |

### Test Seti Performansı (Random Forest)
* **Test Doğruluğu:** %96.39 (360 örnekten 347 doğru, 13 yanlış tahmin)
* **Macro F1 Skoru:** 0.9634
* **Hata Analizi Özeti:** Model **4, 5 ve 7** rakamlarında %100 duyarlılık (recall) yakalamıştır. En sık yapılan hatalar **8** rakamının 1 veya 7 olarak, **9** rakamının ise 3, 7 veya 8 olarak tahmin edilmesinden kaynaklanmaktadır.

## Kurulum ve Çalıştırma

1. Depoyu bilgisayarınıza klonlayın:
   ```bash
   git clone [https://github.com/kullanici-adiniz/depo-adiniz.git](https://github.com/kullanici-adiniz/depo-adiniz.git)
   cd depo-adiniz
