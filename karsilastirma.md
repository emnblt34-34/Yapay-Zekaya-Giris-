# Yapay zekâ araçları ve prompt karşılaştırması

## Deney durumu

Bu dosya deney kayıtları ve değerlendirme ölçütlerini içerir. Beş görevin ilk ve geliştirilmiş prompt yanıtları ChatGPT, Codex ve Gemini için incelendi. ChatGPT model adı/tarihi kullanıcı tarafından belirtilmedi; Gemini arayüzde görünen adını ve tarihini bildirdi. Bu sentetik örnekteki sonuçlar araçların genel başarısı hakkında iddia oluşturmaz.

## Uygulama yöntemi

1. Her görevin ilk ve geliştirilmiş promptunu aynı sentetik veriyle ChatGPT, Codex ve Gemini'de yanıtlayın.
2. Araçlar arası karşılaştırmada aynı prompt metni ve girdi verisini kullanın. Araçta seçilebilen model adını ve deneme tarihini not edin.
3. Yanıtları düzenlemeden “Ham yanıt” alanına ekleyin. Kişisel veri veya API anahtarı eklemeyin.
4. Hesaplamaları CSV'deki değerlerle elle veya hesap makinesiyle kontrol edin. Uydurulmuş iddiaları, atlanan ürünleri ve talimata uyumu ayrıca işaretleyin.
5. Arayüzdeki araç adları/model sürümleri değişebilir; deneme sırasında görünen bilgiyi kaydedin.

## Değerlendirme ölçütleri

- **Doğruluk:** Formül ve aritmetik, verilen girdilerle tutarlı mı?
- **Eksiksizlik:** İstenen ürünler ve alanlar yanıt içinde yer alıyor mu?
- **Talimat uyumu:** Çıktı biçimi, sınırlar ve belirsizlik açıklamaları izlenmiş mi?
- **Uydurma/varsayım:** Verilmeyen bilgi sonuç gibi sunulmuş mu?
- **Kullanılabilirlik:** Yanıt, stok kararını incelemeyi kolaylaştırıyor mu?

## Aynı prompt: 1. görev, geliştirilmiş sürüm

**Deney girdisi:** `ciktilar/ornek_stok_verisi.csv` içindeki beş alan.

**Kullanılan prompt ve girdi:**

> Bir küçük işletmenin stok analisti gibi davran. Aşağıdaki tabloda ürün adı, mevcut stok, günlük ortalama satış, tedarik süresi (gün) ve güvenlik stoğu (adet) var. Her ürün için yeniden sipariş eşiğini `günlük ortalama satış × tedarik süresi + güvenlik stoğu` formülüyle hesapla. Mevcut stok eşikten düşükse ürünü “yeniden sipariş değerlendir”, eşitse “eşikte”, yüksekse “şimdilik yeterli” olarak sınıflandır. Girdideki değerleri değiştirme; eksik veya negatif değer varsa hesaplama yapmadan belirt. Sonucu tablo olarak ver ve kullandığın formülü açıkla. Bu basit eşik analizinin talep tahmini olmadığını da belirt.
>
> | Ürün | Mevcut stok | Günlük ortalama satış | Tedarik süresi (gün) | Güvenlik stoğu |
> |---|---:|---:|---:|---:|
> | Kahve | 45 | 12 | 5 | 20 |
> | Çay | 70 | 8 | 4 | 12 |
> | Şeker | 30 | 10 | 3 | 15 |
> | Süt | 55 | 15 | 2 | 10 |
> | Pirinç | 28 | 4 | 7 | 8 |
> | Makarna | 90 | 6 | 4 | 10 |
> | Yağ | 20 | 3 | 6 | 6 |
> | Un | 35 | 5 | 5 | 10 |

**ChatGPT**

