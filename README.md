# BIL545 – Veri Madenciliğinde İleri Konular | Proje 1

## 1. Proje Bilgileri

- **Üniversite:** Üsküdar Üniversitesi
- **Program:** Bilgisayar Mühendisliği Yüksek Lisans
- **Ders:** BIL545 – Veri Madenciliğinde İleri Konular
- **Dönem:** 2026–2027 Güz Dönemi
- **Grup:** Grup 11
- **Proje konusu:** 9.9 – Predict Students' Dropout and Academic Success
- **Teslim tarihi:** 29 Kasım 2026

## 2. Grup Üyeleri

| Ad Soyad | Öğrenci Numarası |
|---|---|
| Ebrar Durucan | 254309011 |
| Rümeysa Kandemir | 264309005 |
| Elif Korkmaz | 254327023 |

## 3. Projenin Amacı

Bu projenin amacı, öğrencilerin kayıt anındaki demografik, sosyoekonomik ve akademik özelliklerinden yararlanarak akademik başarı durumlarını tahmin etmektir.

Öğrencilerin akademik durumları üç sınıfta değerlendirilmektedir:

- **Dropout:** Okulu bırakma
- **Enrolled:** Eğitime devam etme
- **Graduate:** Mezuniyet

Proje kapsamında veri ön işleme, veri sızıntısı, sınıflandırma algoritmaları, istatistiksel model karşılaştırmaları, veri küpü ve birliktelik analizi yöntemleri uygulanmıştır. Python ortamında elde edilen sonuçlar Weka ile bağımsız olarak kontrol edilmiştir.

## 4. Veri Kümesi

**Veri kümesi:** Predict Students' Dropout and Academic Success

**Kaynak:** UCI Machine Learning Repository

