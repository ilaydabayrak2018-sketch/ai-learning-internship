Neuron / layer:

Neuron (Node): Sinir ağının en küçük işlem birimidir. Kendisine gelen girdileri alır, ağırlıklarla çarpar, toplar, bir sapma değeri ekler ve sonucu bir aktivasyon fonksiyonundan geçirerek bir sonraki adıma aktarır.

Layer (Katman): Benzer görevdeki nöronların yan yana dizilmesiyle oluşan yapıdır. Veriler ağ içinde bir katmandan diğerine doğru sırayla akar.

Input / hidden / output:

Input Layer: Modelin dış dünyadan ham verileri (özellikleri / features) ilk aldığı katmandır. Burada hesaplama yapılmaz, veri bir sonraki katmana iletilir.

Hidden Layer (Gizli Katman): Girdi ile çıktı arasında yer alan, verideki doğrusal olmayan yani karmaşık örüntüleri ve ilişkileri öğrenen ara katmanlardır. Bir ağda birden fazla gizli katman bulunabilir ve derin öğrenme buradan gelir.

Output Layer: Ağın en sonundaki katmandır ve modelin nihai tahminini (örneğin bir sayısal değer veya sınıf olasılığı) üretir.

Weight: 

İki nöron arasındaki bağlantının gücünü ve yönünü belirleyen sayısal parametredir. Bir girdinin sonuca ne kadar etki edeceğini gösterir. Model eğitimi sırasında başlangıçta rastgele atanan bu değerler, hatayı azaltacak şekilde sürekli güncellenir.

Activation:

Bir nöronun hesapladığı ağırlıklı toplamı dönüştüren matematiksel fonksiyondur.

Neden gereklidir? Aktivasyon fonksiyonları olmasaydı, ne kadar çok katman eklersen ekle sinir ağı sadece basit bir doğrusal (lineer) denklem gibi davranırdı. Aktivasyon fonksiyonu ağa doğrusal olmama (non-linearity) özelliği kazandırarak karmaşık problemleri çözmesini sağlar.

Epoch:

Eğitim veri setindeki tüm örneklerin model tarafından baştan sona bir kez görülüp işlenmesi sürecidir. Eğitim sırasında modelin veriyi iyi öğrenebilmesi için genellikle birden fazla epoch çalıştırılır.

Loss:

Modelin yaptığı tahmin ile gerçek değer arasındaki farkı ölçen sayısal ceza puanıdır. Loss değeri ne kadar düşükse modelin tahmini o kadar başarılıdır ve eğitimin temel amacı bu kaybı en aza indirmektir.

CNN / RNN / Transformer:

CNN (Convolutional Neural Networks / Evrişimli Sinir Ağları): Özellikle görüntülerdeki kenar, doku ve şekil gibi uzamsal örüntüleri filtreler yardımıyla yakalamak için kullanılan sinir ağı mimarisidir.

RNN (Recurrent Neural Networks / Yinelemeli Sinir Ağları): Metin veya zaman serisi gibi sıranın önemli olduğu ardışık verileri işlemek için önceki adımlardan gelen bilgiyi hafızasında tutarak ilerleyen mimaridir.

Transformer: Ardışık verileri (özellikle metinleri) kelime kelime sırayla beklemek yerine aynı anda işleyebilen ve Self-Attention mekanizması sayesinde bir cümledeki kelimelerin birbirleriyle olan ilişkisini uzak mesafede olsalar bile yakalayabilen modern sinir ağı mimarisidir.

Batch Size:

Eğitim veri setinin modele tek seferde beslenen alt parça (grup) büyüklüğüdür. Ağırlıklar tüm veri seti bittiğinde değil, her bir batch işlendikten sonra güncellenir.

Epoch ile farkı:

Epoch tüm eğitim veri setinin baştan sona bir kez işlenmesini ifade ederken, batch size bu veri setinin tek bir güncelleme adımında kaç örnekten oluşan küçük gruplar hâlinde işleneceğini belirler.

