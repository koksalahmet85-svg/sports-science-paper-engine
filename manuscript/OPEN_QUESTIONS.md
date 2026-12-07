# Açık sorular — Q1 hakem riski haritası (tez metnine göre güncellendi)

Kaynak: tez tam metni (Ege Üniv., 2026, "Avrupa Ligi Basketbol Takımlarının Diziliş Rotasyonlarının Yapay Zeka Tabanlı Analizi") + Consensus taraması (`literature/consensus_report.md`).
Durum: ✅ tezde karşılanmış · ⚠️ kısmen · ❌ açık. Öncelik: 🔴 reddettirebilir · 🟠 major · 🟡 minor.

## 🔴 Kritik (makaleye taşınmadan önce çözülmeli)

1. ⚠️ **VAL40 + GBR döngüselliği.** Tez bunu açıkça kabul ediyor: öznitelikler VAL40'ın aritmetik bileşenlerini içeriyor; R² = 0,949 "tahmin değil açıklayıcı ayrıştırma" olarak yorumlanıyor. Şeffaflık iyi, ama Q1 hakem "o zaman GBR aşaması neden var?" diye soracak.
   **Öneri (birini seç):** (a) Makale A'dan GBR'yi çıkar, VAL40'ı doğrudan kullan; (b) GBR'yi **ileriye dönük** kur: t sezonunun özniteliklerinden t+1 sezonunun VAL40'ını tahmin et — bu gerçek bir tahmin görevi olur ve ILP'ye girdi olarak savunulabilir.

2. 🔬 **Ki-kare / "rastlantısal değil" iddiası — tezin kendi arketipleriyle (birebir) ve EuroLeague API verisiyle yeniden sınandı.** DKR fazlalığı yalnızca kısa süreli KAYBEDEN dizilimlerde; ≥ 2 dk filtresiyle bileşim şanstan ayrışmıyor (rapor: `manuscript/analysis/formula_test_report.md`).
   - Tezin formül seçim süreci aynen uygulanıp permütasyonla (takım-sezon blokları, B = 1000) sınandığında **anlamlı formül sayısı hiçbir varyantta şansla beklenenin üzerinde değil**.
   - Naif χ² küçük p verirken permütasyon p'si büyüyor: tezdeki χ² bağımsızlık varsayımını ihlal ediyor.
   - ≥ 2 dk dizilim-maç filtresiyle (kısa dizilimlerin "kötü gidince oyundan alınma" yanlılığı giderilince) arketip bileşimi şanstan ayrışmıyor; DKR aşırı temsili kayboluyor.
   - **Sınırlılık:** EK-2.5 koduyla elde edilen kümeler tezdekiyle aynı değil (bkz. #16). Kesin sonuç için tezin arketip atama dosyası gerekli.
   - **Makale için öneri:** "Başarılı formüllerde arketip dağılımı rastlantısal değildir" iddiası bu haliyle makaleye taşınmamalı. Yerine dakika/hücum ağırlıklı, rakibe göre düzeltilmiş dizilim modeli (RAPM tipi) ile arketip etkisi sınanmalı.

3. ❌ **Küme kalitesi düşük: silhouette = 0,089** (K=6'da 0,115). Tez bunu "keskin sınıf değil işlevsel etiket" olarak çerçeveliyor ve GMM karşılaştırması yapmış (Tablo 10) — iyi. Ama kararlılık analizi yok.
   **Öneri:** Bootstrap küme kararlılığı (Jaccard; [@hennig2007cluster]); sezonlar arası kararlılık; K seçimini CH + DB + kararlılık birlikte gerekçelendir. Yumuşak üyelik (GMM) zaten var — [@kalman2020lineup] ile aynı yaklaşım, karşılaştırmalı sun.

4. ❌ **ILP için örneklem dışı doğrulama yok; optimizasyoncunun laneti** [@smith2006optimizer]. Optimal beşli toplam değeri (131,6–142,7) VAL40 tahminlerinin toplamı; sahadaki karşılığı sınanmamış. Tez de H4 için "gerçek maçlarda geriye dönük doğrulama yapılmamıştır" diyor.
   **Öneri:** 2016–2022'de seç, 2023–2024'te ILP beşlilerinin (veya en yakın gözlenen beşlilerin) hücum başına net verimini gerçek rotasyonlarla karşılaştır.

## 🟠 Major

5. ⚠️ **Segment gürültüsü.** Ortalama stint süresi 1,95 dk (Tablo 8). Segment düzeyi öngörü gücü r = 0,074 — tez bunu dürüstçe raporluyor.
   **Öneri:** Hücum sayısı eşiği + ağırlıklandırma; dizilim değerini regularize et (L-RAPM, öncül olarak arketip bilgisi: [@petridis2026lineup]). Bu aynı zamanda Bayesgil katmanını güçlendirir.
6. ⚠️ **Seçim yanlılığı.** DKR (Düşük Kullanım Rol) aşırı temsili muhtemelen "rol oyuncuları yıldızlarla birlikte oynar" seçim mekanizması — tez Bölüm 5.3'te kabul ediyor. Makalede rakip ve oyuncu kalitesine göre düzeltme ile sınanmalı.
7. ✅ **Zamansal sızıntı.** Eğitim 2016–2022 / test 2023–2024 zamansal bölümleme var.
8. ✅ **Dakika eşiği.** En az 10 maç ve 90 dakika filtresi var. 🟡 Ek öneri: per-40 değerlerde ampirik Bayes küçültme.
9. ⚠️ **Kesintili sezonlar.** 2019-20 COVID kesintisi tezde not edilmiş. 2020-21 seyircisiz sezon (ev sahibi avantajı) ve 2021-22 Rus kulüplerinin çekilmesi için duyarlılık analizi eklenmeli.
10. ⚠️ **H4 (Bayesgil güncelleme) yalnızca sentetik seri üzerinde pilot.** Makale B'de gerçek play-by-play üzerinde geriye dönük sınanmadan ana iddia yapılmamalı.
11. 🟠 **"Transfer yatırımı" çerçevesi.** Maliyet/maaş verisi yok; giriş cümlesi motivasyon olarak kalabilir ama bulgu iddiası olmamalı.

## 🟡 Minor
12. Ders kitabı atıfları (Hastie, Géron, McKinney) dergi makalesinde birincil metodolojik kaynaklarla desteklenmeli.
13. EuroLeague'de doğrudan önceki çalışma var: [@grassetti2020extended] (2018/19, Bayesgil RAPM, sezon içi güncelleme). "Avrupa Ligi'nde bütünleşik çalışma azdır" iddiası bu çalışmaya atıfla daraltılmalı.
14. ILP + arketip sinerjisi ile kadro kurma: [@muniz2022sports] (JORS) — en yakın yöneylem çalışması; fark (beşli/segment düzeyi vs. kadro düzeyi) açıkça yazılmalı.

## Tez metni ile EuroLeague API replikasyonu arasında bulunan yeni sorular (2026-11-04)
16. ✅ **Çözüldü (2026-11-09):** Tezin gerçek kodu (Drive: ek_kod_1–2) ile kümeler birebir üretildi (`manuscript/analysis/thesis_archetypes.py`). Fark: USG maç başına, 0/0 oranlar ortalamayla dolduruluyor, toplulaştırma oyuncu adını da içeriyor — basılı tez metni ve EK-2.5 bunları farklı anlatıyor; makalede gerçek kod esas alınmalı. Eski not: **Kümeler ekteki kodla yeniden üretilemiyor.** Aynı 2.014 oyuncu-sezon ve EK-2.5'teki 9 değişkenle K = 7 silhouette 0,113 (tez 0,089), K = 6'da 0,132 (tez 0,115); küme boyutları farklı. **Soru:** Kümelemede ek bir ön işleme (ör. aykırı değer kırpma, farklı USG tanımı — Tablo 3 notunda USG "maç başına", kodda "40 dakikaya") kullanıldı mı?
17. ✅ **Doğrulandı:** gerçek kod (ek_kod_5) maç-takım gözlemi üretiyor (5.289). Bu bir dizilim birimi değil; makalede birim yeniden tanımlanmalı. Eski not: **"5.292 kadro dizilimi-maç gözlemi" = 2 × 2.646.** Bu, takım başına maç başına tam olarak bir dizilim demek; dizilim-maç tanımı (ör. yalnızca ilk beşler mi, en çok süre alan beşli mi?) netleşmeli.
18. ✅ **Doğrulandı:** gerçek kod (ek_kod_5) başlangıç beşlilerini kutu skorundan alıyor; yalnızca tezin ekindeki basılı kod hatalı. Eki gerçek kodla değiştir. Eski not: **EK-2.7'deki kod başlangıç beşlilerini eklemiyor** (BP olayı oyuncu içermez; ilk beşler yalnızca kutu skorundaki IsStarter alanında). Tezdeki 67.001 segment sayısı bu kodun ürettiğinden (60.592) fazla, düzeltilmiş motorun ürettiğinden (80.460) az; gerçekte çalışan kod ekten farklı olmalı. Ek, çalışan kodla değiştirilmeli.
19. 🟠 **EK-2.7'de `pts_diff=("pts_a","sum")`** yalnızca atılan sayıyı topluyor, skor farkını değil (pts_a − pts_b olmalı). Tezdeki analizde hangisinin kullanıldığı doğrulanmalı.
20. 🟠 **NRTG tanımı tutarsız:** kısaltmalar listesinde "100 hücum başına", kodda 40 dakika başına (NRTG40). Ayrıca ağırlıksız ortalama kısa dizilimlerde ciddi negatif yanlılık üretiyor (rapordaki ağırlıksız vs dakika ağırlıklı ortalama).

21. 🆕 **Arketipler v2** (`manuscript/analysis/archetypes_v2.py`, literatür: `literature/archetypes_literature.md`): rol değişkenleri + sezon içi z; yalnızca GMM K = 4 kararlı (ortalama Jaccard ≈ 0,77; Ward hiçbir K'da > 0,55 değil). Karar: Makale A'da v2 rolleri mi, tez arketipleri mi kullanılacak? (Öneri: v2; tez arketipleri duyarlılık analizi.) Şut profiliyle iki düzeyli yapı: 4 ana rol (doğrulayıcı) → 6 alt rol (keşifsel; `archetypes_hier.py`).
22. 🔴 **VAL40 rol yanlılığı → ILP.** Rol, VAL40 varyansının ~%24'ünü, On−Off etkisinin ~%1'ini açıklıyor (`role_value_summary.py`). VAL40'ı maksimize eden ILP yapısal olarak uzun oyuncuları seçer. Makale B'de amaç fonksiyonu rol içi z-VAL40 veya etki tabanlı değerle (L-RAPM vb.) yeniden kurulmalı; ham VAL40 duyarlılık analizi olarak kalabilir.
23. 🆕 **Nihai rol çözümü adayı: 5 rol** (`archetypes_v2.py --features full`; ileri istatistik + şut profili + boy + asist ağı). K = 5 kararlılığı K = 4 ile eşit (≈ 0,71), dönemler arası uyumu daha yüksek. Karar: ana analiz K = 5, duyarlılık K = 4 (öneri).

## Dizilim modeli sonuçları (2026-11-11; `manuscript/analysis/lineup_model.py`, results.json["lineup_model_K5" / "_K4"])
24. 🔴 **Rol bileşimi, bireysel oyuncu kalitesinin ötesinde dizilim başarısını öngörmüyor.** RAPM artığı üzerine rol sayıları + rol çifti etkileşimleri eklendiğinde 2023–2024 test R² kazancı, rol etiketleri karıştırıldığında elde edilen kazançtan farksız (K = 5 ve K = 4 için permütasyon p ≫ 0,05). Tezin H3'ü ("belirli arketip kombinasyonları daha yüksek NRTG üretir") doğru yöntemle desteklenmiyor. Sınırlılık: segment düzeyi gürültü yüksek; küçük etkiler dışlanamaz, yalnızca ikili etkileşimler sınandı.
25. ✅ **Oyuncu değeri için RAPM, VAL40'tan üstün.** Geleceğe dönük sınamada (eğitim 2016–2022 → test 2023–2024) RAPM'in açıkladığı varyans VAL40 toplamının yaklaşık 8 katı. RAPM rolden bağımsız (rol, RAPM varyansının < %1'ini; VAL40'ın ise ~%25–33'ünü açıklıyor); RAPM–VAL40 korelasyonu ≈ 0,27. → ILP amaç fonksiyonu RAPM ile kurulmalı (#22'nin çözümü). Mutlak R² değerleri segment düzeyinde beklendiği gibi çok küçük (< %1); raporlamada göreli karşılaştırma ve belirsizlik verilmeli.
26. 🧭 **Makale kurgusu için sonuç:** "arketip kombinasyonu kazandırır" yerine savunulabilir üç bulgu: (i) açık veriden yeniden üretilebilir, kararlılığı sınanmış 5 işlevsel rol; (ii) kutu skoru bileşik endeksinin (VAL40/PIR) rol yanlılığı; (iii) rol bileşiminin bireysel kalite kontrol edildiğinde ek bilgi taşımadığına dair sıfır bulgusu. Dört faktör ayrıştırması henüz yapılmadı.

## ILP'nin örneklem dışı sınaması (2026-11-11; `manuscript/analysis/ilp_validation.py`, results.json["ilp_validation"])
Tasarım: her sezon ikiye bölünür; oyuncu değerleri yalnızca kesim öncesi bilgiyle hesaplanır, değerlendirme ikinci yarının gerçek segmentlerinde yapılır (156 takım-sezon; takım-sezon kümeli bootstrap).
27. ✅ **Amaç fonksiyonu olarak RAPM geçerli, VAL40 değil.** Dizilimin toplam değeri 1 SS arttığında ikinci yarıdaki net sayı farkındaki artış: RAPM için güven aralığı sıfırı dışlıyor; sezon içi VAL40 (tezdeki ölçüt) için dışlamıyor ve nokta tahmini "ilk yarıda oynanan dakika" tabanının da altında. Not: ölçütlerin kapsamı farklı (VAL40 az süre alan oyuncularda tanımsız), karşılaştırma aynı segment kümesinde değil.
28. 🔴 **ILP'nin seçtiği beşli, antrenörün en çok oynattığı beşliden daha iyi değil.** ILP beşlisinden ≥ 4 oyuncu içeren dizilimler takımın diğer dizilimlerinden (rakibe göre düzeltilmiş) daha iyi; ancak aynı fark "en çok süre alan beş oyuncu" tabanında da var ve güven aralıkları örtüşüyor. VAL40 ile RAPM tabanlı seçimler arasında da anlamlı fark yok; rol kısıtları (tezdeki ≥ 1 Boyalı Alan Koruyucusu, dengeli kadro) sonucu sistematik olarak değiştirmiyor. → ILP "antrenör kararını iyileştirir" iddiası bu veriyle desteklenmiyor; savunulabilir iddia "ILP, antrenörlerin fiilî tercihleriyle tutarlı ve örneklem dışında ortalamanın üzerinde beşlileri tanımlar".
29. 🧭 **Makale B için öneri:** katkıyı "optimal beşli" yerine "oyuncu değeri ölçütünün örneklem dışı geçerliği" üzerine kur (#25, #27); ILP'yi karar desteği iddiasıyla değil, ölçütleri karşılaştıran bir araç olarak sun; antrenör tabanını (dakika) açıkça raporla.

## Makale A taslağı (2026-11-11; `manuscript/index.qmd` + `sections/`)
30. 📝 İngilizce IMRaD taslağı yazıldı; tüm sayılar `results.json`'dan okunuyor, atıflar `references.bib`'de. Yeniden üretim: `make data && make paper-a && make render`.
31. ⚠️ **CLAUDE.md kural 4 karşılanmadı:** Tartışma'daki literatür karşılaştırmaları `sspe-ask` (paper-qa) çıktısına değil, Consensus'tan gelen özetlere dayanıyor (bu ortamda ANTHROPIC_API_KEY yok). Gönderimden önce her karşılaştırma tam metinden doğrulanmalı — özellikle [@chen2023modeling], [@wei2025enhancing], [@kalman2020lineup] için "bireysel kalite kontrol edilmemiş" ifadesi.
32. ❓ Yazar listesi, kurum, etik beyan, hedef dergi ve "önceki çalışma" (tez) atfının nasıl verileceği danışmanla kararlaştırılacak. Formül testi duyarlılık analizinin tez arketipleriyle (`archetype_formulas.py --arketip-dosyasi`) yapıldığı Yöntem'de açıkça belirtilmeli.
33. ✅ (done 2026-11-18: `manuscript_b/`) ⏭️ Makale B (VAL40 rol yanlılığı, RAPM, ILP'nin antrenör tabanıyla karşılaştırması) henüz yazılmadı; analizleri hazır (#22, #25, #27–29).

## Revision round 1 and final drafts (2026-11-18)
34. ✅ **Final role solution:** `roles_final.py` — GMM (tied covariance, BIC + player-level bootstrap Jaccard), K = 5 (mean Jaccard ≈ 0.84; all roles ≥ 0.70; wing is the weakest). K = 4 is the sensitivity analysis. Height was dropped because it was imputed from position, which made the role–position result circular. Supersedes #21 and #23.
35. 🔄 **#24 reversed (honestly reported):** after penalty tuning and the final roles, role composition does add a small but significant gain beyond RAPM (K5 permutation p ≈ 0.04; K4 and thesis archetypes p ≈ 0.01). The decomposition shows this comes **from role counts (main effects)**, not from role pairs (synergy): the CI for the pair increment includes 0, and power is ≥ 0.8. The thesis H3 claim ("some combinations are synergistic") is still not supported.
36. ✅ **Paper B:** PIR's role dependence remains with RAPM held constant (partial η² ≈ 0.33), with PIR-free roles, and after reliability correction. ILP beats the coach's most-used five under no variant (all paired-difference CIs include 0); CI width is about ±4–5 points, so this is "no evidence", not "equivalence".
37. ❓ **The thesis as a citation:** neither paper cites the thesis with `[@...]` yet (it is only mentioned in the text). Add a bib entry once the YÖK Tez Merkezi number or DOI is available (`sspe-doi`, or add it manually from the YÖK record — CLAUDE.md rule 1 must not be broken).
38. ❓ **Front matter:** authors and order, ORCID, institution, funding, conflict of interest, CRediT. Will the advisor be a co-author?
39. ❓ **Target journals (proposal):** A → *Journal of Sports Sciences* / *International Journal of Sports Science & Coaching* / *JQAS*; B → *JQAS* / *European Journal of Sport Science* / *IJPAS*. Pick one per paper and apply `make journal J=...`.
40. ❓ **Synergy data:** the BSL coach's Synergy Excel file is not in either paper or in the repo. It can only be used as external validation (a role ↔ play-type match) once written permission comes from Synergy.
41. ❓ **Data/code archive:** take a Zenodo DOI for the GitHub release and add it to the "Data availability" sentence.
42. ⚠️ **#31 still open:** `sspe-ask` (paper-qa) could not be run; the comparisons were checked manually against full text (`literature/answers/20261118-...md`). Wei 2025 was checked from the abstract only; get the full text before submission.

## Revision round 2 (2026-11-18)
43. 🔄 **#34 updated: the main solution is 4 roles.** With a single bootstrap run at B = 500, the decision rule picks K = 4 (Jaccard 0.889 vs 0.848; the difference exceeds the 0.02 threshold and the Monte Carlo error). K = 5 is reported as a finer alternative. The earlier B = 100 run had picked 5 roles; this is stated openly in the Limitations.
44. 🔄 **#35 reversed: the role-composition gain is leakage.** When test-season roles are taken from the training period, the gain disappears (K4 counts p ≈ 0.36; K5 p ≈ 0.18). The earlier p ≈ 0.04 result came from test-season role labels standing in for new players' quality. The earlier power analysis (≥ 0.8) was invalid; the corrected power is ≤ 0.16 (K4) / ≤ 0.32 (K5). The "no synergy" claim was withdrawn; the result is "inconclusive".
45. ✅ **Paper B:** the ILP–coach comparison is now direct (within the same team-season, overlapping segments excluded). Differences range from −3.6 to +1.5 and all CIs include 0. Constraint roles come from the previous season (34% of candidates are new to the league and use the current season's role).
46. ✅ A "Prior dissemination" statement was added to both papers (thesis + companion paper). The thesis bib entry is still waiting on #37.

## Revision round 3 (2026-11-18): remaining author decisions
47. ❓ **Smallest worthwhile effect (SWC):** Both reviewers want an equivalence bound defined in advance (e.g. ±2 points per 100 possessions in lineup net rating). Is there a value based on coaching experience?
48. ❓ **A hand-written `@phdthesis` entry from the YÖK record:** Is an exception to CLAUDE.md rule 1 (cite only via sspe-doi) acceptable? Proposal: allow a manual bib entry only for sources without a DOI and with an official record, and log the record number in `literature/answers/`.
49. 🔬 **Tez kümeleri:** Tezin 7 kümesi, yeni oyuncular rolsüz bırakıldığında küçük ama anlamlı kazanç veriyor (p ≈ 0,002). Kutu skoru üretimine dayalı kümeler oyuncu kalitesini taşıyor olabilir → ayrı bir kısa not/analiz için aday.
50. ⏭️ Minor items still open: English STROBE supplement and flow diagram, uncertainty in the Paper B Fig. 1, a common-sample R² for out-of-time prediction, game-state (score/quarter) adjustment.

## Round 4 (2026-11-25): remaining items
51. ✅ Fixed: A R4-C1/C3/C4 (leakage and trend wording reined in to match the CIs; the league 3PAr trend CI just includes 0; 7 citation uses corrected), R4-C2 hedged (training/test coding mismatch; permutation is the primary comparison). B C1–C3, N3, N4 and the citation wording; role adjustment cuts the conditional partial η² from 0.27 to 0.01 (`role_adjusted_checks.py`). Bib: the foteinakis author field, `&amp;`, and the grassetti2026 and ghimire2020 metadata fixed.
52. ⏭️ Analyst items still open (major, but none changes a finding): rerun the leakage checks with matched coding; within-role vs composition decomposition of the trends; a season sensitivity check without 2019–21; a classification-noise benchmark for persistence; Holm adjustment; game-state adjustment in the ILP–coach comparison; a common-sample out-of-time R²; first-stage F for the 2SLS; an English STROBE checklist and flow diagram; Unicode minus signs.
53. ❓ Author-dependent (unchanged): thesis YÖK record (#37/#48), front matter (#38), SWC (#47), archive DOI (#41), target journal (#39), full-text checks of ghimire2020 and senatore2022, and the AI model version and dates.

## Author decision (2026-12-07): role variables now include efficiency, PIR40/VAL40 and height
54. ✅ Done: main roles refitted with TS%, PIR40, VAL40 and height added. The decision rule now selects 5 roles (Jaccard .877 vs .854): ball handler, off-ball guard (new), wing/forward, interior big, rim protector; 4 roles reported as alternative. Both papers (EN+TR) were rewritten from results.json.
55. ⚠️ Consequences reported in the text: (a) roles now partly encode player quality; even so the lineup composition gain is not robust (total permutation p ≈ .22; counts p ≈ .05; all three leakage checks p > .05); (b) the power simulation's false-positive rate at δ = 0 is about 12% (liberal bootstrap interval) and is now stated as a limitation; (c) Paper B circularity (PIR40 inside the role definition) is handled by RAPM-conditional partial η² with roles fitted without the performance variables (≈ .33, unchanged) and without any PIR component.
56. ❓ For the author: decide whether the "off-ball guard" label suits you (alternatives: "secondary guard", "combo guard"); report the earlier 4-role style-only solution in the supplement or drop it?
