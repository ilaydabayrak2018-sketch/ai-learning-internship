# LLM Çıktıları 

- **Araç:** Gemini Plus
- **Tarih:** 16 Aralık 2026
- **İlgili Rehber:** `10_prompt_engineering_mini_guide.docx`


## Basit (Simple) Prompt Çıktısı

Eksik değerleri satır veya sütun silerek atmak yerine doldurmaya (imputation) karar vermeden önce, veri yapısını ve eksikliğin nedenini netleştirmek gerekir. Yanlış doldurma; dağılımı bozabilir, yapay bir kesinlik yaratabilir veya veri sızıntısına (data leakage) yol açabilir. Aşağıda doldurma öncesi yapman gereken temel kontrolleri ve sütun tipine göre seçebileceğin başlıca doldurma yöntemlerini bulabilirsin.

### 1. Doldurma Öncesi Yapılması Gereken Kontroller

- Eksik Oranını ve Örüntüsünü İncele: Her sütundaki eksik değer yüzdesini hesapla. Çok yüksek oranda eksik içeren sütunlarda (örneğin %70–%80 üzeri) doldurma çoğu zaman gürültü üretir; düşük oranlarda ve örneklem büyüklüğü uygunsa silme ya da doldurma birlikte değerlendirilir. Eksiklerin birlikte ortaya çıkıp çıkmadığına bak.
- Eksiklik Mekanizmasını (MCAR, MAR, MNAR) Değerlendir:
  - MCAR (Missing Completely at Random): Eksikliğin diğer değişkenlerle veya gözlemlenmemiş değerlerle ilişkisi yoktur.
  - MAR (Missing at Random): Eksiklik, veri setindeki diğer gözlemlenen değişkenlerle açıklanabilir (örneğin belirli bir yaş grubunda veya gelir bandında yanıtın daha sık boş bırakılması).
  - MNAR (Missing Not at Random): Eksikliğin nedeni doğrudan eksik olan değerin kendisiyle veya gözlemlenemeyen bir faktörle ilişkilidir (örneğin çok yüksek ya da çok düşük değerlerin kasıtlı/sistematik raporlanmaması).
- Dağılım, Çarpıklık ve Aykırı Değerleri Kontrol Et: Sayısal sütunlarda histogram/kutu grafiği ve çarpıklık (skewness) inceleyerek normal dağılıma yakın mı, çarpık mı yoksa uç değer (outlier) barındırıyor mu bak.
- Grup ve Zaman Bağlamını Araştır: Veri zamana bağlı bir seri mi (zaman serisi/panel veri) yoksa belirli bir gruba (müşteri, bölge, kategori, cihaz vb.) göre mi kümeleniyor? Komşu zaman adımları veya grup içi değerler güçlü bilgi taşıyabilir.
- Hedef Değişken (Target) İlişkisi ve Veri Sızıntısını Önle: Doldurma parametrelerini (ortalama, medyan, mod, imputer modeli) tüm veri seti üzerinden değil, yalnızca eğitim (train) seti üzerinden öğrenip validation ve test setlerine uygulamalısın. Ayrıca eksik olmanın kendisinin bilgi taşıyıp taşımadığını düşün (gerekirse missing indicator / eksik bayrağı sütunu eklemek).

### 2. Sayısal Sütunlar İçin Doldurma Yöntemleri

| Yöntem | Ne Zaman Uygun? | Dikkat Edilmesi Gerekenler |
| :--- | :--- | :--- |
| Medyan (Median) | Çarpık dağılımlarda ve aykırı değerler varken | Aykırı değerlere ortalamadan çok daha dayanıklıdır; hızlı ve sağlam bir başlangıç (baseline) sunar. |
| Ortalama (Mean) | Yaklaşık simetrik, aykırı değeri az sayısal değişkenlerde | Aykırı değerler ortalamayı çeker; dağılımın varyansını daraltır. |
| Grup İçi Medyan / Ortalama | Eksikliğin MAR olduğu ve başka bir kategorik/grup sütunuyla güçlü ilişki bulunduğu durumlarda | Örneğin aynı kategori veya segment içindeki medyan ile doldurmak genel medyandan daha tutarlı olabilir. |
| KNN Imputer | Sayısal özellikler arasında yerel benzerlik ilişkisi güçlü ve veri boyutu orta seviyedeyse | Önce ölçeklendirme (scaling) yapmak önemlidir; yüksek boyutta ve büyük veri setlerinde yavaşlayabilir. |
| IterativeImputer (MICE yaklaşımı) | Diğer değişkenlerle çok değişkenli (lineer/regresyon) ilişkiler varsa | Değişkenleri sırayla diğerlerinden tahmin ederek iteratif doldurur; karmaşıklık ve hesaplama maliyeti artar. |
| İleri / Geri Doldurma (ffill / bfill) veya İnterpolasyon | Sıralı zaman serilerinde kısa süreli boşluklarda | Gelecekten bilgi sızdırmamaya (bfill kullanımına) ve zaman aralıklarının düzenliliğine dikkat edilmelidir. |