- Deneme tarihi/model: Kullanıcı tarafından ChatGPT'de çalıştırıldı; tarih/model adı belirtilmedi.
- Ham yanıt: Kullanıcı yanıtındaki tablo düzeni kopyalama sırasında bozulmuş göründüğü için içerik korunarak okunabilir tablolar hâline getirildi.

  Formül: `(Günlük Ortalama Satış × Tedarik Süresi) + Güvenlik Stoğu`. Sınıflandırma: stok eşikten düşükse “Yeniden sipariş değerlendir”, eşitse “Eşikte”, yüksekse “Şimdilik yeterli”.

  | Ürün | Mevcut stok | Sipariş eşiği | Durum |
  |---|---:|---:|---|
  | Kahve | 45 | 80 | Yeniden sipariş değerlendir |
  | Çay | 70 | 44 | Şimdilik yeterli |
  | Şeker | 30 | 45 | Yeniden sipariş değerlendir |
  | Süt | 55 | 40 | Şimdilik yeterli |
  | Pirinç | 28 | 36 | Yeniden sipariş değerlendir |
  | Makarna | 90 | 34 | Şimdilik yeterli |
  | Yağ | 20 | 24 | Yeniden sipariş değerlendir |
  | Un | 35 | 35 | Eşikte |

  Hesaplama detayları: Kahve `(12×5)+20=80`; Çay `(8×4)+12=44`; Şeker `(10×3)+15=45`; Süt `(15×2)+10=40`; Pirinç `(4×7)+8=36`; Makarna `(6×4)+10=34`; Yağ `(3×6)+6=24`; Un `(5×5)+10=35`.

  Genel değerlendirme: 4 ürün yeniden sipariş açısından değerlendirilmeli, 1 ürün eşikte, 3 ürün şimdilik yeterli. Eşik altındaki farklar Kahve 35, Şeker 15, Pirinç 8 ve Yağ 4 adettir. Yanıt, analizin talep tahmini olmadığını ve tüm girdilerin eksiksiz, negatif olmayan değerler olduğunu belirtiyor.
- Kontrol notu: Sekiz eşik hesabı, sınıflandırmalar ve 4/1/3 toplamı örnek CSV ile tutarlı. Yanıttaki “eşik altında” farkları da eşik eksi mevcut stok olarak doğru hesaplanmış.

**Codex**

- Deneme tarihi/model: 17 Aralık 2026 / Codex (bu oturum; arayüzde model adı ayrıca kaydedilmedi).
- Ham yanıt:

  Formül: **Yeniden sipariş eşiği = günlük ortalama satış × tedarik süresi + güvenlik stoğu.** Mevcut stok eşikten düşükse “yeniden sipariş değerlendir”, eşitse “eşikte”, yüksekse “şimdilik yeterli” olarak sınıflandırılır. Tablodaki değerlerde eksik veya negatif alan yok.

  | Ürün | Eşik hesabı | Yeniden sipariş eşiği | Mevcut stok | Durum |
  |---|---:|---:|---:|---|
  | Kahve | 12 × 5 + 20 | 80 | 45 | Yeniden sipariş değerlendir |
  | Çay | 8 × 4 + 12 | 44 | 70 | Şimdilik yeterli |
  | Şeker | 10 × 3 + 15 | 45 | 30 | Yeniden sipariş değerlendir |
  | Süt | 15 × 2 + 10 | 40 | 55 | Şimdilik yeterli |
  | Pirinç | 4 × 7 + 8 | 36 | 28 | Yeniden sipariş değerlendir |
  | Makarna | 6 × 4 + 10 | 34 | 90 | Şimdilik yeterli |
  | Yağ | 3 × 6 + 6 | 24 | 20 | Yeniden sipariş değerlendir |
  | Un | 5 × 5 + 10 | 35 | 35 | Eşikte |

  Bu basit eşik hesabı talep tahmini değildir; verilen ortalama satış, tedarik süresi ve güvenlik stoğuna göre mevcut stoğu karşılaştırır.

- Kontrol notu: Eşik ve durum değerleri örnek veriyle aritmetik olarak çapraz kontrol edildi; sekiz satırın hesabı doğru.

**Gemini**

- Deneme tarihi/model: 17 Aralık 2026 / Gemini (kullanıcının bildirdiği arayüz adı).
- Ham yanıt özeti: İlk promptta Kahve, Şeker, Pirinç ve Yağı kritik; Un'u eşikte, Çay, Süt ve Makarnayı daha rahat olarak belirtti. Geliştirilmiş promptta sekiz eşiği de doğru hesaplayıp sınıflandırdı; tüm hesapları gösterdi.
- Kontrol notu: Eşikler ve sınıflandırmalar aritmetik olarak doğru.