**Veri kümesi bağlantısı:** [https://doi.org/10.24432/C5MC89](https://doi.org/10.24432/C5MC89)

**Lisans:** Creative Commons Attribution 4.0 International (CC BY 4.0)

| Özellik | Değer |
|---|---|
| Öğrenci sayısı | 4424 |
| Toplam sütun sayısı | 36 |
| Hedef değişken | Target |
| Sınıf sayısı | 3 |
| Nihai modelde kullanılan öznitelik sayısı | 19 |

Veri kümesi, Portekiz'deki Portalegre Politeknik Enstitüsünde öğrencilerin akademik durumlarının incelenmesi ve okulu bırakma riski taşıyan öğrencilerin erken belirlenmesi amacıyla oluşturulmuştur.

### Verinin İndirilmesi

Veri kümesi GitHub deposuna yüklenmemiştir. Colab defteri çalıştırıldığında veri kümesi aşağıdaki bağlantı üzerinden otomatik olarak yüklenmektedir:

[https://archive.ics.uci.edu/static/public/697/data.csv](https://archive.ics.uci.edu/static/public/697/data.csv)

## 5. Kullanılan Teknolojiler

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Joblib
- Weka
- GitHub

## 6. Proje Kapsamı

### Bölüm 1 – Veri, Ön İşleme ve Sızıntı

- 1.1 Veri künyesi
- 1.2 Keşifsel veri analizi
- 1.3 Eksiklik analizi
- 1.4 Kategorik kodlama
- 1.5 Veri sızıntısı deneyi
- 1.6 Baseline ve ilk model
- 1.7 Weka ile bağımsız kontrol

### Bölüm 2 – Sınıflandırma ve Model Değerlendirme

- 2.1 Model karşılaştırması
- 2.2 Karar ağacının yorumlanması
- 2.3 Optimist yanlılık ve Nested Cross Validation
- 2.4 İstatistiksel test
- 2.5 Proje 2'ye aktarılacak model ve çıktılar

### Bölüm 3 – Veri Küpü ve Birliktelik Analizi

- 3.1 Kısa veri küpü, Roll-up ve Drill-down
- 3.2 Birliktelik analizi kurulumu
- 3.3 Birliktelik kuralları ve ilgi ölçütleri
- 3.4 Weka ile bağımsız kontrol

## 7. Projenin Çalıştırılması

1. GitHub deposundaki [https://github.com/EbrarDurucan/proje1](https://github.com/EbrarDurucan/proje1) `proje1/` klasörüne gidiniz.
2. `BIL545_Proje1.ipynb` dosyasını indiriniz.
3. Dosyayı Google Colab ortamında açınız.
4. Çalışma Zamanı → Tümünü çalıştır seçeneğine tıklayınız.
5. Veri kümesi otomatik olarak yüklenecek ve analizler gerçekleştirilecektir.

Deneylerin tekrarlanabilirliğini sağlamak amacıyla rastgelelik tohumu `SEED = 42` olarak belirlenmiştir.

Google Colab: [https://colab.research.google.com/](https://colab.research.google.com/)

### Weka ile Bağımsız Kontrol

Weka kontrolleri için ilgili veri kümeleri ARFF formatına dönüştürülerek Weka Explorer ortamına aktarılır.

- **Weka sınıflandırma:** Explorer → Classify → ZeroR ve J48, Cross-validation, Folds = 10.
- **Weka Apriori:** Associate → Apriori; `lowerBoundMinSupport=0.01`, `metricType=Confidence`, `minMetric=0.45`, `numRules=100000`, `car=True`, `classIndex=-1`, `delta=0.99`, `upperBoundMinSupport=1.0`.

Python ve Weka sonuçlarının karşılaştırmaları defterin 1.7 ve 3.4 bölümlerinde bulunmaktadır.

Toplam çalışma süresi Colab ortamının donanımına ve çapraz doğrulama deneylerine bağlı olarak değişebilir.

### Dizin Yapısı

```bash
├── README.md
├── BIL545_Proje1_TamamlanmisSon_...ipynb  # Projenin tamamlanmış ve birleştirilmiş hali
└── proje1/
    ├── BIL545_Proje1_1.1-1.5.ipynb       # Elif Korkmaz'ın katkıları
    ├── BIL545_Proje1_TamamlanmisSo...ipynb # Rümeysa'nın katkıları
    └── son/                             # Ebrar Durucan'ın katkıları

```

Veri kümesi, ders yönergesine uygun olarak GitHub deposuna yüklenmemiştir. Veri yükleme adımları Colab defterinde bulunmaktadır.

## 8. Sonuçların Özeti

### Veri Ön İşleme ve Sızıntı Analizi

Veri kümesindeki gizli eksik değerler belirlenmiş, kategorik kodlama yöntemleri karşılaştırılmış ve veri sızıntısının model performansına etkisi incelenmiştir.

Nihai modelde kayıt anında kullanılabilen 19 öznitelik tercih edilmiş ve ön işleme işlemleri Pipeline içerisinde gerçekleştirilmiştir.

### Model Karşılaştırması

Proje kapsamında aşağıdaki modeller karşılaştırılmıştır:

- DummyClassifier
- Lojistik Regresyon (ilk model)
- Karar Ağacı
- k-NN
- Random Forest
- Gradient Boosting

Sınıf dağılımlarının dengesiz olması nedeniyle temel değerlendirme ölçütü olarak Macro F1, ek değerlendirme ölçütü olarak Balanced Accuracy kullanılmıştır.

Random Forest, temel model karşılaştırmasında 0.5149 ortalama Macro F1 skoru ile en başarılı model olarak belirlenmiştir.

### İstatistiksel Test

Random Forest ve Gradient Boosting modelleri arasındaki performans farkı 5×2 çapraz doğrulama eşleştirilmiş t-testi ile değerlendirilmiştir.

| Ölçüt | Sonuç |
|---|---|
| t-istatistiği | 3.1225 |
| Serbestlik derecesi | 5 |
| p-değeri | 0.0262 |
| Anlamlılık düzeyi | 0.05 |
| Seçilen model | Random Forest |

Uygulanan test kapsamında iki model arasındaki performans farkı istatistiksel olarak anlamlı bulunmuştur. Proje 2'ye aktarılacak model olarak Random Forest seçilmiştir.

### Birliktelik Analizi

Öğrencilerin özellikleri ile akademik durumları arasındaki ilişkiler destek, güven, Lift ve Kulczynski ölçütleri kullanılarak değerlendirilmiştir.

- Burslu, kadın, 20 yaş ve altında ve giriş puanı 140–159 aralığında olan öğrencilerin %86.90'ının mezun olduğu görülmüştür.
- Burssuz, erkek, 25–34 yaş aralığında, giriş puanı 120'nin altında olan ve gündüz öğretiminde eğitim gören öğrencilerin %76.54'ünün okulu bıraktığı görülmüştür.
- En yüksek Lift değeri 2.3830 olarak hesaplanmıştır.

Elde edilen birliktelik kuralları neden-sonuç ilişkisi değil, istatistiksel ilişki ifade etmektedir.

### Weka ile Bağımsız Kontrol

Python ortamında elde edilen birliktelik analizi sonuçları Weka Apriori algoritması ile karşılaştırılmıştır.

| Kural | Python Güven | Weka Güven |
|---|---:|---:|
| Mezuniyet | 0.8690 | 0.87 |
| Okulu bırakma | 0.7654 | 0.77 |
| Cinsiyet koşulu kaldırılmış | 0.7500 | 0.75 |

İncelenen kuralların öncül sayıları, ortak görülme sayıları ve destek değerleri eşleşmiştir. Güven değerlerindeki küçük farklılıklar Weka'nın yuvarlama işleminden kaynaklanmaktadır.

## 9. Proje 2'ye Aktarılacak Çıktılar

Colab defteri çalıştırıldığında Proje 2'de kullanılmak üzere aşağıdaki dosyalar oluşturulmaktadır:

| Dosya | Açıklama |
|---|---|
| `p1_temiz_veri.csv` | Temizlenmiş veri kümesi |
| `p1_hat.joblib` | Ön işleme hattı ve eğitilmiş model |
| `p1_protokol.json` | Model ve değerlendirme protokolü |
| `p1_veri_kunyesi.md` | Veri kümesi bilgileri |

## 10. Katkı Beyanı

| Grup Üyesi | Çalıştığı Alt Başlıklar | Sunumda Anlattığı Alt Başlıklar |
|---|---|---|
| Elif Korkmaz | 1.1, 1.2, 1.3, 1.4, 1.5 | 1.1, 1.2, 1.3, 1.4, 1.5 |
| Rümeysa Kandemir | 1.6, 1.7, 2.1, 2.2, 2.3 | 1.6, 1.7, 2.1, 2.2, 2.3 |
| Ebrar Durucan | 2.4, 2.5, 3.1, 3.2, 3.3 | 2.4, 2.5, 3.1, 3.2, 3.3 |

Katkıların ayrıntıları Colab defterindeki katkı beyanı bölümünde belirtilmektedir.

## 11. Yapay Zekâ Kullanım Beyanı

Proje kapsamında ChatGPT; kod geliştirme, kod düzenleme, yöntemlerin uygulanması, hata tespiti ve çözüm üretme aşamalarında yardımcı araç olarak kullanılmıştır.

Elde edilen sonuçların kontrolü ve nihai değerlendirmeler grup üyeleri tarafından gerçekleştirilmiştir.

## 12. Proje Sunum Videosu

Proje kapsamında gerçekleştirilen analizler, kullanılan yöntemler ve elde edilen sonuçlar grup üyeleri tarafından sunum videosunda açıklanmıştır.

**Sunum Link:** [https://drive.google.com/file/d/1KyvySrDjfm_ODyKlUgH1w_uyednlLVLC/view?usp=sharing](https://drive.google.com/file/d/1KyvySrDjfm_ODyKlUgH1w_uyednlLVLC/view?usp=sharing)

## 13. Kaynaklar

- Kaufman, S., Rosset, S., Perlich, C., & Stitelman, O. (2012). Leakage in data mining: Formulation, detection, and avoidance.
- Dietterich, T. G. (1998). Approximate statistical tests for comparing supervised classification learning algorithms.
- Wu, T., Chen, Y., & Han, J. (2010). Re-examination of interestingness measures in pattern mining: A unified framework.
- Realinho, V., Vieira, M., Machado, J., & Baptista, L. (2021). Predict students' dropout and academic success. UCI Machine Learning Repository. [https://doi.org/10.24432/C5MC89](https://doi.org/10.24432/C5MC89)
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python.
- Scikit-learn Documentation: [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)
- Weka: [https://www.cs.waikato.ac.nz/ml/weka/](https://www.cs.waikato.ac.nz/ml/weka/)
