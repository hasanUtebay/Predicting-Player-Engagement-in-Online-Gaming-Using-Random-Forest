# Predicting Player Engagement in Online Gaming Using Random Forest

 Bu proje, çevrimiçi oyun platformlarındaki oyuncu bağlılığını (engagement) sınıflandırmak ve iş süreçlerini optimize etmek amacıyla **Random Forest** algoritmasını kullanan bir makine öğrenmesi çalışmasıdır. 40.034 oyuncu verisi üzerinde yapılan analizler sonucunda model, %91 doğruluk oranına ulaşmıştır.

## 📊 Proje Özeti
* **Model:** Random Forest Sınıflandırma.
* **Genel Doğruluk (Accuracy):** %91.
* **AUC-ROC Skoru:** 0.9418.
* **Hedef Değişken:** EngagementLevel (Düşük: 0, Orta: 1, Yüksek: 2).

## 📋 Veriseti Tanımı
Çalışmada kullanılan veriseti 40.034 kayıt ve 12 farklı özellikten oluşmaktadır.
* **Demografik Veriler:** Yaş ve Konum.
* **Davranışsal Metrikler:** Oyun süresi (PlayTimeHours), Haftalık oturum sayısı (SessionsPerWeek) ve Ortalama oturum süresi (AvgSessionDurationMinutes).
* **Oyun İçi Veriler:** Oyun zorluğu, seviye, açılan başarımlar ve oyun içi satın alımlar.

## 🛠️ Uygulanan Metodoloji

### 1. Veri Ön İşleme ve Mühendislik
* **Eksik Veri:** Verisetinde eksik değer bulunmamaktadır.
* **Kodlama:** Kategorik değişkenler (Cinsiyet, Konum, Oyun Türü vb.) `LabelEncoder` kullanılarak dönüştürülmüştür.
* **Yeni Özellik (Efficiency Index):** Toplam oyun süresinin haftalık oturum sayısına oranlanmasıyla üretilen bu sentetik özellik, modelin tahmin gücünü artırmıştır.

### 2. Model Mimarisi ve Hiperparametreler
Model, karmaşık ve doğrusal olmayan ilişkileri öğrenebilmesi için şu parametrelerle yapılandırılmıştır:
* **n_estimators:** 200 (Model varyansını azaltmak için seçilen ağaç sayısı).
* **max_depth:** None (Ağaçların saf hale gelene kadar büyümesine izin verilmiştir).
* **min_samples_split:** 2 (Yerel kalıpların daha detaylı öğrenilmesi sağlanmıştır).

## 📈 Performans Analizi
Modelin sınıf bazlı performans sonuçları aşağıdadır:

| Sınıf | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- |
| **High** | 0.92 | 0.87 | 0.90 |
| **Low** | 0.91 | 0.88 | 0.89 |
| **Medium** | 0.91 | 0.94 | 0.92 |

> **Öne Çıkan Bulgular:** Tahminleme sürecinde en etkili özellikler sırasıyla `SessionsPerWeek` (~0.32) ve `AvgSessionDurationMinutes` (~0.31) olarak belirlenmiştir[cite: 51].

## 💼 İş Çıkarımları
* **Segmentasyon:** Yüksek bağlılık gösteren oyuncuların erkenden tespiti, kaynakların bu gruba daha verimli aktarılmasını sağlar.
* **Churn Önleme:** Düşük bağlılık gösteren oyunculara yönelik zamanında müdahalelerle oyuncu kaybı azaltılabilir.
* **Büyüme Stratejisi:** Orta seviye bağlılığı olan oyuncular, kişiselleştirilmiş içeriklerle üst segmentlere taşınabilir.

## 🚀 Kurulum ve Kullanım

### Gereksinimler (Requirements)
Bu projeyi çalıştırmak için aşağıdaki Python kütüphanelerine ihtiyaç vardır:
* `pandas` (Veri manipülasyonu)
* `numpy` (Sayısal işlemler)
* `scikit-learn` (Model eğitimi ve ön işleme)
* `matplotlib` (Görselleştirme)
* `seaborn` (Gelişmiş görselleştirme)

Yüklemek için:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

Yazar: Hasan UTEBAY

E-posta: hasanutebay@gmail.com


Kurum: İstinye Üniversitesi, Lisansüstü Eğitim Enstitüsü, Bilgisayar Mühendisliği