**Karşılaştırma:** Üç araç da geliştirilmiş promptta aynı eşikleri ve sınıfları verdi. Gemini tüm aritmetik işlemleri satır satır gösterdi; ChatGPT örnek hesaplama sundu; Codex her satırın girdilerini tabloya koydu.

## İlk ve geliştirilmiş prompt karşılaştırması: 1. görev

### İlk prompt deneyi

**Prompt:** “Stokları analiz et ve kritik ürünleri söyle.” Aynı sekiz ürünlük CSV verisi prompta eklendi.

**ChatGPT yanıtı (kullanıcının aktardığı içerik, tablo düzeni okunabilirlik için normalize edildi):** Formülü kullandı; Kahve (80 eşik, 45 mevcut), Şeker (45, 30), Pirinç (36, 28) ve Yağ (24, 20) ürünlerini kritik olarak belirledi. Çay (44, 70), Süt (40, 55) ve Makarna (34, 90) yeterli; Un (35, 35) eşikte olarak sınıflandırıldı. Eşik altı farklarını sırasıyla 35, 15, 8 ve 4 adet verdi. Genel toplamı 4 kritik, 1 eşikte, 3 yeterli olarak bildirdi. Kahve ve şekeri önce değerlendirme önerisi yaptı ve yöntemin talep tahmini olmadığını belirtti.

**Codex yanıtı (aynı ilk prompt ve veri):**

| Ürün | Mevcut stok | Eşik hesabı | Eşik | Durum |
|---|---:|---|---:|---|
| Kahve | 45 | 12×5+20 | 80 | Kritik; 35 adet eşik altında |
| Çay | 70 | 8×4+12 | 44 | Yeterli |
| Şeker | 30 | 10×3+15 | 45 | Kritik; 15 adet eşik altında |
| Süt | 55 | 15×2+10 | 40 | Yeterli |
| Pirinç | 28 | 4×7+8 | 36 | Kritik; 8 adet eşik altında |
| Makarna | 90 | 6×4+10 | 34 | Yeterli |
| Yağ | 20 | 3×6+6 | 24 | Kritik; 4 adet eşik altında |
| Un | 35 | 5×5+10 | 35 | Eşikte |

Toplam: 4 kritik, 1 eşikte, 3 yeterli. Bu eşik karşılaştırması gelecek satışları tahmin etmez.

### Gözlenen fark

İlk promptta iki araç da aynı kritik ürünleri, eşikleri, sınıfları ve toplamları verdi; hesaplamalar örnek veriyle uyumlu. Kullanıcı tarafından aktarılan ChatGPT yanıtı kritik ürünler için öncelik önerisi de ekledi. Geliştirilmiş prompt ise istenen sınıf adlarını, tablo biçimini, eksik/negatif veriye yaklaşımı ve yöntemin tahmin olmadığının açıklanmasını açıkça tarif ediyor. Bu örnekte geliştirilmiş promptla temel sayısal sonuçlar değişmedi; yanıtın biçimi ve beklenen kapsamı daha açık hâle geldi. Aktarılan ChatGPT tablosunun biçimi bozuk olduğundan okunabilirlik farkı araç çıktısıyla kopyalama biçimini birbirinden kesin ayırmak mümkün değil.

## İlk prompt deneyi: 2. görev, sipariş önceliği

**Prompt:** “Hangi ürünleri önce sipariş etmeliyim?” Aynı sekiz ürünlük stok tablosu verildi. İlk prompt sıralama ölçütünü belirtmedi.

**ChatGPT yanıtı (kullanıcının aktardığı içerik, tablolar okunabilirlik için normalize edildi):** Stok açığına göre Kahve (35), Şeker (15), Pirinç (8), Yağ (4) sıralaması yaptı; ayrıca Un'u eşikte, öncelik 5 olarak listeledi. Çay, Süt ve Makarna'yı sipariş gerektirmeyen ürünler olarak verdi. Sonuç paragrafında ilk olarak Kahve, Pirinç ve Şeker'i, ardından Yağ'ı değerlendirmeyi önerdi; Pirinç ve Yağ'ın tedarik sürelerinin uzunluğunu vurguladı. Kesin tükenme tarihi/talep tahmini olmadığını ve sipariş miktarlarının ayrıca belirlenmesi gerektiğini belirtti.

