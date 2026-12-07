## İso İndirme ve Kontrol Etme

Öncelikle burası biraz sorunlu bir bölüm olabiliyor neden mi?

Durumu şu şekilde açıklayalım tarayıcı ya da sistemsel bir sorundan ötürü linux istenilen İSO sürümde yüklenemeyebiliyor ve hata alabiliyoruz. Bunun için de bunu kontrol edip emin olmamız gerekiyor. Adım adım nasıl yapmamız gerekiyor bakalım


**1-İndirmek istediğimiz versiyon (Örneğin Linux Mint olsun) Linux Mint İso yazarak resmi siteye giriş yapın.

**2-Download sayfasında ismi sha256 ile başlayan dosyayı bulup indirelim bu dosya bize versiyonun ne olduğunu bildirecek ve hata yapmayacağız.
Başlangıcı e olan (genelde 2. sıradadır) hash değerimizdir bunu kaybetmeyelim.

**3-Şimdi geldik karşılaştırma yapmaya bunun için Windows da Hashtool uygulamasını yüklüyoruz. Programın arayüzünden hashtype bölümünden menüden sha256 yı seçin.

**4-İndirdiğiniz İSO dosyasını sürükleyerek bırakın  ve 1-2 dakika bekledikten sonra yazılım size sha256 değerini verecek.

**5-Sonrasında onun alt kısmına siteden indirdiğimiz sha256 değerini yapıştırın ve kontrolü gerçekleştirin.

*Not: Mac için Quickhash#GUI yazılımını kullanabilirsiniz.