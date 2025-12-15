# Genetik Algoritma (GA) ile Optimizasyon Problemlerine Çözüm

Bu depo, doğal seçilim prensiplerini taklit ederek en iyi çözümü bulmayı amaçlayan güçlü bir arama buluşsalı olan **Genetik Algoritma (GA)**'nın Python ile yazılmış temel bir uygulamasını sunmaktadır. Bu algoritma, özellikle karmaşık optimizasyon problemlerinde geniş çözüm uzaylarını etkili bir şekilde keşfetmek için idealdir. Projenin ana uygulama kodu `ga-ile-optimizasyon.ipynb` dosyasında yer almaktadır.

## İçerik

* `ga-ile-optimizasyon.ipynb`: Genetik Algoritma'nın popülasyon oluşturma, uygunluk (fitness) hesaplama, seçilim, çaprazlama ve mutasyon gibi tüm temel aşamalarını içeren, adım adım uygulamanın gösterildiği ana Jupyter Notebook dosyasıdır.

## Temel Özellikler (Çalışma Adımları)

Uygulama, standart bir Genetik Algoritma döngüsünü takip ederek çözümü iteratif olarak iyileştirir. Çalışma adımları şunlardır:

1.  **Parametre Tanımlama:** Popülasyon boyutu, kromozom uzunluğu, mutasyon ve çaprazlama oranları gibi temel GA hiper-parametrelerinin belirlenmesi.
2.  **Başlangıç Popülasyonu (İlklendirme):** Rastgele bireylerden (potansiyel çözümlerden) oluşan ilk popülasyonun oluşturulması.
3.  **Uygunluk Hesaplama (Fitness Function):** Her bireyin optimizasyon problemine ne kadar iyi bir çözüm sunduğunu sayısal olarak ölçen fonksiyonun uygulanması.
4.  **Seçilim (Selection):** Yüksek uygunluk değerine sahip bireyleri (en iyi çözümleri) bir sonraki nesle aktarmak üzere seçme mekanizması.
5.  **Çaprazlama (Crossover):** Seçilen ebeveynlerin genetik materyallerini birleştirerek daha iyi yeni çözümler (çocuklar) üretilmesi.
6.  **Mutasyon (Mutation):** Yeni popülasyonda rastgele küçük değişiklikler yaparak çeşitliliği artırma ve algoritmanın yerel optimumlara sıkışmasını önleme.
7.  **Görselleştirme:** Algoritmanın her iterasyonda (nesilde) elde ettiği en iyi uygunluk değerinin gelişimini gösteren grafiksel analiz.

## Gereksinimler (Kurulum Yönergeleri)

Bu projeyi yerel ortamınızda çalıştırmak için aşağıdaki temel kütüphanelere ve araçlara ihtiyacınız vardır:

* **Python 3.x**
* **Jupyter Notebook** veya **JupyterLab**
* `numpy` (Veri yapıları ve bilimsel hesaplamalar için)
* `matplotlib.pyplot` (Sonuçların grafiklerle görselleştirilmesi için)

Bu kütüphaneleri Python paket yöneticisi (`pip`) ile kolayca yükleyebilirsiniz:

```bash
pip install numpy matplotlib
