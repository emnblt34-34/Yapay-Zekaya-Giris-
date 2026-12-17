# Promptlar: Akıllı Stok Analizi

Bu dosyada beş görev için ilk ve geliştirilmiş promptlar bulunur. Geliştirilmiş sürümlerde rol, girdi, varsayımlar, çıktı biçimi ve belirsizliklerin belirtilmesi istenir. ChatGPT, Codex ve Gemini ile yapılan deneylerin karşılaştırma ve doğrulama kayıtları `karsilastirma.md` dosyasındadır.

## 1. Kritik stokları belirleme

**İlk prompt**

> Stokları analiz et ve kritik ürünleri söyle.

**Geliştirilmiş prompt**

> Bir küçük işletmenin stok analisti gibi davran. Aşağıdaki tabloda ürün adı, mevcut stok, günlük ortalama satış, tedarik süresi (gün) ve güvenlik stoğu (adet) var. Her ürün için yeniden sipariş eşiğini `günlük ortalama satış × tedarik süresi + güvenlik stoğu` formülüyle hesapla. Mevcut stok eşikten düşükse ürünü “yeniden sipariş değerlendir”, eşitse “eşikte”, yüksekse “şimdilik yeterli” olarak sınıflandır. Girdideki değerleri değiştirme; eksik veya negatif değer varsa hesaplama yapmadan belirt. Sonucu tablo olarak ver ve kullandığın formülü açıkla. Bu basit eşik analizinin talep tahmini olmadığını da belirt.

## 2. Yeniden sipariş önceliği

**İlk prompt**

> Hangi ürünleri önce sipariş etmeliyim?

**Geliştirilmiş prompt**

> Aşağıdaki ürün tablosundan yeniden sipariş eşiğinin altında kalan ürünleri belirle. Öncelik sırasını önce stok açığına (`eşik − mevcut stok`; büyük açık önce), eşitlikte tedarik süresine (uzun süre önce) göre ver. Her satırda ürün, eşik, mevcut stok, açık ve sıralama gerekçesi bulunsun. Eşiğin üstündeki ürünleri sipariş listesine alma. Sipariş miktarı, bütçe, minimum sipariş miktarı ve raf ömrü bilgileri verilmediği için kesin satın alma emri oluşturma; bu eksiklerin kararı nasıl etkilediğini kısaca yaz. Yalnızca verilen sayıları kullan.

## 3. Veri kalitesi kontrolü

**İlk prompt**

> Bu stok verisinde hata var mı?

**Geliştirilmiş prompt**

> Stok tablosunu veri kalitesi açısından incele. Beklenen alanlar: ürün adı, mevcut stok (sıfır veya pozitif adet), günlük ortalama satış (sıfır veya pozitif adet/gün), tedarik süresi (pozitif gün) ve güvenlik stoğu (sıfır veya pozitif adet). Boş alanları, yinelenen ürün adlarını, sayı olmayan değerleri, negatif değerleri ve birim uyuşmazlıklarını ayrı ayrı listele. Şüpheli bir değeri kendin düzeltme ve eksik bilgi uydurma; ilgili satırın analiz için neden bekletilmesi gerektiğini açıkla. Sorun yoksa “belirtilen kontrollerde sorun bulunmadı” de, verinin kesinlikle hatasız olduğunu iddia etme.

## 4. Analiz sonucunu yöneticiye açıklama

**İlk prompt**

> Stok analizini özetle.

**Geliştirilmiş prompt**

> Aşağıdaki hesaplanmış stok tablosunu işletme yöneticisinin anlayacağı Türkçe ile en fazla 120 kelimede özetle. Eşik altında, eşikte ve eşik üstünde kaç ürün olduğunu say; yalnızca tabloda doğrulanabilen bulguları kullan. Belirsiz talep, kampanya, mevsimsellik ve tedarik gecikmesi hakkında veri yoksa bunları sonuç gibi sunma. Özeti “bulgu”, “önerilen kontrol” başlıklarıyla ver ve otomatik sipariş verilmediğini belirt.

## 5. Analiz yönteminin sınırlarını değerlendirme

**İlk prompt**

> Bu stok yönteminin eksikleri neler?

**Geliştirilmiş prompt**

> Yöntem şu varsayıma dayanıyor: yeniden sipariş eşiği = günlük ortalama satış × tedarik süresi + güvenlik stoğu. Bu yöntemi küçük işletme için açıklarken avantajları, riskleri ve veri gereksinimlerini ayrı başlıklarda değerlendir. Talebin sabit olduğu varsayımının, geçmiş verinin kalitesinin, tedarik süresi değişkenliğinin, minimum sipariş miktarlarının, bütçenin ve ürün raf ömrünün etkisini belirt. Yöntemin kesin talep tahmini veya otomatik satın alma kararı olmadığını açıkça söyle. Verilmeyen işletme bilgileri hakkında varsayım kurma.

## Deney kayıtları

Deneyleri tekrarlarken her prompt için kullanılan tam metni, tarihi, araç/model arayüzünde görünen adı, ham yanıtı ve varsa takip promptunu `karsilastirma.md` dosyasına kaydedin. Sonuçlar doğrulanmadan prompt başarısı hakkında iddiada bulunmayın.
