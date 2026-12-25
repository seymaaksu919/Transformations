# Boston Housing – Veri Analizi, Dönüşüm ve Doğrusal Regresyon

## 1. Proje Hakkında

Bu projede Boston Housing veri setini kullanarak konut fiyatlarını tahmin etmeyi amaçladım.

Proje kapsamında keşifsel veri analizi, veri dağılımlarının incelenmesi, çarpıklık analizi, veri dönüşümü ve Doğrusal Regresyon modeli uyguladım.

Ayrıca dönüşüm öncesi ve sonrası model performanslarını karşılaştırdım.

## 2. Veri Seti

Boston Housing veri seti, konut fiyatları ve konutların bulunduğu bölgelerin çeşitli özelliklerini içermektedir.

- **Bağımsız değişkenler (X):** Modelin tahmin yaparken kullandığı girdilerdir.
- **Bağımlı değişken (y):** Modelin tahmin etmek istediği değişkendir. Bu projede `MEDV` konut fiyatlarını temsil eder.

## 3. Keşifsel Veri Analizi (EDA)

İlk olarak Pandas kullanarak veri setinin boyutunu, sütunlarını ve eksik değerlerini inceledim.

Sayısal değişkenlerin dağılımlarını histogramlar ve KDE eğrileri ile görselleştirdim. Ardından değişkenlerin çarpıklık değerlerini hesapladım.

### 3.1. Çarpıklık (Skewness) Nedir?

Çarpıklık, bir veri dağılımının simetrik olup olmadığını gösteren istatistiksel bir ölçüdür.

- **Skewness ≈ 0:** Dağılım yaklaşık simetriktir.
- **Pozitif çarpıklık (+):** Dağılımın sağ tarafında uzun kuyruk bulunur.
- **Negatif çarpıklık (-):** Dağılımın sol tarafında uzun kuyruk bulunur.

Önemli nokta: Çarpıklığın işaretini verilerin çoğunlukta olduğu taraf değil, uzun kuyruğun yönü belirler.

Yüksek çarpıklık, bazı makine öğrenmesi algoritmalarında model performansını etkileyebilir. Bu nedenle uygun değişkenlerde dönüşüm uygulamayı değerlendirdim.

## 4. Veri Dönüşümü (Data Transformation)

Bazı değişkenlerin dağılımlarında çarpıklık gözlemledim. Bu çarpıklığı azaltmak ve dağılımları daha simetrik hâle getirmek amacıyla Yeo-Johnson ve Box-Cox dönüşümlerini kullandım.

### 4.1. Yeo-Johnson Dönüşümü

Yeo-Johnson, verilerdeki çarpıklığı azaltmak için kullanılan bir güç dönüşümü yöntemidir.

Aşağıdaki bağımsız değişkenlere uyguladım:

`CRIM`, `ZN`, `DIS`, `LSTAT`, `NOX`

**Neden kullandım?**

Bu değişkenlerin dağılımlarında çarpıklık gözlemledim. Yeo-Johnson ile dağılımları daha simetrik hâle getirmeyi amaçladım.

**Özellikleri:**
- Pozitif değerleri destekler.
- Sıfır değerleri destekler.
- Negatif değerleri destekler.
- Uygun lambda (λ) parametresini veriden tahmin eder.

### 4.2. Box-Cox Dönüşümü

Box-Cox, pozitif değerlerden oluşan verilerde çarpıklığı azaltmak için kullanılan bir güç dönüşümü yöntemidir.

Bu yöntemi bağımlı değişken olan `MEDV` üzerine uyguladım.

**Neden kullandım?**

`MEDV` değişkeninin sağa çarpık bir dağılıma sahip olduğunu gözlemledim. Box-Cox dönüşümüyle çarpıklığı azaltmayı amaçladım.

**Özellikleri:**
- Yalnızca sıfırdan büyük değerlerle çalışır.
- Lambda (λ) parametresi kullanır.
- Dağılımı daha simetrik hâle getirmeye yardımcı olur.

### 4.3. Yeo-Johnson ve Box-Cox Arasındaki Fark

| Özellik | Yeo-Johnson | Box-Cox |
|---|---|---|
| Kullanım amacı | Çarpıklığı azaltmak | Çarpıklığı azaltmak |
| Pozitif değerler | Destekler | Destekler |
| Sıfır değerleri | Destekler | Desteklemez |
| Negatif değerler | Destekler | Desteklemez |
| Projedeki kullanım | Seçilen X değişkenleri | MEDV |

