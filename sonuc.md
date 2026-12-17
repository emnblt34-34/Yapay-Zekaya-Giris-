# Sonuç ve kişisel değerlendirme

## Problem ve amaç

Küçük işletmelerde hangi ürünlerin yeniden sipariş açısından önce incelenmesi gerektiğini takip etmek zor olabilir. Bu çalışma, basit ve açıklanabilir bir eşik hesabıyla stok incelemesini destekleyen bir prototip oluşturmayı amaçlar. Prototip otomatik sipariş vermez ve gelecekteki talebi tahmin ettiğini iddia etmez.

## Oluşturulan ürün

`ciktilar/` klasöründe sentetik örnek veriler ve formüle dayalı örnek analiz raporu bulunur. Bu dosyalar gerçek işletme verisi değildir. ChatGPT, Codex ve Gemini yanıtları aynı eşik sonuçlarını verdi; yanıtlar raporu kontrol etmek ve özetlemek için kullanıldı, ardından hesaplar formülle yeniden doğrulandı.

## Deney sonuçları

Beş görevin ilk ve geliştirilmiş prompt yanıtları ChatGPT, Codex ve Gemini için karşılaştırıldı; kayıt ve doğrulama notları `karsilastirma.md` dosyasındadır. Eşik hesabındaki sayısal sonuçlar araçlar arasında tutarlıydı. Promptu ayrıntılandırınca çıktı biçimi, sıralama ölçütü ve sınırlar daha açık izlendi. Belirsiz ilk sipariş promptunda ChatGPT ve Gemini'nin sıralama/gerekçe tutarlılığı daha zayıftı. Veri kalitesi görevinde Gemini günlük satış biriminin yazım eksikliğini fark etti ama sonuç bölümünde bununla çelişti; bu yanıtı kontrol etmeden kabul etmemek gerektiğini gösterdi. Denemeler sentetik veriyle yapıldığından işletme performansı veya araçların genel başarısı hakkında sonuç çıkarılamaz.

## Avantajlar

- Hesaplama kuralı ve girdi alanları açık olduğundan sonuçlar elle kontrol edilebilir.
- Prompt iyileştirmesiyle yanıtın biçimi, varsayımları ve sınırları açıkça istenebilir.
- Sentetik veri, kişisel veya ticari bilgileri paylaşmadan çalışma akışını denemeyi sağlar.

## Sorunlar ve sınırlılıklar

- Örnek veri gerçek satış ve tedarik kayıtlarını temsil etmez.
- Sabit ortalama satış, ani talep değişimini ve mevsimselliği yakalamaz.
- Tedarik süresi değişebilir; formül bu belirsizliği modellemez.
- Minimum sipariş miktarı, bütçe, ürün raf ömrü, depolama kapasitesi ve sipariş maliyeti hesaba katılmaz.
- Üretken yapay zekâ yanlış aritmetik yapabilir, girdiyi atlayabilir veya verilmeyen varsayımlar ekleyebilir; yanıtlar kontrol edilmelidir.
- Mevcut GitHub deposunda önceden var olan bir stok uygulama kodu tespit edilmedi. Bu prototip, böyle bir sistemle entegre olduğunu iddia etmez.

## Öğrencinin tamamlaması gereken kişisel değerlendirme

Deneylerden sonra kendi deneyimine dayanarak doldur:

- En faydalı prompt değişikliği ne oldu ve neden?
- ChatGPT, Codex ve Gemini hangi yanıtlarda farklılaştı?
- Hangi hata veya eksikliği doğrulama sırasında buldun?
- Yapay zekâ yanıtını ürüne aktarırken neyi değiştirdin ya da kullanmadın?
- Bu prototip gerçek kullanım öncesinde hangi ek verilere ve kontrollere ihtiyaç duyar?

