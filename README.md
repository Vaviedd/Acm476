İK Çalışan Ayrılma (Attrition) Analizi ve Tahmini

Bu proje, IBM HR Analytics verisetini kullanarak çalışanların işten ayrılma (attrition) olasılıklarını analiz etmeyi ve makine öğrenmesi modelleri ile tahmin etmeyi amaçlayan bir veri bilimi çalışmasıdır.
📋 Proje Hakkında

Çalışan devir hızı (turnover), şirketler için önemli bir maliyet ve verimlilik kaybı kaynağıdır. Bu Jupyter Notebook çalışması, çalışanların demografik özellikleri, iş memnuniyeti ve gelir düzeyleri gibi faktörleri inceleyerek kimlerin işten ayrılma riski taşıdığını belirlemeyi hedefler.

Çalışma şunları içerir:

    Veri Keşfi ve Görselleştirme (EDA)

    Veri Ön İşleme (Feature Engineering & Scaling)

    Dengesiz Veri Seti ile Başa Çıkma (SMOTE, RandomUnderSampler)

    Makine Öğrenmesi Modellemesi (Random Forest, Logistic Regression, SVC vb.)

    Model Performans Değerlendirmesi

📊 Veriseti

Projede IBM HR Analytics Attrition Dataset kullanılmıştır. Veriseti 1470 satır ve 35 öznitelikten oluşmaktadır.

Öne Çıkan Özellikler:

    Hedef Değişken: Attrition (Yes/No - Çalışanın ayrılıp ayrılmadığı)

    Demografik: Yaş, Cinsiyet, Medeni Durum, Eğitim.

    İş ile İlgili: Departman, İş Rolü, İş Seyahati Sıklığı, Fazla Mesai (OverTime).

    Finansal: Aylık Gelir, Saatlik Ücret, Maaş Artış Yüzdesi.

    Memnuniyet: İş Memnuniyeti, Çevre Memnuniyeti, İş-Yaşam Dengesi.

    Not: Verisetindeki "Attrition" sınıfı dengesizdir (yaklaşık %16.1 "Yes"), bu nedenle modelleme aşamasında dengeleme teknikleri uygulanmıştır.
