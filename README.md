# Customer Lifetime Value (CLV)

Segmentasi customer retail berbasis **RFM** (Recency, Frequency, Monetary) dan **Customer Lifetime Value** pada dataset *Sample - Superstore*, untuk menjawab: customer mana yang paling bernilai, siapa yang berisiko berhenti membeli, dan ke mana sumber daya pemasaran sebaiknya diarahkan.

## Temuan Utama

| Indikator | Nilai |
|---|---|
| Total Sales | USD 2.296.919 |
| Total Profit | USD 286.409 (margin 12,5%) |
| Customer / Order | 793 / 5.009 |

- **Platinum + Gold (24% customer)** menghasilkan sekitar 88% profit historis.
- **155 customer (19,5%) tidak menguntungkan.** Rata-rata diskon mereka 22,9%, dibandingkan 10,7% pada tier Platinum.
- **Diskon di atas 20% merugikan:** margin -15,3% pada diskon 21-40% dan -77,4% pada diskon di atas 40%.
- **RFM dan CLV tidak identik:** 22 dari 167 *Champions* ternyata *Unprofitable*.
- **Can't Lose Them** (80 customer) memiliki rata-rata CLV prediktif tertinggi, tetapi rata-rata sudah 205 hari tidak membeli.

![Segmen RFM](images/rfm_segments.png)
![Tier CLV](images/clv_tiers.png)
![RFM x CLV](images/rfm_x_clv.png)

## Dataset

*Sample - Superstore*: data contoh transaksi retail di Amerika Serikat, 9.994 baris x 21 kolom, periode 3 Januari 2014 - 30 Desember 2017. Satu baris duplikat dihapus saat cleaning.

## Alur Analisis

1. Data profiling dan cleaning
2. Exploratory Data Analysis (tren, musiman, kategori, wilayah, diskon, retensi)
3. Segmentasi RFM (skor kuantil 1-5, 9 segmen)
4. Segmentasi CLV (historis dan prediktif, 5 tier)
5. Gabungan RFM x CLV

## Metode CLV

- **CLV Historis** = total profit customer selama 2014-2017
- **CLV Prediktif** = AOV x Profit Margin x Frekuensi Order per Tahun x Lifespan
- **Lifespan** = 1 / churn tahunan (sekitar 4,98 tahun, maksimum 5)

| Tier | Kriteria (persentil CLV prediktif positif) |
|---|---|
| Platinum | 10% teratas |
| Gold | persentil 70-90 |
| Silver | persentil 40-70 |
| Bronze | di bawah persentil 40 |
| Unprofitable | CLV <= 0 |

## Rekomendasi Bisnis

- Batasi diskon di sekitar 20% dan wajibkan persetujuan untuk diskon lebih tinggi.
- Prioritaskan reaktivasi personal untuk segmen *Can't Lose Them*.
- Jaga customer Platinum dengan layanan dan benefit non-diskon.
- Tinjau harga dan diskon pada Tables, Bookcases, dan Supplies.
- Audit praktik diskon di Texas, Ohio, Pennsylvania, Illinois, dan region Central.

## Keterbatasan

- Lifespan disamakan untuk semua customer dan tidak memperhitungkan recency, sehingga CLV customer yang sudah lama tidak aktif bisa terlalu tinggi.
- CLV prediktif belum divalidasi dengan data holdout. Gunakan sebagai peringkat prioritas, bukan angka pasti.
- CLV sensitif terhadap customer dengan sedikit order bernilai besar.

## Struktur Repo

```
.
├── Customer_Lifetime_Value_CLV.ipynb
├── data/Sample - Superstore.csv
├── images/                 # grafik hasil notebook
├── reports/Laporan_CLV.pdf
└── requirements.txt
```

## Cara Menjalankan

```bash
pip install -r requirements.txt
jupyter notebook Customer_Lifetime_Value_CLV.ipynb
```

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn

## Penulis

Fatih Putra Maulana
