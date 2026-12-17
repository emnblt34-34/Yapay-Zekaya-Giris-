# Yapay Zekâ Destekli Akıllı Stok Analiz Sistemi

## Ödevin amacı

Bu çalışma, yapay zekâ araçlarının günlük bir karar probleminde nasıl kullanılabileceğini, promptların nasıl geliştirilebileceğini ve üretilen yanıtların nasıl eleştirel biçimde kontrol edilebileceğini inceler. Kullanılacak üretken yapay zekâ araçları ChatGPT, Codex ve Gemini'dir.

## Problem ve çözüm amacı

Küçük işletmeler hangi ürünleri yeniden sipariş açısından önce incelemeleri gerektiğini takip etmekte zorlanabilir. Bu ödevde, mevcut stok, günlük ortalama satış, tedarik süresi ve güvenlik stoğundan açıklanabilir bir yeniden sipariş eşiği hesaplayan örnek bir karar destek ürünü hazırlanır. Eşik altındaki ürünler inceleme için işaretlenir; sistem otomatik satın alma kararı vermez.

## Ödev dosyaları

- `promptlar.md`: Beş görev için ilk ve geliştirilmiş promptlar.
- `karsilastirma.md`: ChatGPT, Codex ve Gemini deney yöntemi, çıktı karşılaştırması ve doğrulama kayıtları.
- `sonuc.md`: Ürün, avantajlar, sorunlar, sınırlılıklar ve öğrencinin kişisel değerlendirmesi.
- `ekran-goruntuleri/`: Araçlarda yapılan gerçek deneylerden alınacak ekran görüntüleri.
- `ciktilar/`: Somut ürün olan stok analiz raporu ve raporda kullanılan sentetik CSV girdisi.

## Mevcut kapsam

Depoda önceden var olan bir stok uygulamasına ait kaynak kod tespit edilmedi. `ciktilar/` içeriği bu ödev için hazırlanmış, sentetik veriye dayalı açıklanabilir örnektir; bir veritabanına veya dashboard'a bağlı değildir. Beş görev için ilk ve geliştirilmiş promptlar ChatGPT, Codex ve Gemini yanıtlarıyla toplu olarak değerlendirildi; özet ve doğrulama kayıtları `karsilastirma.md` dosyasındadır. Ekran görüntüleri henüz eklenmemiştir.

## Örnek hesaplama

`yeniden_siparis_esigi = gunluk_ortalama_satis × tedarik_suresi_gun + guvenlik_stogu`

Bu basit kural talep tahmini değildir. Ürün gerçek kullanımda değerlendirilmeden önce gerçek stok/satış verisi, tedarik değişkenliği, minimum sipariş miktarı ve işletme kısıtları ayrıca ele alınmalıdır.

## Somut ürün

`ciktilar/ornek_stok_analizi.md`, stok eşiği sınıfları ve inceleme önceliğini veren nihai karar destek raporudur. `ciktilar/ornek_stok_verisi.csv` raporun sentetik girdisidir. ChatGPT, Codex ve Gemini çıktıları karşılaştırılmış; ortak sayısal bulgular formülle yeniden kontrol edilerek rapora alınmıştır.

## Güvenlik ve etik

Deneylerde kişisel bilgi, parola, API anahtarı veya paylaşılması uygun olmayan ticari veri kullanmayın. Yapay zekâ yanıtlarını doğrulamadan gerçek sipariş kararı olarak uygulamayın. Ham yanıtları ve araç/model bilgisini deney sırasında görüldüğü biçimde kaydedin.
