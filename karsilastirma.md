# Yapay Zekâ Araçları ve Prompt Çıktılarının Karşılaştırılması

## 1. Deneyin amacı

Aynı seyahat planlama ihtiyacının kısa bir prompt ve daha ayrıntılı bir prompt ile nasıl farklı sonuçlar verdiğini görmek; ayrıca aynı iyileştirilmiş promptu ChatGPT ve Google Gemini'de deneyerek yanıtları karşılaştırmak.

## 2. Gerçekleştirilen denemeler

| Deneme | Araç | Kullanılan istek | Durum |
|---|---|---|---|
| 1 | ChatGPT | “Bartın'dan Amasra'ya 3 kişilik, 2 günlük ekonomik bir seyahat planı hazırla.” | Gerçekleştirildi |
| 2 | ChatGPT | Rota81.5.0 için ayrıntılı, 3.000 TL bütçeli prompt | Gerçekleştirildi |
| 3 | Google Gemini | Deneme 2'deki aynı iyileştirilmiş prompt | Gerçekleştirildi |

## 3. İlk prompt ile iyileştirilmiş promptun karşılaştırılması

İlk kısa prompt, genel bir gezi taslağı oluşturdu. Amasra Kalesi, Kemere Köprüsü, Boztepe, Çekiciler Çarşısı ve limanlar gibi gezilecek yerler önerildi. Ulaşım, yemek ve konaklama hakkında genel fikirler verildi. Ancak toplam bütçe ve kişi başı maliyet net biçimde hesaplanmadı; daha fazla bilgi için kullanıcıya ek sorular yöneltildi.

İyileştirilmiş promptta kişi sayısı, süre, geceleme, toplam bütçe ve istenen başlıklar açıkça belirtildi. Bu nedenle yanıt; ulaşım, konaklama, yemek, diğer giderler ve saatlik program gibi daha düzenli bölümlere ayrıldı. Ayrıca bilinmeyen fiyatların tahmin olarak işaretlenmesi istendi.

**Değerlendirme:** İyileştirilmiş prompt, çıktının kapsamını ve biçimini daha iyi kontrol etti. Bununla birlikte ayrıntılı prompt kullanılması, verilen fiyatların doğru veya güncel olduğu anlamına gelmez.

## 4. ChatGPT ve Google Gemini karşılaştırması

Aynı iyileştirilmiş prompt iki araçta da kullanıldı. Kullanıcının paylaştığı çıktılarda yer alan bütçe dağılımları aşağıdaki gibidir:

| Gider kalemi | ChatGPT çıktısı | Gemini çıktısı |
|---|---:|---:|
| Ulaşım | 300 TL | 300 TL |
| Konaklama | 1.500 TL | 1.400 TL |
| Yemek | 900 TL | 1.150 TL |
| Diğer / giriş / çay vb. | 300 TL | 150 TL |
| **Toplam** | **3.000 TL** | **3.000 TL** |
| **Kişi başı** | **1.000 TL** | **1.000 TL** |

> Bu tablo, araçların kullanıcı tarafından paylaşılan yanıtlarındaki tahminlerin karşılaştırmasıdır. Gerçek piyasa fiyatı veya doğrulanmış rezervasyon teklifi değildir.

### Benzerlikler
- İki araç da toplam bütçeyi 3.000 TL olarak ele aldı.
- Her ikisi de ulaşım için 300 TL tahmini kullandı.
- Her iki yanıt da Amasra Kalesi, Kemere Köprüsü, Boztepe ve liman çevresi gibi gezi noktalarını önerdi.
- İki araç da ulaşım saatleri ve fiyatların seyahat öncesinde kontrol edilmesi gerektiğine değindi.

### Farklılıklar
- ChatGPT konaklamaya daha yüksek, yemeğe daha düşük pay ayırdı.
- Gemini yemeğe daha yüksek, konaklamaya daha düşük pay ayırdı.
- ChatGPT çıktısında müze giriş ücreti ayrıca belirtilmiş, ancak bu tutar 3.000 TL'lik bütçe dağılımına dahil edilmemişti.
- Gemini çıktısında müze/giriş/çay için ayrılan tutar, müze girişinin gerçekten ücretli olması durumunda yeterli olmayabilir. Bu nedenle giriş ücretinin güncel ve resmî kaynaktan kontrol edilmesi gerekir.

## 5. Bilgi doğrulama ve güvenilirlik

Yapay zekâ yanıtları bir gezi taslağı oluşturmak için yararlıdır; ancak aşağıdaki bilgilerin doğrudan ilgili kurum veya işletmelerden doğrulanması gerekir:

- Bartın–Amasra minibüs güzergâhı, hareket saatleri ve güncel ücret.
- Üç kişilik konaklama için gerçek müsaitlik ve toplam fiyat.
- Restoranların güncel menü ve porsiyon fiyatları.
- Müze ve ören yeri giriş ücretleri, indirimler ve ziyaret saatleri.
- Hava durumu ve mevsimsel koşullar.

Bu proje kapsamında sunulan bütçe değerleri, iki aracın ürettiği tahminler olarak karşılaştırılmıştır. Bunlar canlı rezervasyon veya resmî fiyat sorgulamasıyla teyit edilmiş değildir. Bu nedenle “3.000 TL'ye kesin olarak yapılabilir” sonucu çıkarılmamalıdır.

## 6. Genel karşılaştırma sonucu

Kısa prompt genel bir gezi fikri üretirken, iyileştirilmiş prompt daha yapılandırılmış ve bütçe odaklı bir yanıt sağladı. ChatGPT ve Gemini aynı hedef bütçeye ulaştı ancak gider kalemlerinin dağılımında farklılaştı. Bu durum, aynı promptun farklı yapay zekâ araçlarında farklı tahminler ve öneriler üretebileceğini gösterdi.

En önemli sonuç, yapay zekâ çıktısının doğrudan kesin bilgi olarak kabul edilmemesi gerektiğidir. Özellikle fiyat, müsaitlik ve ziyaret saatleri gibi değişken bilgiler ayrıca doğrulanmalıdır.
