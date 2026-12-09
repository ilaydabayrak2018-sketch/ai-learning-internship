### Supervised Learning (Denetimli Öğrenme):	

Modelin hem girdileri (features) hem de bu girdilere karşılık gelen doğru çıktıları (labels/targets) içeren etiketli verilerle eğitilmesidir. Model girdi ve çıktı arasındaki matematiksel ilişkiyi öğrenir. Gelecekte yeni bir soru geldiğinde doğru cevabı tahmin etmeyi amaçlar. Kendi içinde ikiye ayrılır:

I.	Regression (Regresyon): Sürekli sayısal bir büyüklüğü tahmin eder.

II.	Classification (Sınıflandırma): Kesikli bir kategoriyi veya olasılık değerini tahmin eder.

### Unsupervised Learning (Denetimsiz Öğrenme): 

Hedef çıktının (etiketin) bulunmadığı durumdur. Model, verinin kendi içindeki gizli örüntüleri, benzerlikleri veya dağılım yapılarını kendisi keşfeder. Veride herhangi bir cevap anahtarı (label/target) bulunmaz. Sadece girdiler vardır.
Kapsamı modelin amacı önceden belirlenmiş bir hedefi tutturmak değil, verinin kendi içindeki doğal geometriyi, benzerlikleri, yoğunlukları veya anormallikleri çıkarmaktır. En yaygın örneği Clustering (Kümeleme) algoritmasıdır.

### Feature (Özellik – X ): 
Modele tahmin yapabilmesi için sunulan girdi değişkenleridir. Ölçülebilir, somut ve sayısal veya kategorik veri sütunlarıdır (örneğin bir evin metrekaresi, oda sayısı, yaşı).
Basit bir doğrusal modelde formüldeki x1,x2…xn bileşenleridir. Örneğin bir spam filtresinde "e-postadaki belirli kelimeler", "göndericinin IP adresi" veya bir konut tahmininde "oda sayısı", "metrekare" birer feature'dır.

### Target / Label (Hedef Çıktı - y): 
Modelin tahmin etmesini istediğimiz gerçek sonuç değişkenidir (örneğin evin satış fiyatı ya da bir e-postanın "spam" olup olmadığı).
Formüldeki y değeridir. Örneğin e-postanın "spam" olup olmadığı (1/0) veya bir evin "satış fiyatı" etikettir.

### Training (Eğitim):
 Modelin girdi özellikleri (X) ile hedef çıktı (y) arasındaki ağırlıkları ve parametreleri hata fonksiyonunu minimize edecek şekilde optimize etme sürecidir.

### Training / Test Split (Eğitim ve Test Ayrımı): 
Mevcut veri kümesinin genellikle %80 eğitim, %20 test (veya %70 / %30) şeklinde bölünmesidir. Amaç, modelin yalnızca ezberleyip ezberlemediğini değil, bağımsız bir test kümesinde ne kadar doğru genelleme yaptığını doğrulamaktır.

### Prediction (Tahmin / Çıkarım): 
Eğitilmiş modelin daha önce hiç görmediği yeni girdi verilerini alarak bir çıktı üretmesi işlemidir.



### Problem Türleri:  Regression, Classification, Clustering

Problem Türleri:  Regression, Classification, Clustering

1- Regression (Regresyon):
Sayı doğrusu üzerinde sürekli (continuous) bir değer tahmin eder. Ne kadar?" veya "Kaç tane?" sorularına yanıt arar. Çıktı sonsuz sayıda olası sayısal değer alabilir.

Örnek: Antrenman süresi, ortalama nabız değeri ve egzersiz türüne bakarak bir seans sonunda yakılan toplam kalori miktarını (kcal) tahmin etmek.

2- Classification (Sınıflandırma):
Veriyi önceden tanımlanmış kesikli (discrete) sınıflardan birine atar. "Bu A mı yoksa B mi?" (Binary / İkili Sınıflandırma) veya "Bu A mı, B mi, C mi?" (Multi-class / Çok Sınıflı Sınıflandırma) sorularına yanıt verir. Çoğu sınıflandırma modeli doğrudan sınıf adını değil, o sınıfa ait olma olasılığını (0 ile 1 arasında bir değer) üretir.

Örnek: Bir ürün için yazılan müşteri yorumuna bakarak yorumu "Olumlu" veya "Olumsuz" olarak ayırmak.

3- Clustering (Kümeleme):

