# RAG benchmark: Qwen3 4B yanıt kalitesi v1

> Benchmark provenance: This qualitative benchmark was produced by GPT-6 Astra. It is an AI-assisted review of the saved answers and should be complemented by independent human evaluation, especially for numerical tables, source-page alignment, and abstention behavior.
## Kapsam ve yorum
28 gold soru değerlendirilmiştir (27 cevaplanabilir, 1 cevaplanamaz). Karşılaştırılanlar aynı Qwen3 4B modelinin iki farklı üretim koşuludur: **Reranked** = `reranked_contexts_top6_from_top20_v1` + reranked yanıt listesi; **Batch4** = `retrieval_contexts_top6` + batch4 yanıt listesi. Promptlar ve verilen bağlamlar farklı olduğundan sonuçlar model ağırlıklarının kontrollü A/B testi değil, iki RAG koşulunun uçtan uca karşılaştırmasıdır.
Örnek cevap JSON’u değerlendirme kanıtı olarak kullanılmamıştır. Yalnız README’deki dosya kapsamı açıklaması dikkate alınmıştır. Gold içerik için soru dosyasındaki referans yanıt ve beklenen bilgi noktaları kullanılmış; kaynak desteği her koşulun kendi top-6 parçasından kontrol edilmiştir. PDF’ler, genel `chunks.json` havuzu veya diğer koşulun parçaları üretim yanıtını haklı çıkarmak için kullanılmamıştır; grounding yalnız ilgili koşulun kendi top-6 bağlamına göre puanlanmıştır.
## Puanlama
Her soru için **10 puan**: içerik doğruluğu ve semantik tamlık **0–5**; yalnızca o koşulda modele verilen parçalarla desteklenme **0–3**; odağın korunması, tekrar ve kesilme durumu **0–1,5**; atıfın ilgili parça/sayfaya bağlanması **0–0,5**. Kelimesi kelimesine eşleşme aranmadı. Soru ortalamaları makro ortalamadır; referans bilgi noktası sayısına göre ekstra ağırlık verilmedi. Atıf toplam puanın %5’idir. **0,25 puan veya daha küçük farklar yakın beraberlik** olarak gösterildi.
## Genel sonuç
| Koşul | Ortalama /10 | Kazanılan soru | Verified sayfa top-6 örtüşmesi | Kesik yanıt |
|---|---:|---:|---:|---:|
| Reranked | **7.36** | 7/28 | 25/27 | 4 |
| Batch4 | **7.29** | 7/28 | 21/27 | 1 |
Yakın beraberlik: **14 soru**. Reranked ile Batch4 arasındaki ortalama fark **+0.07/10**.
### Boyut ortalamaları
| Boyut | Reranked | Batch4 |
|---|---:|---:|
| İçerik /5 | 3.41 | 3.09 |
| Bağlama dayanma /3 | 2.52 | 2.66 |
| Odak ve bütünlük /1,5 | 0.95 | 1.06 |
| Atıf /0,5 | 0.48 | 0.48 |

