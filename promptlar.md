# Prompt Tasarımı ve İyileştirme Süreci

Bu dosyada Rota81.5.0 projesinde kullanılabilecek beş ham prompt ve bunların daha açık, ölçülebilir ve kontrollü hâle getirilmiş sürümleri bulunmaktadır.

> **Deney notu:** Beş prompt çifti proje için hazırlanmıştır. Uygulamada gerçekten denenmiş olanlar: kısa Bartın–Amasra promptu, iyileştirilmiş Bartın–Amasra promptu ve iyileştirilmiş promptun Google Gemini'de denenmesidir. Diğer promptlar önerilen genişletilmiş prompt setidir; denenmiş sonuç gibi sunulmamıştır.

## Prompt 1 – Genel seyahat planı

**Ham prompt**

```text
Bartın'da gezilecek yerler için bir seyahat planı hazırla.
```

**İyileştirilmiş prompt**

```text
Rota81.5.0 projesi için Bartın'dan Amasra'ya gidecek 3 üniversite öğrencisine yönelik 2 gün 1 gecelik ekonomik bir seyahat planı hazırla. Ulaşım, konaklama, yemek ve gezilecek yerleri ayrı başlıklarla açıkla. Her iki gün için saat aralıkları içeren uygulanabilir bir program oluştur. Toplam hedef bütçe 3.000 TL, kişi başı hedef bütçe 1.000 TL olsun. Güncel fiyatını doğrulayamadığın hiçbir bilgiyi kesin fiyat gibi yazma; tahminleri açıkça belirt ve seyahat öncesi kontrol edilmesi gereken bilgileri listele.
```

## Prompt 2 – Bütçe hesaplama

**Ham prompt**

```text
Amasra gezisi için bütçe hesapla.
```

**İyileştirilmiş prompt**

```text
Bartın'dan Amasra'ya gidecek 3 üniversite öğrencisi için 2 gün 1 gecelik gezi bütçesi hazırla. Toplam bütçe üst sınırı 3.000 TL olsun. Ulaşım, 1 gecelik konaklama, yemek, giriş ücretleri ve beklenmeyen giderleri ayrı ayrı hesapla. Her kalemi toplam grup maliyeti ve kişi başı maliyet olarak göster. Toplamın 3.000 TL'yi aşıp aşmadığını kontrol et. Doğrulanmamış fiyatları tahmin olarak işaretle; fiyat uydurma ve bütçeye sığmayan seçenekleri ayrıca belirt.
```

## Prompt 3 – Gezi rotası

**Ham prompt**

```text
Amasra'da gezilecek yerleri sırala.
```

**İyileştirilmiş prompt**

```text
Amasra'da 2 gün geçirecek, tarih, doğa ve manzara ile ilgilenen 3 üniversite öğrencisi için yürüyüş ağırlıklı bir gezi rotası oluştur. Amasra Kalesi, Kemere Köprüsü, Boztepe, Çekiciler Çarşısı, Büyük Liman ve Küçük Liman gibi noktaları değerlendir. Birbirine yakın yerleri aynı zaman diliminde grupla; ziyaret sırasını, her nokta için yaklaşık süreyi ve yürüyüş/ulaşım ihtiyacını belirt. Açık olmayan veya doğrulanmamış ziyaret saatlerini kesin bilgi gibi verme. Ücretsiz ya da düşük maliyetli seçeneklere öncelik ver.
```

## Prompt 4 – Yağmurlu hava alternatifi

**Ham prompt**

```text
Yağmurlu havada Amasra'da ne yapılır?
```

**İyileştirilmiş prompt**

```text
Amasra'da 2 gün 1 gece kalacak 3 üniversite öğrencisi için yağmurlu hava alternatifleri içeren ekonomik bir program hazırla. Müze, kapalı alanlar, yöresel yemekler, kısa yürüyüş araları ve yağış azaldığında yapılabilecek manzara duraklarını değerlendir. Toplam hedef bütçe 3.000 TL'yi aşmasın. Her etkinliğin yaklaşık süresini ve maliyet durumunu belirt. Müze/işletme açık saatleri ve ücretleri doğrulanmadıysa bunları açıkça yaz ve kontrol edilmesi gerektiğini belirt.
```

## Prompt 5 – Kullanıcı ilgi alanlarına göre kişiselleştirme

**Ham prompt**

```text
Arkadaşlarımla yapabileceğim ekonomik bir gezi öner.
```

**İyileştirilmiş prompt**

```text
Üç üniversite öğrencisi için Bartın'dan Amasra'ya 2 gün 1 gecelik ekonomik bir gezi planla. Önceliklerimiz tarihî yerler, doğa, güzel manzaralar, yürüyüş ve yöresel yemekler. Toplu taşımayı tercih ediyoruz ve toplam bütçemiz 3.000 TL. Planı ulaşım, konaklama, yemek, gezilecek yerler ve saatlik günlük program başlıklarıyla hazırla. Toplam ve kişi başı bütçeyi ayrı göster. Bütçeyi aşabilecek kalemleri uyarı olarak belirt; güncel fiyatı bilmediğin durumlarda kesin rakam verme.
```

## Deneyde kullanılan promptlar

**ChatGPT ilk denemesi**

```text
Bartın'dan Amasra'ya 3 kişilik, 2 günlük ekonomik bir seyahat planı hazırla.
```

**ChatGPT ve Google Gemini'de kullanılan iyileştirilmiş prompt**

```text
Rota81.5.0 projesi için Bartın'dan Amasra'ya 3 kişilik, 2 gün 1 gecelik ekonomik bir seyahat rehberi hazırla. Ulaşım, konaklama, yemek, gezilecek yerler, saatlik günlük program ve toplam bütçeyi ayrı başlıklarla açıkla. Toplam bütçe 3.000 TL olsun. Bilmediğin güncel fiyatları uydurma; tahminleri açıkça belirt. Bu isteğin dışında başka bir proje veya konu hakkında konuşma.
```