Etiketsiz verileri özellik benzerliklerine göre kümelere ayırır. Denetimsiz bir yöntemdir, model hangi kümenin ne anlama geldiğini bilmez, sadece bu veri noktaları birbirine yakın, şu noktalar ise uzak tespitini yapar.
Örnek: Bir e-ticaret sitesindeki müşterilerin alışveriş sıklığına, sepet tutarına ve indirim kullanım oranına bakarak etiket olmadan benzer alışveriş alışkanlıklarına sahip müşteri segmentleri oluşturmak.

----------------------------------------------------------------------------------------------------------------------------------------------------
1. Classification (Sınıflandırma) Örneği
   
Input:

Müşterinin yazdığı yorum metni ve yorumdaki anahtar kelimeler

Satıcının puanı ve kargo teslim süresi

Ürünün iade edilip edilmediği

Not: Yıldız puanı girdi olarak çıkarıldı. Çünkü yorumun olumlu mu olumsuz mu olduğunu doğrudan yansıttığı için modelin gerçek metin ve süreç örüntülerini öğrenmek yerine hedefi ele veren bu bilgiye dayanarak kestirme yol izlemesine yani kopya çekmesine yol açar.

Output:

İkili (binary) etiket: Olumlu Yorum (1) veya Olumsuz Yorum (0)

Neden Bu Problem Türü: Modelden beklenen sonuç sürekli bir sayı değil, yorumu önceden belirlenmiş kesikli sınıflardan birine yerleştirmektir. Geçmiş Trendyol yorumlarında hangi yorumların olumlu/olumsuz olduğu bilindiği için denetimli öğrenme (supervised learning) kapsamında bir sınıflandırma (classification) problemidir.


2. Regression (Regresyon) Örneği
   
Evden işe veya okula giderken yola çıkış saatine, trafiğe ve hava durumuna bakarak varış süresini (dakika olarak) tahmin etmek.

Input: 

Yola çıkılan saat ve gün (hafta içi / hafta sonu).

Hava durumu (yağmurlu, karlı, açık).

Güzergahtaki trafik yoğunluğu ve seçilen yol.

Output:

Toplam yolculuk süresi

Neden Bu Problem Türü: Tahmin edilen hedef değişken (yolculuk süresi), belirli kategorik sınıflar değil; sayı doğrusu üzerinde sürekli ve ara değerler alabilen sayısal bir büyüklüktür. Geçmiş yolculuk süreleri bilindiği için denetimli regresyon (regression) problemidir.

3. Clustering (Kümeleme) Örneği

Bir kütüphanedeki veya kitaplıktaki kitapları hiçbir etiket vermeden uzunluğuna, konularına ve ne sıklıkla okunduğuna bakarak benzer gruplara ayırmak.

Input:

Kitabın sayfa sayısı.

Ne sıklıkla ödünç alındığı veya okunduğu.

İçeriğindeki teknik/kurgu/güncel kelime yoğunluğu.

Output :

Doğal kitap grupları (Örn: kısa ve hızlı okunan kitaplar, uzun ve derinlikli kitaplar, sık tercih edilen popüler kitaplar).

Neden Bu Problem Türü: Veride önceden belirlenmiş bir grup etiketi veya hedef yoktur. Model, kitapları yalnızca özelliklerinin birbirine olan benzerliğine göre denetimsiz (unsupervised learning) olarak gruplar.



---------------------------------------------------------------------------------------------------------------------------------------------------

### Kontrol Sorusu:

Classification ile Regression farkı nedir?

Her ikisi de etiketli verilerle çalışan denetimli öğrenme (supervised learning) yöntemleridir. Temel fark hedef değişkenin (target) veri tipidir. Regression, bir evin satış fiyatı (örn. 3.500.000 TL) veya yarınki hava sıcaklığı gibi sayı doğrusu üzerindeki sürekli (continuous) sayısal büyüklükleri tahmin eder. Classification ise gelen bir e-postanın Spam / Normal olması veya bir evin Lüks / Standart olarak ayrılması gibi veriyi önceden tanımlanmış kesikli (discrete) sınıflardan birine yerleştirir.

Clustering neden farklıdır?

Classification ve Regression'da hedef çıktı (label) baştan bellidir, model doğru cevaba bakarak hatasını optimize eder. Clustering ise veri setinde hiçbir hedef etiket veya doğru sınıf adının bulunmadığı denetimsiz bir öğrenmedir (unsupervised learning). Algoritma verileri sadece özelliklerin geometrik yakınlıklarına göre kendiliğinden gruplar. Örneğin müşterilerin harcama ve ziyaret sıklığına bakılarak hiçbir etiket verilmeden fırsat takipçileri ve düzenli alıcılar şeklinde doğal profillere ayrılması Clustering'e örnektir.