### 4.4. Lambda (λ) Nedir?

Lambda, dönüşümün şeklini belirleyen parametredir.

Dönüşüm yöntemi, verinin dağılımına uygun lambda değerini otomatik olarak tahmin eder.

Lambda yalnızca 0 veya 1 değerlerini almak zorunda değildir. Negatif veya pozitif farklı değerler alabilir.

Box-Cox dönüşümünde bazı özel durumlar:
- λ = 1: Değerler yaklaşık olarak değişmeden kalır.
- λ = 0: Logaritmik dönüşüm uygulanır.
- λ = 0.5: Karekök dönüşümüne karşılık gelir.
- λ = -1: Ters değer dönüşümüne karşılık gelir.

Bu projede `MEDV` için elde edilen lambda değeri yaklaşık `0.19365` oldu.

### 4.5. Ters Box-Cox Dönüşümü (Inverse Box-Cox)

Box-Cox dönüşümü uygulandığında hedef değişkenin değerleri orijinal ölçeğinden farklı bir ölçeğe geçer.

Model de dönüştürülmüş değerlerle eğitildiği için tahminlerini aynı dönüştürülmüş ölçekte üretir.

Bu nedenle tahminleri gerçek `MEDV` ölçeğine geri çevirmek için ters Box-Cox dönüşümü uyguladım.

**İşlem sırası:**
1. `MEDV` değişkenine Box-Cox uyguladım.
2. Modeli dönüştürülmüş hedef değişkenle eğittim.
3. Tahminleri dönüştürülmüş ölçekte elde ettim.
4. Inverse Box-Cox ile tahminleri orijinal ölçeğe çevirdim.
5. Gerçek değerler ile tahminleri aynı ölçekte karşılaştırdım.

### 4.6. Veri Sızıntısı (Data Leakage)

Veri dönüşümlerinde eğitim ve test verilerini birbirinden ayrı tuttum.

- Eğitim verisine `fit_transform()` uyguladım.
- Test verisine yalnızca `transform()` uyguladım.

Bunun nedeni, test verisinin istatistiksel bilgilerinin eğitim aşamasında kullanılmasını önlemektir.

Böylece veri sızıntısı riskini azaltarak modelin performansını daha güvenilir şekilde değerlendirmeyi amaçladım.

## 5. Doğrusal Regresyon (Linear Regression)

Doğrusal Regresyon, bağımsız değişkenler ile bağımlı değişken arasındaki doğrusal ilişkiyi modelleyerek tahmin yapan denetimli öğrenme algoritmasıdır.

Bu projede konut fiyatlarını tahmin etmek için kullandım.

### 5.1. Artıklar (Residuals) Nedir?

Artıklar, modelin gerçek değerler ile tahmin ettiği değerler arasındaki farktır.

**Artık = Gerçek Değer - Tahmin Edilen Değer**

Örneğin:
- Gerçek değer: 300
- Tahmin edilen değer: 280
- Artık: 20

Artıkların dağılımı, modelin hatalarının nasıl davrandığını anlamamıza yardımcı olur.

### 5.2. Artıkların Normal Dağılımı

Klasik Doğrusal Regresyon'da bağımsız değişkenlerin normal dağılım göstermesi zorunlu değildir.

Ancak artıkların yaklaşık normal dağılım göstermesi, özellikle katsayılar için yapılan hipotez testleri ve güven aralıkları gibi istatistiksel çıkarımlar açısından önemlidir.

Artıkların normal dağılım göstermesi modelin tek başına iyi olduğunu kanıtlamaz. Bağımsızlık ve sabit varyans gibi diğer varsayımlar da değerlendirilmelidir.

## 6. Model Değerlendirme Metrikleri

Model performansını değerlendirmek için R² ve RMSE metriklerini kullandım.

### R² Skoru (Belirlilik Katsayısı)

Modelin hedef değişkendeki değişimi ne ölçüde açıkladığını gösterir.

Genellikle daha yüksek olması tercih edilir.

### RMSE (Kök Ortalama Kare Hata)

Modelin tahminleri ile gerçek değerler arasındaki hata miktarını ölçer.

