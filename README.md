# Üniversite Öğrencilerinde Okul Terki Riskinin Erken Tahmini

**Soru:** Okulu bırakacak öğrenciyi ne kadar erken fark edebiliriz?

Aynı öğrenciler üç ayrı anda tahmin edildi: kayıt anında, birinci dönem sonunda ve ikinci dönem sonunda. Her aşamada yalnızca o ana kadar bilinen bilgiler kullanıldı.

![Tahmin zamanına göre test başarısı](grafikler/03_test_asama.png)

## Sonuçlar

Modelin daha önce görmediği 726 öğrencide, rastgele orman:

| Tahmin zamanı | Macro-F1 | %95 güven aralığı | Yakalanan terk |
|---|---|---|---|
| Kayıt anı | 0,733 | 0,701 – 0,765 | %72,2 |
| 1. dönem sonu | **0,886** | 0,862 – 0,908 | %83,5 |
| 2. dönem sonu | 0,915 | 0,895 – 0,936 | %87,0 |

- Herkese "mezun olur" diyen basit referansın Macro-F1 değeri 0,378'dir.
- En büyük kazanç birinci dönemin sonunda gelir (+0,153). İkinci dönemi beklemek 0,029 ekler.
- Yalnızca birinci dönemde ders geçmiş öğrencilerde değer 0,849'a düşer. Gerçek kullanım için daha temkinli gösterge budur.
- Lojistik regresyon rastgele ormana çok yakındır; belirgin bir üstünlük iddiası yoktur.
- İkinci dönem notu ortalama 0,706 puan hatayla tahmin edildi (0–20 ölçeği). Birinci dönem notunu tekrar etmenin hatası 0,784'tür.

![Karışıklık matrisleri](grafikler/03_karisiklik_matrisi.png)

![Birinci dönemde geçilen derslere göre terk](grafikler/01_terk_d1_basari.png)

## Veri

Portekiz'deki Portalegre Politeknik Enstitüsünden 4.424 gerçek ve kimliksizleştirilmiş öğrenci kaydı.

- Düzenlenmiş sürüm: [Kaggle veri seti](https://www.kaggle.com/datasets/nehirkaya/okul-terki-erken-uyar-renci-veri-seti)
- Asıl kaynak: Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). *Predict Students' Dropout and Academic Success*. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
- Lisans: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Bu depodaki veri orijinalden uyarlanmıştır; değişiklikler `veri/DATA_CARD.md` dosyasındadır.

## Klasörler

| Klasör | İçerik |
|---|---|
| `kodlar` | Çıktılarıyla birlikte beş Kaggle defteri |
| `veri` | Analiz tablosu, sütun sözlüğü, eğitim-test ayrımı, veri kartı |
| `tablolar` | Sonuç tabloları (addaki numara, üreten defterdir) |
| `grafikler` | Şekiller |
| `raporlar` | Her ana bulgunun kaynağını gösteren dizin |

## Çalıştırma

Defterler Kaggle'da sırayla çalıştırılır. Her deftere öncekilerin çıktısı girdi olarak eklenir.

1. `00_Veri_Hazirlama.ipynb` (girdi: UCI'den indirilen `data.csv`)
2. `01_Kontrol_EDA.ipynb`
3. `02_Analiz.ipynb`
4. `03_Degerlendirme.ipynb`
5. `04_Paketleme.ipynb`

Python 3.13.18 kullanıldı. Paketler: `pip install -r requirements.txt`. Rastgelelik tohumu 42'dir.

## Sınırlılıklar

- Veri tek kurumdan gelir, başka kurumlara doğrudan genellenemez.
- Terk tarihi bilinmez. Bazı öğrenciler tahmin anında zaten ayrılmış olabilir.
- Hâlâ devam eden 794 öğrenci, sonuçları belli olmadığı için sınıflandırmaya alınmadı.
- Bulgular ilişki gösterir, neden-sonuç göstermez.
- Gruplar arasında başarı farkı vardır. Model öğrenciler hakkında otomatik karar vermek için kullanılmamalıdır.

Aynı kurumun verisiyle benzer bir aşamalı çalışma: [Martins vd. (2023)](https://doi.org/10.3390/app13084702).

---

**Nehir Kaya** · Selçuk Üniversitesi, Aktüerya Bilimleri · Veri Madenciliği dersi projesi

Analiz kodları ve metinler, yapay zekâ aracı (Claude, Anthropic) desteğiyle hazırlanmıştır.