**Codex yanıtı (aynı ilk prompt ve veri):**

| Öncelik | Ürün | Mevcut stok | Eşik | Eşik açığı |
|---:|---|---:|---:|---:|
| 1 | Kahve | 45 | 80 | 35 |
| 2 | Şeker | 30 | 45 | 15 |
| 3 | Pirinç | 28 | 36 | 8 |
| 4 | Yağ | 20 | 24 | 4 |

Çay (70/44), Süt (55/40) ve Makarna (90/34) eşik üstünde; Un (35/35) eşikte. Açıkça verilen bir sıralama kuralı olmadığından bu sıralama yalnızca eşik açığını büyükten küçüğe dizer. Tedarik süresi, stok açığına göre sıralamadan ayrı bir risk etmenidir; gerçek sipariş kararı için sipariş miktarı, bütçe ve ürün kısıtları da gerekir.

**Gözlenen fark ve doğrulama:** İki yanıtta da eşikler ve dört eşik altı ürün doğru. Kahve, Şeker, Pirinç, Yağ sıralaması stok açığının azalan sırasıyla uyumlu. ChatGPT, sıralamada stok açığını kullandığını söylese de sonuçta Pirinç'i Şeker'in önüne alıyor; ayrıca “ilk sipariş grubu” olarak dört ürünü sayıp sonuçta ilk üç olarak Kahve, Pirinç, Şeker'i öneriyor. Bu nedenle yanıtın sıralama ölçütü kendi içinde tam tutarlı değil. Codex, belirsiz ilk promptta sıralama ölçütünü açık varsayım olarak belirtti. Geliştirilmiş promptta sıralama kuralının ve eşik üstü/eşikte ürünlerin dahil edilip edilmeyeceğinin açıkça yazılması bu belirsizliği azaltır.

Gemini'nin ilk ve geliştirilmiş yanıtları da kullanıcı tarafından toplu deney çıktısı olarak sağlandı; bu dosyanın toplu analiz bölümünde değerlendirilmiştir.

## İlk prompt ve geliştirilmiş prompt karşılaştırması

Her görev için aşağıdaki alanları doldurun:

| Görev | Araç | İlk prompt sonucu | Geliştirilmiş prompt sonucu | Gözlenen fark ve kontrol |
|---|---|---|---|---|
| Kritik stokları belirleme | ChatGPT | Tamam: eşikler ve sınıflar doğru | Tamam: aynı eşikler/sınıflar; kapsam daha belirgin | İki sürümde sayısal sonuç aynı; aktarılmış ilk yanıt tablosu biçimce bozuk |
| Kritik stokları belirleme | Codex | Tamam: eşikler ve sınıflar doğru | Tamam: aynı eşikler/sınıflar; kapsam daha belirgin | İki sürümde sayısal sonuç aynı; geliştirilmiş prompt kapsamı daha net tarif ediyor |
| Kritik stokları belirleme | Gemini | Tamam: kritik ürünleri belirledi | Tamam: eşikler ve sınıflar doğru | Geliştirilmiş yanıtta tüm hesapları gösterdi |
| Yeniden sipariş önceliği | ChatGPT | Tamam: 4 ürünü değerlendirme önerisi | Tamam: açık azalan sırada; veri kısıtları belirtilmiş | Hesaplar doğru; ilk yanıt sıralamayı açık vermedi |
| Yeniden sipariş önceliği | Codex | Tamam: açık azalan sırada | Tamam: açık azalan sırada; kesin sipariş miktarı yok | Hesaplar doğru; varsayımlar açıklandı |
| Yeniden sipariş önceliği | Gemini | Tamam: 4 ürünü siparişe aday saydı | Tamam: açık azalan sırada; veri kısıtları belirtilmiş | Hesaplar doğru; ilk yanıt “sipariş et” diye fazla kesin |
| Veri kalitesi kontrolü | ChatGPT | Tamam: görünür sorun yok, gerçekliği doğrulanamaz | Tamam: boş/tekrar/tür/negatif sorun yok diye raporladı | Günlük satış birimini tabloda açıkça gösterilenden fazla kesin sundu |
| Veri kalitesi kontrolü | Codex | Tamam: görünür alan ve sayı sorunu yok | Tamam: satış biriminin `/gün` biçiminde belirtilmesini önerdi | Etiket açıklığı ile veri hatasını ayırdı |
| Veri kalitesi kontrolü | Gemini | Tamam: sayısal hata yok dedi | Tamam: `/gün` ifadesinin eksik olduğunu fark etti | Birim eksikliğini doğru fark etti, fakat sonunda “sorun bulunmadı” diyerek çelişti |
| Yönetici özeti | ChatGPT | Tamam: kritik ürünleri ve eşiktekini özetledi | Tamam: 4/1/3 dağılımını ve kontrol önerisini verdi | İlk yanıt daha genel; geliştirilmiş yanıt kapsamı izledi |
| Yönetici özeti | Codex | Tamam: 4/1/3 dağılımı ve en yüksek açık | Tamam: sınırlı, veriye dayalı özet | Her iki yanıt da hesaplarla uyumlu |
| Yönetici özeti | Gemini | Tamam: ürün durumlarını özetledi | Tamam: 4/1/3 ve Kahve 35 açık bulgusu | İstenen biçim ve kelime sınırına uydu |
| Yöntem sınırlılıkları | ChatGPT | Tamam: sabit talep, gecikme, güvenlik stoğu vb. | Tamam: avantaj/risk/veri gereksinimi ayrımı | Geliştirilmiş yanıt başlık ve kapsamı iyi izledi |
| Yöntem sınırlılıkları | Codex | Tamam: temel varsayımları ve maliyet sınırlarını belirtti | Tamam: avantaj/risk/veri ihtiyacı ve yöntem sınırı | Verilmeyen işletme bilgilerini gerçek gibi sunmadı |
| Yöntem sınırlılıkları | Gemini | Tamam: temel talep/tedarik/raf ömrü/bütçe kısıtları | Tamam: avantaj/risk/veri gereksinimi ve tahmin olmadığı | Verilen sınırlar içinde doğru; ChatGPT daha fazla ayrıntı verdi |

## Toplu deneyin araçlar arası analizi

ChatGPT ve Gemini, beş görevin ilk ve geliştirilmiş promptlarına aynı sentetik tabloyla yanıt verdi. Codex'in yanıtları da aynı görev metinleri ve veri üzerinden üretildi. Aşağıdaki değerlendirmeler ham yanıtların özetlenmiş, biçimi normalize edilmiş kayıtlarıdır; kullanıcı tarafından aktarılan ChatGPT ve Gemini yanıtlarının tüm metni bu dosyada tekrar edilmemiştir.

### 1. Kritik stokları belirleme

Üç araç da geliştirilmiş promptta sekiz eşik hesabını ve sınıflandırmayı doğru verdi: Kahve, Şeker, Pirinç ve Yağ eşik altında; Un eşikte; Çay, Süt ve Makarna eşik üstünde. İlk promptta ChatGPT ve Gemini kritik dört ürünü belirledi; Gemini ve Codex de eşikteki Un'u ilk yanıtta ayrıca görünür kıldı. Geliştirilmiş prompt tüm araçlarda daha açık, kontrol edilebilir çıktı sağladı. ChatGPT örnek bir hesabı gösterirken Gemini hesapların tamamını satır satır gösterdi; Codex her ürün için formül girdilerini tabloya ekledi.

### 2. Yeniden sipariş önceliği

Geliştirilmiş promptta üç araç da yalnızca eşik altı ürünleri doğru biçimde stok açığına göre Kahve (35), Şeker (15), Pirinç (8), Yağ (4) sıraladı. ChatGPT ve Gemini sipariş miktarı, bütçe, minimum sipariş ve raf ömrü bilgilerinin eksikliğini belirtti. İlk prompt belirsiz olduğundan ChatGPT ve Gemini öncelik sırasını net ve tutarlı biçimde kurmadı; Gemini sipariş emri gibi kesin bir dil kullandı. İlk deneme örneklerinde ölçütleri açık yazmanın önemi görüldü.

