# Reklam Bütçesi Optimizasyonu ve Satış Tahmini (Mini MMM)

TV, Radyo ve Gazete reklam harcamalarının satışlar (`Sales`) üzerindeki etkisini ölçmek, hangi kanalın daha verimli olduğunu istatistiksel olarak kanıtlamak ve **sinerji (`TV × Radio`)** etkisiyle tahmin hatasını yarı yarıya düşürmek için geliştirilmiş uçtan uca regresyon projesidir.

---

## 1. İş Problemi ve Hedef

- **Soru:** TV, Radyo ve Gazeteye ayrı ayrı ne kadar yatırım yaparsam satışlarım ne kadar artar? Hangi reklam kanalı daha başarılı?
- **Problem Türü:** Gözetimli Öğrenme — Regresyon (`y = df["Sales"]`)
- **Başarı Metrikleri:** `R²`, `RMSE`, `MAE` (5-Fold Cross-Validation + Test Seti)

---

## 2. Veri Seti Röntgeni (`advertising.csv`)

- **Boyut:** `200` satır × `4` sütun (tümü `float64`)
- **Eksik / Tekrar:** `0` eksik · `0` tekrar
- **Aykırı Değer (IQR 1.5×):** Yalnızca `Newspaper` sütununda `2` kayıt (`100.9` ve `114.0`); `TV`, `Radio` ve `Sales` içinde aykırı değer yok.
- **Hedef (`Sales`):** Min `1.60` · Ortalama `14.02` · Maks. `27.00` · Std `5.22`

### Korelasyon Bulguları

| İlişki | Korelasyon ($r$) | Yorum |
|---|:---:|---|
| `TV` ↔ `Sales` | **0,782** | En güçlü tekil ilişki (grafikte huni / heteroskedastisite etkisi var). |
| `Radio` ↔ `Sales` | **0,576** | Orta-güçlü pozitif ilişki. |
| `Newspaper` ↔ `Sales` | **0,228** | Zayıf ilişki — **`Radio` ile de korelasyonlu (`r = 0,354`)**. |
| `TV × Radio` ↔ `Sales` | **0,964** | **Çok güçlü sinerji (etkileşim) etkisi!** |

---

## 3. Uygulanan Aşamalar ve Bulgular

### Aşama 1 — İstatistiksel Anlamlılık Testi (`statsmodels` OLS)
Tüm veri üzerinde kurulan çoklu doğrusal regresyon (`R² = 0,8972`, `Adj R² = 0,8956`):

| Değişken | Ham Katsayı (1 birim etkisi) | Standart Katsayı (1 SD) | $t$-skoru | $p$-value | Yorum |
|---|:---:|:---:|:---:|:---:|---|
| `const` | `2,9389` | — | `9,422` | `< 0,0001` | Temel satış düzeyi |
| **`TV`** | **`+0,0458`** | **`0,7531`** | `32,809` | `< 0,0001` | İstatistiksel olarak çok anlamlı |
| **`Radio`** | **`+0,1885`** | **`0,5365`** | `21,893` | `< 0,0001` | **Birim başına TV'den ~4,1 kat daha verimli** |
| **`Newspaper`** | **`-0,0010`** | **`-0,0043`** | `-0,177` | **`0,8599`** | **İstatistiksel olarak anlamsız!** |

> **Temel Çıkarım:** `Newspaper` tek başına satışla `+0,228` ilişkili görünse de **`Radio` kontrol edildiğinde** (`r = 0,354`) katkısı sıfıra düşer (`p = 0,8599`). +100 birim ek yatırım senaryosunda **TV ~+4,58**, **Radio ~+18,85** satış artışı üretirken **Newspaper güvenilir bir artış sağlamaz (~0)**.

### Aşama 2 — Özellik Mühendisliği (`TV × Radio`) ve 5-Fold Cross-Validation

| Model | CV `R²` | CV `RMSE` | CV `MAE` | Karar |
|---|:---:|:---:|:---:|---|
| 1. Baseline (`TV + Radio + Newspaper`) | `0,8792` | `1,693` | `1,291` | Başlangıç |
| 2. Sadeleştirilmiş (`TV + Radio`) | `0,8800` | `1,686` | `1,284` | `Newspaper`'ı elemek hatayı düşürdü |
| **3. Sinerji (`TV + Radio + TV*Radio`)** | **`0,9610`** | **`0,952`** | **`0,682`** | **En iyi model (RMSE ~%44 düştü)** |

**Sinerji Denklemi (Tüm Veri):**
$$\text{Sales} = 6,75 + 0,0191 \cdot \text{TV} + 0,0289 \cdot \text{Radio} + 0,00109 \cdot (\text{TV} \times \text{Radio})$$

> Bütçeyi tek kanala yığmak yerine **TV ve Radyo'yu birlikte kullanmak** ekstra bir sinerji çarpanı üretir.

### Aşama 3 — Final Test Seti Karşılaştırması (`test_size=0.2, random_state=42`)

| Model | Test `R²` | Test `RMSE` |
|---|:---:|:---:|
| Baseline (`TV + Radio + Newspaper`) | `0,8994` | `1,782` |
| **Sinerji (`TV + Radio + TV*Radio`)** | **`0,9743`** | **`0,902`** |

Test setinde **`RMSE` neredeyse yarı yarıya düşürülmüştür (~%49,4 azalma)** ve *Actual vs Predicted* line chart üzerinde tahmin çizgisi gerçek satış eğrisini neredeyse birebir takip etmektedir.

---

## 4. Hata Analizi ve Model Sınırları (Residual Check)

Sinerji modelinin en büyük 3 hatası:

| Satır | `TV` | `Radio` | Gerçek `Sales` | Tahmin | Hata (`resid`) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **130** | `0,7` | `39,6` | `1,6` | `7,94` | `-6,34` |
| **155** | `4,1` | `11,6` | `3,2` | `7,21` | `-4,01` |
| **78** | `5,4` | `29,9` | `5,3` | `7,89` | `-2,59` |

**Sınır Koşulu:** Model **`TV ≈ 0`** bölgesinde aşırı iyimser tahmin üretmektedir; Radyo harcaması tek başına yüksek olsa bile TV desteği olmadan satışlar sabit terimin (`6,75`) çok altına düşer.

---

## 5. Kullanılan Teknolojiler ve Çalıştırma

- **Python 3** · `pandas` · `numpy` · `scikit-learn` · `statsmodels` · `matplotlib` · `seaborn`

```bash
pip install pandas numpy scikit-learn statsmodels matplotlib seaborn jupyter
```

`advertising.csv` dosyasını proje klasörüne ekleyip Jupyter Notebook hücrelerini sırasıyla çalıştırarak tüm EDA grafiklerini, OLS testini, 5-Fold CV karşılaştırmasını ve final *Actual vs Predicted* çizgi grafiğini yeniden üretebilirsiniz.