### 3. Kategorik Sütunlar İçin Doldurma Yöntemleri

- Mod (En Sık Kategori) ile Doldurma: Eksik oranı düşükse ve baskın kategori mantıklıysa hızlı bir seçenektir. Ancak en sık sınıfı daha da şişirerek sınıf dengesizliğini artırabilir.
- Yeni Bir Kategori ("Missing" / "Unknown") Oluşturma: Eksiklik rastgele değilse (özellikle MNAR şüphesi varsa) veya "bilinmiyor" bilgisi model için anlamlıysa en güvenli ve şeffaf yaklaşımlardan biridir.
- Grup Bazlı Mod: Eksikliğin başka bir değişkenle ilişkili olduğu durumlarda (örneğin alt kategoriye göre ana kategori) grup içi en sık değer kullanılabilir.
- Model Tabanlı / KNN Yaklaşımları: Uygun kodlama ve ön işleme adımlarıyla diğer değişkenlerden yola çıkarak kategori tahmini yapılabilir; ancak ek maliyet ve hata yayılımı riski değerlendirilmelidir.

### 4. Kararı Netleştirme Önerisi

Doldurma yöntemini tek bir sezgisel tercihe bırakmak yerine, ön işleme adımını bir pipeline içine alıp çapraz doğrulama (cross-validation) ile farklı stratejileri (örneğin medyan/mod baseline ile grup bazlı veya KNN/Iterative doldurmayı) aynı model ve metrikler üzerinde karşılaştırmak en sağlıklı yaklaşımdır.

Hangi tür bir problem üzerinde çalışıyorsun (örneğin sınıflandırma, regresyon veya zaman serisi) ve veri setindeki eksik oranları yaklaşık ne durumda?

---

## Role-Based (Rol Tabanlı) Prompt Çıktısı

Eksik değerleri doldurmaya (imputation) geçmeden önce verinin neden ve nasıl eksik olduğunu anlamak, yanlış doldurmanın modeline veya analizine sahte örüntüler taşımasını engeller. Doldurma işlemi veri sızıntısını (data leakage) önlemek için her zaman eğitim/analiz sınırlarına dikkat edilerek uygulanmalıdır.

### 1. Doldurma Öncesi Yapılması Gereken Kontroller

- Eksik Oran ve Sütun/Satır Etkisi: Her sütundaki eksik yüzdesini (isna().mean()) ve eksiklerin satırlara nasıl dağıldığını incele. Çok yüksek eksik oranına sahip veya bilgi taşımayan sütunlarda doldurma yerine sütunu bırakmak ya da farklı bir strateji izlemek gerekebilir.
- Eksiklik Mekanizması (MCAR, MAR, MNAR):
  - MCAR (Missing Completely at Random): Eksiklik tamamen rastgeledir; diğer değişkenlerle veya eksik değerin kendisiyle ilişkisi yoktur.
  - MAR (Missing at Random): Eksiklik, gözlemlenen diğer değişkenlere bağlıdır (örneğin belirli bir gelir grubunda veya bölgede kaydın daha sık eksik olması).
  - MNAR (Missing Not at Random): Eksiklik, eksik olan değerin kendi yapısıyla ilişkilidir (örneğin yüksek borcu veya geliri olan kişilerin bu alanı bilerek boş bırakması).
- Dağılım ve Aykırı Değer (Outlier) Kontrolü: Sayısal sütunun çarpık (skewed) olup olmadığına ve uç değerler içerip içermediğine bak. Çarpık dağılım ve aykırı değerler ortalama gibi hassas istatistikleri bozar.
- Grup ve Zamansal Bağlam: Gözlemler birbirinden bağımsız mı, yoksa kullanıcı/cihaz/şehir/zaman serisi gibi gruplara mı bağlı? Zaman serisinde rastgele doldurma gelecekten bilgi sızdırabilir.
- Veri Sızıntısı (Data Leakage) Koruması: İstatistiksel parametreleri (ortalama, medyan, mod, komşular veya model parametreleri) yalnızca eğitim setinden (fit) öğren; doğrulama ve test setlerine yalnızca transform uygula. (Gerekirse doldurma adımını eksik göstergesi —missing indicator— ile destekleyip MNAR sinyallerini koru.)

### 2. Sayısal Sütunlar İçin Doldurma Yöntemleri

| Yöntem | Ne Zaman Seçilir? | Teknik Avantaj ve Dikkat Edilecek Nokta |
| :--- | :--- | :--- |
| Medyan (Median) | Dağılım çarpıksa veya aykırı değer varsa; hızlı ve sağlam bir temel isteniyorsa | Aykırı değerlere dayanıklıdır; ancak varyansı düşürür ve değişkenler arası ilişkiyi zayıflatır. |
| Ortalama (Mean) | Dağılım yaklaşık simetrikse ve aykırı değer etkisi azsa | Hesaplaması kolaydır fakat uç değerlerden çabuk sapar ve dağılımı merkezde sıkıştırır. |
| Grup Bazlı İstatistik (Grup Medyanı / Ortalaması) | MAR durumu varsa ve eksiklik kategori/segment ile güçlü ilişkiliyse | Örneğin eksik maaşı veya tutarı genel ortalama yerine aynı kategori/segment içindeki medyanla doldurmak daha tutarlıdır. |
| KNN Imputer | Eksiklik diğer sayısal/ölçeklenmiş özelliklerle yerel benzerlik gösteriyorsa ve veri boyutu makulse | Benzer komşulara bakar; ancak öncesinde ölçeklendirme (scaling) gerekir ve büyük veride maliyetlidir. |
| İteratif / Çok Değişkenli Doldurma (IterativeImputer / MICE) | Değişkenler arasında doğrusal veya doğrusal olmayan güçlü ilişkiler varsa | Diğer sütunlardan tahmin kurarak iteratif doldurur; daha gerçekçi ilişkiler korur fakat aşırı öğrenmeye (overfitting) dikkat edilmelidir. |
| Zaman Serisi Yöntemleri (ffill / İnterpolasyon) | Veri sıralı zaman serisiyse ve kısa süreli kesintiler varsa | ffill son bilinen değeri taşır; doğrusal/spline interpolasyon akışı korur. Uzun boşluklarda dikkatli kullanılmalıdır. |

### 3. Kategorik Sütunlar İçin Doldurma Yöntemleri

- En Sık Kategori (Mode / Most Frequent): Eksik oranı düşükse ve kategori dağılımında baskın bir sınıf varsa pratik bir başlangıçtır. Ancak baskın sınıfı daha da şişirerek azınlık sınıfların etkisini azaltabilir.
- Yeni Kategori ("Eksik" / "Bilinmiyor"): Eksik değerin kendisi anlam taşıyorsa (MNAR şüphesi varsa) veya ileride üretim ortamında yeni/boş kategorilerle karşılaşılacaksa ayrı bir kategori oluşturmak güvenli ve şeffaf bir yaklaşımdır.
- Grup Bazlı Mod: Kategorik sütundaki eksiklik başka bir sütuna (örneğin bölge, ürün grubu veya kullanıcı tipi) bağlıysa, o grubun en sık kategorisiyle doldurmak genel moda göre daha isabetli olabilir.
- Model Tabanlı Sınıflandırma: Kategorik sütun diğer özelliklerle güçlü ilişki gösteriyorsa, eksik olan kısmı hedef kabul edip diğer değişkenlerle sınıflandırma modeli kurmak düşünülebilir; ancak ek karmaşıklık ve hata yayılımı riski taşır.

---

## Structured (Yapılandırılmış) Prompt Çıktısı