Büyük hatalara daha fazla ağırlık verir. Daha düşük olması tercih edilir.

## 7. Model Performans Karşılaştırması

| Model | R² Skoru | RMSE |
|---|---:|---:|
| Orijinal Linear Regression | 0.6921 | 4.8798 |
| Dönüştürülmüş Linear Regression | 0.7658 | 4.2561 |

Dönüşüm uygulanan modelde R² skoru yükselirken RMSE değeri azaldı.

Bu sonuç, seçilen eğitim-test bölünmesinde dönüştürülmüş modelin daha iyi performans gösterdiğini ortaya koydu.

Ancak hem bağımsız değişkenlere hem de hedef değişkene dönüşüm uyguladığım için performans artışının hangi dönüşümden kaynaklandığını ayrı ayrı belirlemedim.

## 8. Mülakat Soruları ve Cevapları

**1. Çarpıklık (Skewness) nedir?**

Bir veri dağılımının simetrik olup olmadığını gösterir. Kuyruk sağa uzuyorsa pozitif, sola uzuyorsa negatif çarpıklık vardır.

**2. Neden veri dönüşümü uyguladınız?**

Bazı değişkenlerde çarpıklık gözlemledim. Dağılımları daha simetrik hâle getirmek amacıyla dönüşüm uyguladım.

**3. Box-Cox ve Yeo-Johnson arasındaki fark nedir?**

İkisi de çarpıklığı azaltmak için kullanılan güç dönüşümleridir. Box-Cox yalnızca pozitif değerleri desteklerken Yeo-Johnson sıfır ve negatif değerleri de destekler.

**4. Lambda (λ) nedir?**

Dönüşümün şeklini belirleyen parametredir. Yöntem, veriye uygun lambda değerini otomatik olarak tahmin eder. Lambda yalnızca 0 veya 1 olmak zorunda değildir.

**5. Dönüşüm veriyi kesin olarak normal dağılıma dönüştürür mü?**

Hayır. Çarpıklığı azaltmaya ve dağılımı daha simetrik hâle getirmeye yardımcı olur ancak normal dağılımı garanti etmez.

**6. Linear Regression için bağımsız değişkenlerin normal dağılım göstermesi gerekir mi?**

Hayır. Bağımsız değişkenlerin normal dağılması zorunlu değildir. Artıkların normal dağılımı özellikle istatistiksel çıkarımlar açısından önemlidir.

**7. Artık (Residual) nedir?**

Gerçek değer ile modelin tahmin ettiği değer arasındaki farktır. Modelin tahmin hatalarını gösterir.

**8. Artıkların normal dağılımı neden önemlidir?**

Özellikle klasik doğrusal regresyonda katsayılar için yapılan hipotez testleri ve güven aralıklarının güvenilirliği açısından önemlidir.

**9. Neden hedef değişkene Box-Cox uyguladınız?**

`MEDV` değişkeninde sağa çarpıklık vardı. Bu çarpıklığı azaltmak amacıyla Box-Cox dönüşümü kullandım.

**10. Neden Inverse Box-Cox uyguladınız?**

Modelin tahminleri dönüştürülmüş ölçekteydi. Tahminleri gerçek `MEDV` ölçeğine geri çevirmek ve gerçek değerlerle karşılaştırmak için ters dönüşüm uyguladım.

**11. Data Leakage nedir?**

Test verisine ait bilgilerin eğitim aşamasında kullanılmasıdır. Bu durum modelin performansının gerçekte olduğundan daha iyi görünmesine neden olabilir.

**12. Dönüşüm sonrasında model performansı arttı mı?**

Evet. R² skoru 0.6921'den 0.7658'e yükseldi, RMSE ise 4.8798'den 4.2561'e düştü. Ancak iki dönüşümü birlikte uyguladığım için hangisinin ne kadar katkı sağladığını ayrı ayrı test etmedim.

## 9. Sonuç

Bu projede veri dağılımlarını inceleyerek çarpıklık kavramını öğrendim ve uygun değişkenlere Yeo-Johnson ve Box-Cox dönüşümlerini uyguladım.

Ayrıca lambda parametresi, ters dönüşüm, veri sızıntısı, artıklar ve model değerlendirme metrikleri üzerinde çalıştım.

Dönüşüm uygulanan model, seçilen test verisi üzerinde orijinal modele göre daha iyi sonuç verdi.
