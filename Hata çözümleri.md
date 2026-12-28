**3. `Hata-Cozumleri.md`** 
markdown 
# Hata Çözümleri 
Sunumdaki "karşılaştığım teknik sorun ve çözümü" kısmı için proje sürecinde yaşadığım gerçek bir problemi buraya kaydettim. 
## Sorun: Mobilde Yatay Kaydırma (Overflow) Çıkması 

- **Belirti:** Sayfa bilgisayarda düzgün görünüyordu ancak telefon görünümüne alınca sağa doğru gereksiz beyaz bir boşluk ve yatay kaydırma çubuğu çıkıyordu. 
- **Nedeni:** Proje kartlarına sabit `width: 400px` vermem ve `box-sizing: border-box` kullanmamam yüzünden `padding` değerleri kutuyu ekran dışına taşırmıştı. 
- **Çözüm:** Sabit genişlik yerine `max-width: 100%` kullandım ve [[Ornek-Kodlar]] notundaki `box-sizing: border-box` kuralını ekledim. Ayrıca [[Responsive-Tasarim]] medya sorgularını kontrol ettim. 
- **Sonuç:** Hem masaüstünde hem mobilde taşma sorunu tamamen çözüldü. 
   
   #hata-cozumu #uygulama #css