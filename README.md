# Transfer Learning ile Görüntü Sınıflandırma (Meyve Sınıflandırma)

Bu proje, Transfer Learning yöntemi kullanılarak **elma**, **muz** ve **portakal** sınıfları için görüntü sınıflandırma uygulaması geliştirir.

## Sorular ve Cevaplar

1. **Hangi problemi seçtiniz?**
   Meyve görsellerini *elma*, *muz* ve *portakal* olmak üzere 3 sınıfa ayıran bir görüntü sınıflandırma problemi seçtim.

2. **Hangi veri setini kullandınız?**
   Açık kaynaklı **Fruits-360 (`Horea94/Fruit-Images-Dataset`)** veri setinden alınan 3 sınıflı (`elma`, `muz`, `portakal`) alt küme ile modelin görmediği test görselleri ve gürültülü bir zorlayıcı örnek (`test_zor_ornek.jpg`) kullandım[cite: 3].

3. **Hangi hazır modeli kullandınız?**
   ImageNet ağırlıklarıyla önceden eğitilmiş **MobileNetV2**, **EfficientNetB0**, **ResNet50** ve **DenseNet121** mimarilerini Transfer Learning yaklaşımıyla kullandım.

4. **Neden bu modeli tercih ettiniz?**
   Özellikle **MobileNetV2**'yi hafif yapısı, hızlı eğitilmesi ve sınırlı veri/süre koşullarında güçlü özellik çıkarımı sunması nedeniyle tercih ettim; diğer modellerle de karşılaştırarak mimari performans farklarını inceledim.

5. **Modelinizin elde ettiği başarı sonucu nedir?**
   MobileNetV2 eğitiminde doğrulama başarısı **%100.00** (`val_loss: 0.0408`) olarak elde edildi[cite: 2]; diğer modellerin sonuçları not defterindeki karşılaştırma çıktısında yer almaktadır.

6. **Model hangi örneklerde hata yaptı?**
   Gerçek meyve test görsellerinde sınıf ayrımlarını doğru yakalarken, meyve içermeyen rastgele gürültülü örnek (`test_zor_ornek.jpg`) verildiğinde yalnızca 3 meyve sınıfıyla eğitilmiş olması nedeniyle bir sınıfa (`elma`, `%80.0` güven) tahminde bulundu[cite: 3].

7. **Sizce uygulama nasıl geliştirilebilir?**
   Sınıf başına daha fazla ve farklı ışık/açı/arka plana sahip görsel eklenerek, güven eşiği (*confidence threshold*) veya "bilinmeyen/diğer" sınıfı eklenerek ve üst katmanlarda *fine-tuning* yapılarak geliştirilebilir.

## Kısa Sonuç ve Değerlendirme
Transfer Learning kullanmak, hazır özellik çıkarıcılar sayesinde kısa sürede ve az veriyle yüksek doğruluklu sınıflandırma modelleri kurmayı sağladı[cite: 2]. Eğitim dışı veya gürültülü girdilerde yanlış/yanıltıcı güven üretilebilmesi nedeniyle veri çeşitliliği ve model ince ayarının önemi görüldü[cite: 2, 3].