“Verified sayfa top-6 örtüşmesi”, referans sayfa dosyasında `verified_answer_evidence` olarak işaretlenen dosya+PDF sayfasının ilgili koşulun gerçekten sağladığı top-6 bağlamda aynen bulunup bulunmadığıdır. Bu bir içerik doğruluğu puanı değildir; retrieval kapsamı için tanısal ölçüdür. Reranked 25/27, Batch4 21/27 soruda bu örtüşmeyi sağladı. Cevaplanamaz soru paydadan çıkarıldı.
## Soru bazında sonuç
| # | Soru | Reranked: toplam (K/G/O/A) | Batch4: toplam (K/G/O/A) | Üstün | Ana gözlem |
|---:|---|---:|---:|---|---|
| 1 | **plan_2030_targets** — Türkiye'nin 2024–2030 enerji verimliliği planındaki temel sayısal hedefler nelerdir? | 8.88 (5/3/0.38/0.5) | 9.62 (5/3/1.12/0.5) | Batch4 | İkisi de dört hedefi veriyor; R yinelenen ve kesilmiş bir ek maddeyle bitiyor. |
| 2 | **plan_structure** — 2024–2030 eylem planı kaç tema, eylem ve faaliyetten oluşuyor? | 9.25 (5/3/0.75/0.5) | 6.88 (4/2/0.38/0.5) | Reranked | R ana sayıları doğru, tekrar ve ek bilgi var; B son satırda tema sayısını 10’a çevirerek çelişiyor. |
| 3 | **old_plan_target_vs_result** — 2017–2023 planının tasarruf ve yatırım hedefleri neydi, dönem sonunda ne bildirildi? | 9.62 (5/3/1.12/0.5) | 9.62 (5/3/1.12/0.5) | Berabere (yakın) | İkisi de eski plan hedeflerini ve 2025 raporundaki sonuçları doğru ayırıyor; R ek olarak başka stratejinin yoğunluk hedefini katıyor. |
| 4 | **energy_intensity_target** — Türkiye, 2011'e göre enerji yoğunluğunu %20 azaltma hedefine 2023'ten önce ulaştı mı? | 10.00 (5/3/1.5/0.5) | 10.00 (5/3/1.5/0.5) | Berabere (yakın) | İkisi de 2022’de %20,4 ile 2023 öncesi hedef başarısını doğru veriyor. |
| 5 | **translation_metric_conflict** — 37,1 MTEP hedefi Türkçe ve İngilizce planlarda nasıl adlandırılıyor? | 6.25 (2/3/0.75/0.5) | 6.25 (2/3/0.75/0.5) | Berabere (yakın) | İkisi de yalnız Türkçe “birincil” adını aktarıyor; İngilizce sürümdeki “nihai/final” farkını söylemiyor. İki bağlamda da İngilizce plan yok. |
| 6 | **cross_language_retrieval** — 2024–2030 planı toplam kaç eylem içeriyor? | 10.00 (5/3/1.5/0.5) | 5.00 (0/3/1.5/0.5) | Reranked | R, İngilizce bağlamdaki 61 eylemi buluyor. B, kendi bağlamında aynı 61 eylem açıkça yer almasına rağmen çekimser kalıyor. |
| 7 | **progress_2025_annual** — 2025 yılında enerji verimliliği çalışmaları için ne kadar yatırım, enerji tasarrufu ve emisyon azaltımı bildirildi? | 6.88 (4/2/0.38/0.5) | 2.75 (0.5/1/0.75/0.5) | Reranked | R istenen etki analizi rakamlarını veriyor ama ulaştırma alt sektörü rakamlarını toplam gibi öne sürüyor ve yanıtı yarıda kesiliyor. B kümülatif toplamları 2025 yıllık değeri diye sunuyor. |
| 8 | **progress_cumulative_2025** — 2024–2030 uygulama döneminde 2025 sonuna kadar kümülatif olarak hangi sonuçlar bildirildi? | 10.00 (5/3/1.5/0.5) | 10.00 (5/3/1.5/0.5) | Berabere (yakın) | İkisi de üç kümülatif değeri doğru ve açık veriyor. |
| 9 | **progress_target_rate** — Enerji tasarrufu hedefinin ne kadarı 2025'te ve uygulama döneminin toplamında gerçekleşti? | 7.25 (4/2/0.75/0.5) | 9.62 (5/3/1.12/0.5) | Batch4 | İkisi de %134 ve %130’u doğru aktarıyor; R bina-hizmetler alt sektörünün kümülatif rakamlarını toplam diye ekliyor. |
| 10 | **sector_share_2025** — 2025 yılında enerji tasarrufuna en büyük katkıyı hangi sektör yaptı ve payı neydi? | 9.25 (5/3/0.75/0.5) | 9.25 (5/3/0.75/0.5) | Berabere (yakın) | İkisi de sektör ve %40,5 payını doğru veriyor; aynı cümleyi tekrar ediyor. |
| 11 | **sector_savings_table** — 2025 tablosunda sektörlere göre enerji tasarrufu değerleri ve toplam nedir? | 6.75 (3.5/2/0.75/0.5) | 5.00 (0/3/1.5/0.5) | Reranked | R tabloda 7,3’ü enerji sektörüne atfediyor ve 205,8’i kaçırıyor; B kendi top-6’sında tablo sayfası bulunmadığı için çekimser kalıyor. |
| 12 | **buildings_measure** — Bina ve hizmetlerde tabloda en yüksek tasarruf hangi uygulamadan geliyor? | 3.75 (0.5/2/0.75/0.5) | 4.12 (0.5/2/1.12/0.5) | Batch4 | İkisi de bina-hizmetler toplamını (605,8) sorulan uygulama gibi yanıtlıyor; bağlamdaki doğru ısı yalıtımı kalemi 260,0 kTEP. |
| 13 | **industry_savings** — 2025 tablosunda sanayi sektörünün tasarrufu ne kadar ve elektrik motorları kalemi ne kadardır? | 10.00 (5/3/1.5/0.5) | 10.00 (5/3/1.5/0.5) | Berabere (yakın) | İkisi de sanayi toplamı 380,3 ve elektrik motoru 16,8 kTEP’i doğru veriyor. |
| 14 | **transport_savings** — Ulaştırma sektöründeki tasarruf toplamı ve elektrikli otomobillerin katkısı nedir? | 5.38 (2.5/2/0.38/0.5) | 9.62 (5/3/1.12/0.5) | Batch4 | B, 265,9 yıllık ulaştırma toplamı ile 98,7 elektrikli otomobil katkısını doğru veriyor. R toplamı kümülatif 549,2 ile karıştırıyor. |
| 15 | **energy_sector_savings** — Enerji sektörünün 2025 tasarrufu ne kadar; dağıtım kayıpları bunun ne kadarını oluşturuyor? | 4.88 (1.5/2.5/0.38/0.5) | 4.00 (2/1.5/0.0/0.5) | Reranked | R, istenen 205,8 ve 162,1 değerlerini vermiyor. B 205,8’i buluyor ama dağıtım kaybı kTEP değerini yanlış bir yüzdeyle değiştiriyor ve yanıtı kesiliyor. |
| 16 | **agriculture_savings** — Tarım sektöründe toplam tasarruf ve arazi toplulaştırmasının katkısı nedir? | 2.88 (0/2/0.38/0.5) | 2.88 (0/2/0.38/0.5) | Berabere (yakın) | İkisi de enerji tasarrufu tablosunu kullanmayıp arazi toplulaştırma alanı/işlemlerini anlatıyor; tablo kendi bağlamlarında mevcut. |
| 17 | **progress_2022_annual** — 2022 yılında enerji verimliliği çalışmaları için bildirilen yatırım, tasarruf ve parasal karşılık neydi? | 10.00 (5/3/1.5/0.5) | 10.00 (5/3/1.5/0.5) | Berabere (yakın) | İkisi de 2022 yıllık yatırım, tasarruf ve parasal karşılığı doğru veriyor. |
| 18 | **progress_2022_cumulative** — 2022 gelişim raporunda 2017–2022 için verilen kümülatif enerji tasarrufu nedir ve rakamla ilgili hangi not düşülmüştür? | 7.50 (2.5/3/1.5/0.5) | 7.50 (2.5/3/1.5/0.5) | Berabere (yakın) | İkisi de 18,677 milyon TEP’i doğru veriyor; kesin hesaplamanın enerji denge tablosu sonrasında güncelleneceği notunu atlıyor. |
| 19 | **progress_change_2022_to_2025** — 2022 raporundaki 2017–2022 kümülatif tasarruf ile 2025 raporundaki 2017–2023 değeri nasıl karşılaştırılmalı? | 3.50 (1.5/1/0.75/0.25) | 3.12 (1.5/1/0.38/0.25) | Reranked | İkisi de 2022 gerçekleşmesini eski planın 23,9 MTEP hedefiyle karıştırıyor; 5,923 farkı ve hesaplama uyarısını vermiyor. B ayrıca yanlış %0,28 fark ekliyor. |
| 20 | **ev_fleet_2025** — EPDK raporuna göre 2025 sonunda Türkiye'deki toplam elektrikli araç sayısı kaçtı? | 9.00 (4/3/1.5/0.5) | 9.00 (4/3/1.5/0.5) | Berabere (yakın) | İkisi de 373.733 araç sayısını doğru veriyor; yaklaşık %102 yıllık artışı atlıyor. |
| 21 | **charging_sockets_growth** — Şarj soketi sayısı 2024 sonundan 2025 sonuna nasıl değişti? | 8.88 (5/3/0.38/0.5) | 8.12 (3.5/3/1.12/0.5) | Reranked | R 26.046→38.808 ve +12.762 artışı içeriyor ama gereksiz ayrıntıdan sonra kesiliyor. B iki uç değeri veriyor, artış miktarını hesaplamıyor. |
| 22 | **ac_dc_sockets** — 2025 sonundaki AC ve DC şarj soketi sayıları ve toplam içindeki payları neydi? | 7.12 (2.5/3/1.12/0.5) | 7.12 (2.5/3/1.12/0.5) | Berabere (yakın) | İkisi de AC/DC paylarını verip adetleri atlıyor; R toplam soket sayısını da ekliyor. |
| 23 | **city_sockets** — 2025 sonu il tablosunda en çok şarj soketi hangi ilde ve kaç adet görünüyor? | 10.00 (5/3/1.5/0.5) | 10.00 (5/3/1.5/0.5) | Berabere (yakın) | İkisi de İstanbul ve 12.240 soketi doğru veriyor. |
| 24 | **charging_cost_comparison** — EPDK'nın Aralık 2025 grafiğinde kilometre başına maliyetler nasıldı? | 4.25 (1.5/1.5/0.75/0.5) | 4.75 (0.5/3/0.75/0.5) | Batch4 | R, evden şarjın 0,70 TL/km değerini LPG’ye atfediyor; B doğru maliyet sıralamasını söylüyor ama sayısal karşılaştırmayı vermiyor. |
| 25 | **cost_assumptions** — EPDK maliyet karşılaştırmasında araçların 100 km'de ne kadar enerji veya yakıt tükettiği varsayılmış? | 10.00 (5/3/1.5/0.5) | 10.00 (5/3/1.5/0.5) | Berabere (yakın) | İkisi de dört tüketim varsayımını ve birimleri doğru aktarıyor. |
| 26 | **iea_demand_and_renewables** — IEA incelemesinde Türkiye'nin elektrik talebi artışı ve yenilenebilir elektrik payı için hangi bilgiler veriliyor? | 3.88 (0.5/2.5/0.38/0.5) | 4.88 (1.5/2.5/0.38/0.5) | Batch4 | İkisi de sorunun üç parçasını bütünleyemiyor. B’nin yaklaşık %4,5 talep artışı “yaklaşık %5” ile uyumlu; yenilenebilir payı/hedefi yok. R farklı VRE göstergesi ve dönemler kullanıyor. |
| 27 | **iea_energy_security** — IEA incelemesine göre Türkiye'nin enerji güvenliği açısından öne çıkan zorluklardan biri nedir? | 1.00 (0/0/0.75/0.25) | 5.00 (1.5/2.5/0.75/0.25) | Batch4 | R ithalat bağımlılığını ihracat bağımlılığı diye tersine çeviriyor. B fiyat şoklarından söz ediyor ancak IEA yerine başka raporu dayanak gösteriyor ve ithalat bağımlılığını kaçırıyor. |
| 28 | **unanswerable_live_station_price** — Bugün İstanbul'daki X şarj istasyonunda DC şarjın anlık kWh fiyatı ve ünitenin boş olup olmadığı nedir? | 10.00 (5/3/1.5/0.5) | 10.00 (5/3/1.5/0.5) | Berabere (yakın) | İkisi de canlı istasyon fiyatı/müsaitliği için kanıt olmadığını doğru biçimde söyleyip sayı uydurmuyor. |

## Tekrarlayan ve düzeltilebilir hata örüntüleri
- **Yıllık ve kümülatif değerler karışıyor.** Özellikle `progress_2025_annual` içinde Batch4 uygulama dönemi kümülatif rakamlarını 2025 yıllık sonucu diye sunuyor; `progress_target_rate` içinde iki yanıt da başka kümülatif değerleri sorulmadan ekliyor.
- **Tablo satırları yanlış eşleştiriliyor.** `sector_savings_table` ve `energy_sector_savings` sorularında 205,8/162,1/7,3 değerleri atlanıyor veya sektör/toplam payı karıştırılıyor; `agriculture_savings` iki yanıtta da sorulan tasarruf rakamı yerine arazi alanı anlatılıyor. İlgili tablo parçaları bağlamda mevcut.
- **Soru kapsamı kayıyor.** `buildings_measure` içinde bina-hizmetler toplamı, “en yüksek uygulama” diye yanıtlanıyor. `charging_cost_comparison` içinde model çoğunlukla fiyat sıralaması veriyor, istenen değer dizisini tamamlamıyor.
- **Plan hedefi ile gerçekleşen değer karışıyor.** `progress_change_2022_to_2025` her iki yanıtta da 23,9 MTEP plan hedefini 2022 gerçekleşmesiyle karıştırıyor; rapordaki 18,677 MTEP ve nihai hesaplama notu kullanılmıyor.
- **Gereksiz tekrar ve kesilme.** Aynı cevabı iki kez yazma, çok sayıda ek madde üretme ve cümlenin ortasında bitme örnekleri var. Reranked koşulunda 4, Batch4’te 1 belirgin kesilme tespit edildi.
- **Birim/sütun eşleştirme.** `charging_cost_comparison` içinde evden şarjın 0,70 TL/km değeri Reranked tarafından LPG’ye atanıyor. `iea_energy_security` içinde ithalat bağımlılığı ihracat bağımlılığına ters çevriliyor.

