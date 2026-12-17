# Nihai ürün: Yapay zekâ destekli akıllı stok analiz raporu

## Problem ve ürün

Küçük bir işletmenin hangi ürünleri yeniden sipariş açısından önce inceleyeceğini görmesini sağlayan, eşik hesabı ve öncelik listesi içeren bir stok analiz raporudur. Çıktı, stok sorumlusunun kontrol edebileceği somut bir karar destek içeriğidir; otomatik sipariş vermez.

Bu rapor ödev için hazırlanmış sentetik verilere dayanır; gerçek bir işletmenin stok tavsiyesi değildir. Girdi tablosu `ornek_stok_verisi.csv` dosyasındadır.

## Yöntem

Her ürün için `yeniden sipariş eşiği = günlük ortalama satış × tedarik süresi + güvenlik stoğu` hesaplandı. Mevcut stok eşikten düşükse “incele”, eşitse “eşikte”, yüksekse “şimdilik yeterli” olarak işaretlendi. “Stok açığı”, yalnızca mevcut stok ile eşik arasındaki farktır; önerilen sipariş miktarı değildir.

## Sonuçlar

| Ürün | Mevcut stok | Günlük ortalama satış | Tedarik süresi | Güvenlik stoğu | Eşik hesabı | Eşik | Durum | Eşiğe fark |
|---|---:|---:|---:|---:|---|---:|---|---:|
| Kahve | 45 | 12 | 5 | 20 | 12×5+20 | 80 | İncele | 35 eksik |
| Çay | 70 | 8 | 4 | 12 | 8×4+12 | 44 | Şimdilik yeterli | 26 fazla |
| Şeker | 30 | 10 | 3 | 15 | 10×3+15 | 45 | İncele | 15 eksik |
| Süt | 55 | 15 | 2 | 10 | 15×2+10 | 40 | Şimdilik yeterli | 15 fazla |
| Pirinç | 28 | 4 | 7 | 8 | 4×7+8 | 36 | İncele | 8 eksik |
| Makarna | 90 | 6 | 4 | 10 | 6×4+10 | 34 | Şimdilik yeterli | 56 fazla |
| Yağ | 20 | 3 | 6 | 6 | 3×6+6 | 24 | İncele | 4 eksik |
| Un | 35 | 5 | 5 | 10 | 5×5+10 | 35 | Eşikte | 0 |

## İnceleme önceliği

Yalnızca eşik açığına göre büyükten küçüğe sıralandığında: Kahve (35), Şeker (15), Pirinç (8), Yağ (4). Bu sıralama bütçe, ürün önemi, raf ömrü, minimum sipariş miktarı veya talep değişkenliğini içermez; sipariş emri olarak kullanılmamalıdır.

## Kullanım

1. CSV'deki her ürün için mevcut stok, günlük ortalama satış, tedarik süresi ve güvenlik stoğunu kontrol edin.
2. Eşiği belirtilen formülle hesaplayın ve mevcut stokla karşılaştırın.
3. Eşik altı ürünleri açığına göre inceleyin; sipariş vermeden önce işletmenin bütçe, tedarikçi ve ürün koşullarını ayrıca doğrulayın.

## Kontrol

Eşikler, CSV'deki sayılarla belirtilen formül uygulanarak hesaplandı. Örneğin kahve için `12 × 5 + 20 = 80`; mevcut stok 45 olduğundan eşik farkı `80 − 45 = 35` adettir. Diğer satırlar da aynı işlemle kontrol edilebilir. Bu kontrol, girdi değerlerinin gerçekliğini doğrulamaz.

## Yapay zekâ yanıtlarından yararlanma

ChatGPT, Codex ve Gemini'ye aynı stok verisiyle ilk ve geliştirilmiş promptlar verildi. Araçlar geliştirilmiş analizde aynı sekiz eşiği ve stok sınıflarını üretti. Bu ortak sonuçlar örnek raporun kontrolünde kullanıldı; yanıtlar otomatik olarak kabul edilmedi ve eşikler formülle yeniden hesaplandı. Yapay zekâ araçları örnek verinin gerçekliğini doğrulayamaz.
