# BMM4111 Makine Öğrenmesi Dönem Ödevi

Tek veri kümesi üzerinde üç problem: sınıflandırma (ESRB `Rating`), regresyon (`Critic_Score`) ve kümeleme (KMeans).

## Veri
*Video Game Sales with Ratings* (Kaggle, Rush Kirubi, 22 Aralık 2016):
https://www.kaggle.com/datasets/rush4ratio/video-game-sales-with-ratings
Dosya: [`data/Video_Games_Sales_as_at_22_Dec_2016.csv`](data/Video_Games_Sales_as_at_22_Dec_2016.csv) (16.719 satır, 16 sütun)
Not defteri veriyi şu adresten okur: https://raw.githubusercontent.com/ece-cevik/video-game-ml-analysis/main/data/Video_Games_Sales_as_at_22_Dec_2016.csv

## Çalıştırma
1. `ML_Odev_Colab.ipynb` dosyasını Google Colab'da açın: [Colab'da aç](https://colab.research.google.com/github/ece-cevik/video-game-ml-analysis/blob/main/ML_Odev_Colab.ipynb)
2. *Runtime → Run all*. Veri otomatik olarak internetten okunur; okunamazsa açılan pencereden CSV dosyasını yükleyin.
3. Tüm çalışma yaklaşık 2–3 dakika sürer. Sonuçlar `random_state = 42` ile sabittir.

Gerekli kütüphaneler (Colab'da hazır): pandas, numpy, scikit-learn, matplotlib, seaborn.

## Dosyalar
- `ML_Odev_Colab.ipynb`: kod ve sonuçlar
- `data/`: veri kümesi (CSV)
