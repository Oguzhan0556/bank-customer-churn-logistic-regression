
*** Banka Müşteri Kaybı Tahmini (Logistic Regression)

Bu proje, Logistic Regression kullanarak müşteri kaybını (churn) tahmin etmeyi ve müşteri kaybına neden olan temel faktörleri analiz etmeyi amaçlamaktadır.


1. Proje Genel Bakış

    Müşteri kaybı, bankacılık sektöründe karlılığı doğrudan etkileyen kritik bir problemdir. Bu projede, müşteri davranışlarını anlamak ve churn olasılığını tahmin etmek için veri odaklı bir yaklaşım benimsenmiştir.

    Veri seti 10.000 müşteriden ve 12 değişkenden oluşmaktadır. Bağımlı değişken olan churn incelendiğinde, veri setinin dengesiz olduğu (%80 müşteri kalır, %20 müşteri ayrılır) görülmektedir.


2. Keşifsel Veri Analizi (EDA)

    Veri analizi sonucunda elde edilen temel bulgular:

        - Müşteri kaybı oranı yaklaşık %20’dir (dengesiz veri seti).
        - Almanya’daki müşterilerin churn oranı diğer ülkelere göre daha yüksektir.
        - Aktif olmayan müşterilerin churn olasılığı belirgin şekilde daha fazladır.
        - Yaş arttıkça churn eğilimi artmaktadır.
        - Yüksek bakiyeye sahip müşterilerde churn riski daha yüksektir.


3. Model: Logistic Regression

    Sayısal değişkenler ölçeklendirilmiş, kategorik değişkenler one-hot encoding ile dönüştürülerek Logistic Regression modeli kurulmuştur.


4. Başlangıç Performansı (Threshold = 0.5)

    - Accuracy: %81  
    - Recall (Churn): 0.22

        Model, çoğunluk sınıfını iyi tahmin etmesine rağmen churn eden müşterileri yakalamakta yetersiz kalmaktadır.


5. Threshold Optimizasyonu

    Modelin churn müşterilerini daha iyi yakalayabilmesi için karar eşiği (threshold) 0.5’ten 0.3’e düşürülmüştür.

    Yeni Performans

        - Accuracy: %78
        - Recall (Churn): 0.47

    Bu değişiklik sayesinde model daha fazla churn müşterisini doğru tespit edebilmiştir. Buna karşılık false positive sayısında artış gözlemlenmiştir.


6. Önemli Değişkenler (Feature Importance)

    Model katsayılarına göre churn üzerinde en etkili değişkenler:

        - Yaş (age) --> Yaş arttıkça churn olasılığı artar  
        - Aktiflik (active_member) --> Aktif müşteriler daha az churn eder  
        - Almanya (country_Germany) --> Daha yüksek churn eğilimi  
        - Bakiye (balance) --> Yüksek bakiyeli müşteriler daha riskli  
        - Cinsiyet (gender_Male) --> Erkek müşterilerde churn olasılığı daha düşüktür  


7. İş Çıkarımları

    - En riskli müşteri segmenti: yaşlı, aktif olmayan ve yüksek bakiyeli müşteriler
    - Bankalar müşteri kaybını azaltmak için müşteri etkileşimini artırmaya odaklanmalıdır
    - Yüksek değerli müşteriler için özel müşteri tutundurma stratejileri geliştirilmelidir


8. Sonuç

    Bu çalışma göstermektedir ki:

        - Dengesiz veri setlerinde model performansı yalnızca accuracy ile değerlendirilmemelidir
        - Decision threshold ayarı, iş açısından kritik sonuçları iyileştirebilir
        - Logistic Regression, hem tahmin gücü hem de yorumlanabilirliği ile güçlü bir modeldir