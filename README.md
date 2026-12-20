# GSM8K'da sentetik veri üretim yöntemlerinin karşılaştırılması

Kolektif Öğrenme 2026/1 dersi projesi (Konu 8).

Eğitim kümesindeki sorulardan 1'li, 2'li ve 3'lü gruplarla yeni matematik soruları üretildi. Bu soruların `gemma-2-2b` modelinin GSM8K başarısına etkisi, yalnızca orijinal veriyle ve daha uzun eğitimle karşılaştırıldı.

## Sonuçlar

Doğruluk (%), üç seed'in (42, 43, 44) ortalaması. Parantez içinde en düşük ve en yüksek seed sonucu var.

| Deney | Eğitim verisi | Epoch | Doğrulama | Test | Testte D1'e göre |
|---|---|---|---|---|---|
| D0 | Eğitimsiz, 5-shot (tek ölçüm) | – | – | 25,6 | |
| D1 | 3.000 orijinal | 3 | 41,7 | 41,9 (40,4-43,0) |  |
| D2 | 3.000 orijinal | 6 | 37,7 | 39,0 (38,2-40,0) | −2,9 |
| D3 | 3.000 orijinal + 1.500 1'li | 3 | 44,4 | 41,9 (39,6-44,6) | 0,0 |
| D4 | 3.000 orijinal + 1.500 2'li | 3 | 43,1 | 44,8 (44,0-46,2) | +2,9 |
| D5 | 3.000 orijinal + 1.500 3'lü | 3 | 42,3 | 45,3 (43,6-47,2) | +3,4 |
| D6 | 3.000 orijinal + 4.500 (hepsi) | 3 | 46,2 | 44,6 (44,2-45,4) | +2,7 |

- Orijinal + sentetik 2'li, 3'lü ve hepsi, testte üç seed'in üçünde de D1'i geçti. Ortalama artış yaklaşık 3 puan.
- 1'li yöntem testte ortalama artış sağlamadı.
- Orijinal veriyi 6 epoch eğitmek, 3 epoch'a göre daha düşük sonuç verdi (aşırı öğrenme).
- **Sınırlılık:** Test 500 sorudan oluşuyor. D1'e göre farklar tek tek seed'lerde çoğunlukla istatistiksel olarak anlamlı değil (McNemar) ve sentetik yöntemler arasındaki farklar kesin bir sıralama için küçük.

Seed bazındaki sonuçlar: [sonuclar.csv](sonuclar.csv)

## Yöntem

**Veri:** GSM8K eğitim kümesinden 3.000 eğitim ve 500 doğrulama sorusu, test kümesinden 500 test sorusu seçildi. Sentetik sorular yalnızca 3.000 eğitim sorusundan üretildi.

**Sentetik üretim** (`Qwen2.5-14B-Instruct-AWQ`):

| Yöntem | Kaynak | Görev | Kabul oranı |
|---|---|---|---|
| 1'li | 1 soru | Mantığı koruyup senaryoyu ve sayıları değiştirme | %61 (1.818 / 3.000) |
| 2'li | Konusu benzer 2 soru | Matematiksel fikirleri tek yeni soruda birleştirme | %17 (1.561 / 9.000) |
| 3'lü | Konusu benzer 3 soru | Her sorudan bir fikir alıp tek senaryoda birleştirme | %12 (1.586 / 13.000) |

Her yöntemden 1.500 soru eğitimde kullanıldı. Filtreler: biçim, tam sayı cevap, yuvarlama, aritmetik denetimi, kullanılmayan bilgi, kopya, test ve doğrulama sorularına benzerlik, iki bağımsız çözümle cevap doğrulama ve LLM hakemi.

**Eğitim:** `google/gemma-2-2b`, LoRA (r=16, alpha=32), öğrenme oranı 2e-4, güncelleme başına 16 soru. Eğitilmiş modeller 0-shot ve greedy çözümlemeyle test edildi.

## Çalıştırma

Notebook'lar Google Colab'da (L4 GPU) sırayla çalıştırılır. Ara sonuçlar Google Drive'daki `gsm8k_proje` klasörüne kaydedilir.

| Notebook | İçerik |
|---|---|
| [01_egitimsiz_gemma2_gsm8k.ipynb](01_egitimsiz_gemma2_gsm8k.ipynb) | Veri ayrımı, eğitimsiz modelin ölçümü (D0) |
| [02_egitim_orijinal.ipynb](02_egitim_orijinal.ipynb) | Orijinal veriyle eğitim (D1, D2) |
| [03_sentetik_uretim.ipynb](03_sentetik_uretim.ipynb) | Sentetik soru üretimi ve filtreleme |
| [04_egitim_sentetik.ipynb](04_egitim_sentetik.ipynb) | Orijinal + sentetik eğitim (D3-D6), üç seed ve karşılaştırma |

`gemma-2-2b` için Hugging Face'te lisans kabul edilmeli ve token, Colab gizli anahtarlarına `HF_TOKEN` adıyla eklenmelidir.

## Sentetik veri

Filtrelerden geçen sorular [data/synthetic](data/synthetic) klasöründedir. Eğitimde her yöntemden 1.500 soru kullanıldı.

| Dosya | Yöntem | Soru sayısı |
|---|---|---|
| [1li.json](data/synthetic/1li.json) | 1'li | 1.818 |
| [2li.json](data/synthetic/2li.json) | 2'li | 1.561 |
| [3lu.json](data/synthetic/3lu.json) | 3'lü | 1.586 |

Her soruda `question`, `answer` ve üretildiği eğitim sorularının numaraları (`sources`) bulunur.