### 3. Veri kalitesi kontrolü

Ürün adı ve beş alan tüm satırlarda mevcut; yinelenen ad, sayı olmayan değer veya negatif sayı yok. Günlük satış alanı günlük ortalama olarak tanımlanıyor ancak tablo başlığında birim yalnızca “adet” diye yazılmış; “adet/gün” ibaresi daha açık olur. Gemini geliştirilmiş yanıtında bu etiket açıklığı sorununu fark etti, fakat ardından “belirtilen kontrollerde sorun bulunmadı” dediği için kendi içinde çelişti. ChatGPT birimi `adet/gün` olarak sunup veride açıkça belirtilmiş gibi yazdı; bu, başlıktaki ifadeden daha kesin. Codex bu durumu veri hatası yerine etiket açıklığı önerisi olarak değerlendirdi. Gerçek işletme kayıtlarının doğru/güncel olduğu sentetik örnekten doğrulanamaz.

### 4. Yönetici özeti

Üç aracın geliştirilmiş yanıtları doğru 4/1/3 sınıf dağılımını verdi. ChatGPT ve Gemini önerilen kontrol adımlarını ekledi; Gemini en yüksek açığı da (Kahve, 35 adet) belirtti. İlk prompt yanıtları daha genel kaldı; ChatGPT'nin ilk yanıtındaki “stok kaybı yaşamamak” ifadesi tabloda kanıtlanmış bir sonuç değildir. Geliştirilmiş prompt, veriye bağlı kalmayı ve özet biçimini iyileştirdi.

### 5. Yöntemin sınırları

Üç araç da yöntemin sabit talep/tedarik varsayımını ve bunun tahmin ya da otomatik sipariş kararı olmadığını belirtti. Geliştirilmiş yanıtlarda bütçe, minimum sipariş, raf ömrü ve veri kalitesi gibi pratik gereksinimler daha düzenli ele alındı. ChatGPT daha geniş avantaj/risk listesi sundu; Gemini ve Codex de temel sınırlılıkları kapsadı. Bu maddeler yöntemin genel değerlendirmeleridir; gerçek bir işletmenin risk düzeyini ölçmez.

### Genel değerlendirme

Bu sentetik örnekte sayısal hesaplarda belirgin bir araç farkı görülmedi; en belirgin farklar promptun belirsiz olduğu ilk görevlerde yanıtların kapsamı, gerekçelendirme tutarlılığı ve birim ifadesinin ele alınışında ortaya çıktı. Bu küçük örnek araçların genel performansını kanıtlamaz. Prompt geliştirme, biçimi ve sınırları belirginleştirdi; sonuçların güvenilirliği yine girdilerin doğruluğuna ve bağımsız kontrole bağlıdır.

## Bilgi doğrulama kaydı

`ciktilar/ornek_stok_analizi.md` içindeki örnek eşikler, yayımlanmış bir evrensel stok standardı olarak değil, bu ödev prototipi için seçilmiş açık bir hesaplama kuralı olarak kullanılır. Her ürünün eşiği `günlük ortalama satış × tedarik süresi + güvenlik stoğu` ile yeniden hesaplanabilir. Bu doğrulama aritmetiği kontrol eder; satış verisinin gerçekliğini veya yöntemin işletmeye uygunluğunu kanıtlamaz.

| Kontrol edilen iddia/çıktı | Kontrol yöntemi veya kaynak | Sonuç |
|---|---|---|
| Örnek ürün eşikleri ve stok farkları | CSV değerleri ve dosyada açıklanan formülle aritmetik kontrol | Sekiz ürünün eşik ve stok farkları aritmetik olarak kontrol edildi; girdi değerlerinin gerçekliği doğrulanmadı |
| Üretken yapay zekâ yanıtları | Ham yanıtları formül, girdi ve prompt koşullarıyla kontrol | ChatGPT, Codex ve Gemini yanıtları gözden geçirildi; kullanıcı tarafından verilen araç/model tarih bilgileri dışında doğrulama aritmetik ve tutarlılık kontrolüdür |

