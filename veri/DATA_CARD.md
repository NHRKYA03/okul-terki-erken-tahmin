# Veri kartı: Okul terkinin erken tahmini için aşamalı öğrenci tablosu

**Sürüm:** 1.0  **Nitelik:** Gerçek, kimliksizleştirilmiş veri (sentetik değil)

**Hazırlayan:** Nehir Kaya, Selçuk Üniversitesi Aktüerya Bilimleri

## Amaç
Okul terki riskinin kayıt anında, birinci dönem sonunda ve ikinci dönem sonunda ne kadar öngörülebildiğini karşılaştırmak.

## Kapsam
- Bir satır bir öğrencidir. Toplam 4424 öğrenci, 17 bölüm.
- Kurum: Portalegre Politeknik Enstitüsü, Portekiz.
- Sonuç: Terk 1421, Devam 794, Mezun 2209.

## Bu sürümde yapılanlar
- Sütun adları Türkçeleştirildi, bir sütun adındaki gizli sekme karakteri temizlendi.
- Her sütuna bilginin oluştuğu aşama eklendi (`sutun_sozlugu.csv`).
- Dört sütun türetildi: ogrenci_id, sonuc_belli, d1_not_var, d2_not_var.
- Tabakalı eğitim-test ayrımı ve 5 doğrulama katı ayrı dosyada verildi (`ayrim.csv`, tohum 42).
- Satır silinmedi, değer doldurulmadı.

## Sınırlılıklar
- Veri tek kurumdan gelir. Türkiye'ye veya başka kurumlara doğrudan genellenemez.
- Kaynağı hazırlayanlar aykırı ve eksik kayıtları önceden işlemiştir. Bu işlemin örneklemi nasıl değiştirdiği bilinmez.
- Boş hücre yoktur, ancak anne eğitimi 130 ve baba eğitimi 112 kayıtta "bilinmiyor" kodludur.
- Dönem notunun 0 olması gerçek sıfır not değil, geçilen ders olmadığı anlamına gelir.
- Terkin gerçekleştiği tarih verilmemiştir. Bazı öğrenciler dönem sonundan önce ayrılmış olabilir, bu durum geç aşamadaki başarıyı olduğundan yüksek gösterebilir.
- Borç ve harç bilgisinin ölçüm tarihi açık değildir. Ana modellerde kullanılmaz.
- Kayıt yılı bu dosyada yoktur. Zamana göre eğitim-test ayrımı yapılamaz.
- Uyruk, cinsiyet ve aile bilgileri hassastır. Sonuçlar öğrenciler hakkında otomatik karar vermek için kullanılmamalıdır.

## Lisans ve atıf
CC BY 4.0. Kaynak: Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). Predict Students' Dropout and Academic Success [Veri seti]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89
Bu sürüm orijinalden uyarlanmıştır; değişiklikler yukarıda yazılıdır.