Eksik verileri silmek yerine doldurma (imputation) kararı, veri kaybını önler ancak yanlış seçildiğinde yanlılık (bias) ve yapay kesinlik yaratabilir. Bu nedenle doldurma öncesi sistematik bir değerlendirme yapılmalıdır.

### 1. Doldurma Öncesi Yapılacak Kontroller

- Eksik Oranı: Sütun ve satır bazında eksik yüzdelerini ölçün; çok yüksek eksik oranına sahip sütunlarda doldurma yerine sütunu çıkarma veya bilgi taşıyorsa "eksik" göstergesi ekleme seçeneğini değerlendirin.
- Dağılım ve Aykırı Değerler: Sayısal değişkenlerde çarpıklık (skewness) ve aykırı değerleri (outliers), kategorik değişkenlerde sınıf dengesizliğini ve nadir kategorileri inceleyin.
- Veri Sızıntısı: İstatistik (ortalama, medyan, mod) veya model tabanlı doldurucuları yalnızca eğitim setine uydurun; test ve doğrulama setine eğitim parametrelerini uygulayın.
- Eksikliğin Mekanizması: Eksikliğin rastgele mi (MCAR), gözlenen değişkenlere bağlı mı (MAR) yoksa eksik değerin kendi/gözlenmeyen yapısıyla mı ilişkili olduğunu (MNAR) analiz edin; MNAR durumunda standart doldurma yanlılık üretebilir.

### 2. Sayısal Sütunlar İçin Doldurma Yöntemleri ve Seçim Koşulları

- Ortalama ile Doldurma: Dağılım yaklaşık simetrik ve aykırı değer etkisi düşükse uygundur; çarpık dağılımlarda yanıltıcı olur ve varyansı daraltır.
- Medyan ile Doldurma: Çarpık dağılımlarda ve aykırı değerler bulunduğunda daha dayanıklıdır; hızlı ve basit bir başlangıç çözümü sunar.
- Grup Bazlı Ortalama / Medyan: Eksikliğin diğer kategorik veya ayrık değişkenlere bağlı (MAR) olduğu durumlarda, ilgili alt grup içindeki merkez eğilim değeri daha isabetli tahmin sağlar.
- KNN veya İteratif / Regresyon Tabanlı Doldurma: Değişkenler arasında anlamlı doğrusal veya doğrusal olmayan ilişkiler varsa kullanılır; hesaplama maliyeti daha yüksektir ancak çok değişkenli yapıyı korur.

### 3. Kategorik Sütunlar İçin Doldurma Yöntemleri ve Seçim Koşulları

- Mod ile Doldurma: Tek bir baskın kategori varsa ve eksik oranı düşükse pratiktir; dengesiz veya çok sınıflı yapılarda çoğunluk sınıfını gereğinden fazla şişirebilir.
- Yeni Kategori ile Doldurma: Eksikliğin kendisi bir anlam taşıyorsa (örneğin formda ilgili alanın uygulanmaması veya bilinmemesi) veya eksik oranı yüksekse ayrı bir sınıf oluşturmak bilgi kaybını önler.
- Grup Bazlı Mod / Model Tabanlı Doldurma: Kategori başka sütunlarla güçlü ilişki gösteriyorsa (örneğin bölge-şehir veya segment-ürün tipi) ilgili grup modunu veya sınıflandırma tabanlı doldurmayı tercih edin.

### 4. Dikkat Edilmesi Gereken Kritik Uyarılar

- Varyans ve İlişki Bozulması: Tek değerle doldurma değişken varyansını düşürür ve diğer değişkenlerle olan korelasyonları zayıflatır.
- Eksiklik Göstergesi: Doldurma yapılan satırları işaretlemek için ikili gösterge sütunu eklemek, eksikliğin bilgi taşıdığı senaryolarda model performansını koruyabilir.
- Ön İşleme Sırası: Ölçekleme ve kodlama (one-hot/ordinal encoding) adımlarını veri sızıntısı oluşmayacak şekilde doldurma adımıyla birlikte pipeline içinde kurgulayın.
- Alan Bilgisi: İstatistiksel metriklerin yanı sıra alan (domain) mantığıyla çelişen doldurma değerlerini mutlaka kontrol edin.
