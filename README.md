## Decision Tree ile Diyabet Sınıflandırması

Bu proje, temel sağlık göstergelerini kullanarak bir bireyin diyabet hastası olup olmadığını tahmin etmek amacıyla geliştirilmiştir. Çalışmada Decision Tree algoritması kullanılmış ve veri ön işleme aşamalarına odaklanılarak %81 doğruluk (accuracy) oranına ulaşılmıştır.

📊 Veri Seti Hakkında

Kullanılan veri seti, hastaların tıbbi geçmişlerini ve fiziksel ölçümlerini içermektedir:

* Glikoz, İnsülin, Kan Basıncı: Temel metabolik göstergeler.

* BMI (Vücut Kitle İndeksi): Obezite analizi.

* Diabetes Pedigree Function: Genetik yatkınlık skoru.

* Yaş ve Hamilelik Sayısı: Demografik veriler.

Uygulanan Veri Ön İşleme (Preprocessing)

Projenin başarısındaki en kritik adım veri temizliğidir:

* Anomali Tespiti: İnsülin, Kan Basıncı ve BMI gibi sütunlarda biyolojik olarak imkansız olan 0 değerleri tespit edilmiştir.

* Eksik Veri Doldurma (Imputation): Bu 0 değerleri, hedef değişken olan Outcome (Diyabet Durumu) baz alınarak Medyan değerleri ile doldurulmuştur. Bu sayede sınıflar arasındaki karakteristik fark korunmuştur.

🤖 Model ve Performans

Model olarak Scikit-learn kütüphanesinin DecisionTreeClassifier algoritması tercih edilmiştir.

Model: Decision Tree Classifier

Doğruluk Skoru (Accuracy): %81

Kullanılan Kütüphaneler: Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib
