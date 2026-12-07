# OPEN_QUESTIONS #2 — Başarılı formüllerde arketip dağılımı rastlantısal mı?

Veri: EuroLeague resmî API, E2016–E2024 (`engine/data/euroleague.py`, `engine/data/build_tables.py`).
Oyuncu-sezon örneklemi: 2014 (9 sezon) — tezle birebir aynı.
Yöntem: `manuscript/analysis/archetype_formulas.py`. Tezin formül seçim süreci (N ≥ 10, tek örneklem t, p < ,05) aynen uygulanır; ardından NRTG40 takım-sezon blokları içinde karıştırılarak süreç 1000 kez tekrarlanır.


## A. Tezin kendi arketipleriyle (birebir yeniden üretim: `thesis_archetypes.py`) — ana sonuç

| Segment modu | Dizilim-maç süresi | Dizilim-maç N | Test edilen formül | Anlamlı formül | Şansla beklenen anlamlı (perm. ort.) | p (anlamlı formül sayısı) | BH-FDR sonrası | χ² | p naif | p permütasyon | DKR payı | p (DKR) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Düzeltilmiş (başlangıç beşlileri kutu skorundan) | yok | 79,368 | 255 | 91 (2 pozitif) | 80.6 | 0.02 | 56 | 44.47 | 6e-08 | 0.001 | 0.196 | 0.027 |
| Düzeltilmiş (başlangıç beşlileri kutu skorundan) | ≥ 2 dk | 33,958 | 224 | 28 (23 pozitif) | 26.5 | 0.4046 | 4 | 8.84 | 0.18 | 0.2458 | 0.136 | 0.1548 |
| Tez EK-2.7 kodu (başlangıç beşlisi yok) | yok | 63,269 | 244 | 89 (2 pozitif) | 74.6 | 0.004 | 47 | 43.92 | 7.7e-08 | 0.001 | 0.207 | 0.005 |
| Tez EK-2.7 kodu (başlangıç beşlisi yok) | ≥ 2 dk | 25,592 | 211 | 34 (30 pozitif) | 32.0 | 0.3397 | 5 | 3.21 | 0.78 | 0.7922 | 0.112 | 0.4486 |

## B. Yaklaşık arketiplerle (tez EK-2.5 basılı kodu) — duyarlılık

| Segment modu | Dizilim-maç süresi | Dizilim-maç N | Test edilen formül | Anlamlı formül | Şansla beklenen anlamlı (perm. ort.) | p (anlamlı formül sayısı) | BH-FDR sonrası | χ² | p naif | p permütasyon | DKR payı | p (DKR) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Düzeltilmiş (başlangıç beşlileri kutu skorundan) | yok | 79,471 | 227 | 78 (0 pozitif) | 73.9 | 0.2108 | 46 | 49.34 | 6.4e-09 | 0.027 | 0.141 | 0.1708 |
| Düzeltilmiş (başlangıç beşlileri kutu skorundan) | ≥ 2 dk | 33,989 | 182 | 30 (28 pozitif) | 24.1 | 0.0689 | 2 | 7.32 | 0.29 | 0.4855 | 0.047 | 0.8432 |
| Tez EK-2.7 kodu (başlangıç beşlisi yok) | yok | 63,358 | 213 | 68 (1 pozitif) | 68.2 | 0.5524 | 43 | 35.75 | 3.1e-06 | 0.037 | 0.159 | 0.007 |
| Tez EK-2.7 kodu (başlangıç beşlisi yok) | ≥ 2 dk | 25,620 | 158 | 30 (30 pozitif) | 28.4 | 0.3746 | 6 | 6.55 | 0.36 | 0.3516 | 0.06 | 0.7123 |

## Okuma
- **Anlamlı formül sayısı, kısa dizilim yanlılığı giderildiğinde (≥ 2 dk) şansla beklenenin üzerinde değil** (permütasyon p sütunu). Filtresiz varyantta fazlalık var, ancak o formüllerin neredeyse tamamı negatif.
- **Naif χ² ile permütasyon p'si arasındaki fark**, tezdeki χ² testinin bağımsızlık varsayımını (aynı formüldeki 5 gözlem, formül seçimi, çoklu test) ihlal ettiğini sayısal olarak gösterir.
- **Süre filtresi kritik.** Filtre yokken anlamlı formüllerin neredeyse tamamı negatif: kısa dizilimler kötü gittiği için oyundan alınır (ağırlıksız NRTG40 ort. -10.09, dakika ağırlıklı 0.55). ≥ 2 dk filtresiyle bu yapay etki kalkar ve arketip bileşimi şanstan ayrışmaz.
- **Filtresiz varyantta BH-FDR'den çok formülün geçmesi gerçek etki değildir:** ağırlıksız NRTG40'ın genel ortalaması sıfırdan uzak olduğu için H0: μ = 0 yanlış referanstır; permütasyon altında da benzer sayıda "anlamlı" formül çıkar.
- **DKR aşırı temsili (tablo A):** filtresiz varyantta permütasyon altında da anlamlı, ancak anlamlı formüllerin neredeyse tamamı NEGATİF. Yani DKR, başarılı değil kısa süre sahada kalıp kaybeden dizilimlerde fazla. ≥ 2 dk filtresiyle (anlamlı formüllerin çoğu pozitif) arketip bileşimi şanstan ayrışmıyor. Tezdeki "başarılı formüllerde DKR aşırı temsili" bulgusu bu veriyle desteklenmiyor.

## Kümelerin yeniden üretimi
Tezin gerçek kodu (EK KOD 1–2) ile tez arketipleri birebir üretildi (K1–K7 = 456, 74, 237, 192, 514, 196, 345; silhouette 0,089). Basılı EK-2.5 kodu ise farklı bir çözüm veriyor (silhouette 0.113, boyutlar {'OK': 277, 'ÇYF': 236, 'BAS': 261, 'YHS': 536, 'KŞ': 446, 'SDAK': 29, 'DKR': 229}): USG tanımı (maç başına / 40 dk), 0/0 oranların doldurulması (ortalama / 0) ve satır sırası gibi küçük farklar küme yapısını değiştiriyor. Bu, Ward K = 7 çözümünün kararsızlığının bir başka göstergesi (bkz. `archetypes_v2.py` bootstrap Jaccard).
