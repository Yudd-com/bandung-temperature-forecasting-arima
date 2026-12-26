# Prediksi Suhu Udara Kota Bandung (ARIMA Box-Jenkins)

Notebook: `bandung_temperature_arima.ipynb`

## Masalah & Metode
Mengambil 168 observasi suhu udara per jam selama 7 hari (mulai 19 Desember 2025) di koordinat Kota Bandung (`-6.9175, 107.6191`) melalui Meteostat API. Pemodelan mengikuti tahapan Box-Jenkins: uji kestasioneran variansi (Box-Cox), uji mean (Augmented Dickey-Fuller), plot ACF/PACF, estimasi ARIMA via Maximum Likelihood, serta uji kelayakan sisaan.

## Hasil Utama
- **Box-Cox lambda:** 0,2820
- **Uji ADF:** statistik `-5,9219` (`p = 2,50e-07`, stasioner pada mean)
- **Model terpilih:** `ARIMA(1, 1, 0)` (`AIC = 0,779`, `BIC = 7,015`, `Log Likelihood = 1,610`)
- **Uji Ljung-Box (lag 10):** statistik `6,3017` (`p = 0,7893`, residual lolos uji *white noise*)
- **RMSE prediksi:** `0,8779`

## Catatan Keterbatasan
Uji Shapiro-Wilk menunjukkan sisaan tidak berdistribusi normal (`stat = 0,7687`, `p = 5,36e-15`). Karena hanya memakai seri suhu 7 hari, penambahan komponen musiman harian (SARIMA) dan variabel kelembapan/curah hujan akan membuat prediksi lebih stabil.
