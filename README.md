# LSTM Klima Risk Tahmini

Bu proje, klima dönüş sıcaklığı verilerini kullanarak:

- 28°C alarm seviyesinden
- 36°C kritik seviyesine

kaç dakikada ulaşılacağını LSTM algoritması ile tahmin eder.

## Kullanılan Teknolojiler

- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Özellikler

- Excel veri analizi
- LSTM tabanlı zaman serisi tahmini
- Kritik sıcaklık risk analizi
- Otomatik Excel çıktı üretimi

## Proje Akışı

1. Excel verileri okunur
2. Dönüş sıcaklığı filtrelenir
3. LSTM modeli eğitilir
4. 28°C alarm noktası bulunur
5. 36°C seviyesine ulaşma süresi tahmin edilir
6. Sonuçlar Excel çıktısı olarak kaydedilir

## Çalıştırma

Google Colab üzerinde çalıştırılabilir.

## Örnek Çıktı

| Klima | Sonuç |
|---|---|
| Klima 1 | 36°C tahmin edilemedi |
| Klima 2 | 36°C tahmin edilemedi |
| Klima 3 | 28°C → 36°C : 5 dk |

## Geliştirme Fikirleri

- GRU modeli
- Attention mekanizması
- Gerçek zamanlı dashboard
- Anomali tespiti
- Streamlit arayüzü

## Geliştirici

Tuğba Karadeniz