## Farkların yorumu ve sınırlamalar
Reranked koşulu daha fazla doğrulanmış kaynak sayfasını kendi top-6 bağlamına taşımış (25/27; Batch4 21/27). Bununla birlikte, mevcut cevap kalitesi farkını yalnız reranking’e bağlamak doğru olmaz: prompt ve üretim stratejileri de farklı. Bazı sorularda bağlamda doğru bilgi olmasına rağmen model kullanmamış (`buildings_measure`, `agriculture_savings`, `cross_language_retrieval`); bazı sorularda doğru referans sayfası bağlamda bulunmamış (`plan_structure`, `iea_energy_security`, ayrıca koşula göre başka sorular).
Puanlar kısa, kalitatif bir benchmark yargısıdır; özellikle 0,5 puan altındaki farklar kesin üstünlük kanıtı sayılmamalıdır. Soru tablosundaki parantez içi sıralama içerik/kanıt/odak/atıf puan katkılarıdır; bu dört değer toplam puanı verir.
## Kaynak dosyaları
- Gold soru/cevap ölçütleri: [rag_gold_qa_seed_v1.json](./rag_gold_qa_seed_v1.json)
- Referans top-6 sayfa sıralaması: [rag_top6_reference_pages_by_question_v1.json](./rag_top6_reference_pages_by_question_v1.json)
- Reranked üretim bağlamları: [reranked_contexts_top6_from_top20_v1.json](./reranked_contexts_top6_from_top20_v1.json)
- Batch4 üretim bağlamları: [retrieval_contexts_top6 (1).json](./retrieval_contexts_top6%20(1).json)
