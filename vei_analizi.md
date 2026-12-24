# Görev 1 - Veri Analizi ve Olasılık (25 Puan)

Kullanılan veri seti aralığı: **8-9**
* Toplam e-posta = 400
* Gerçek spam = 80
* Gerçek normal e-posta = 400 - 80 = 320
* Spam olarak işaretlenen = 100
* Tespit edilemeyen gerçek spam (False Negative - FN) = 20

## 1. Sınıflandırma Sayılarının Hesaplanması

* **Doğru tespit edilen spam (True Positive - TP):**
  $$\text{TP} = \text{Gerçek spam} - \text{Tespit edilemeyen gerçek spam} = 80 - 20 = 60$$

* **Yanlışlıkla spam olarak işaretlenen normal e-posta (False Positive - FP):**
  $$\text{FP} = \text{Spam olarak işaretlenen} - \text{Doğru tespit edilen spam} = 100 - 60 = 40$$

* **Doğru sınıflandırılan normal e-posta (True Negative - TN):**
  $$\text{TN} = \text{Toplam normal e-posta} - \text{FP} = 320 - 40 = 280$$

## 2. Dört Sınıflandırma Sonucunu İçeren Tablo (Karmaşıklık Matrisi)

| Gerçek Durum \ Tahmin | Sistem: Spam Dedi | Sistem: Normal Dedi | Toplam |
| :--- | :---: | :---: | :---: |
| **Gerçekte Spam** | 60 (TP - Doğru Tespit) | 20 (FN - Kaçırılan Spam) | 80 |
| **Gerçekte Normal** | 40 (FP - Yanlış Alarm) | 280 (TN - Doğru Normal) | 320 |
| **Toplam** | 100 | 300 | 400 |

## 3. Olasılık Hesaplamaları

1. **Bir e-postanın gerçekten spam olma olasılığı:**
   $$P(\text{Gerçek Spam}) = \frac{\text{Gerçek spam}}{\text{Toplam e-posta}} = \frac{80}{400} = 0{,}20 \text{ (\%20)}$$

2. **Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı (Duyarlılık / Recall):**
   $$P(\text{Tespit} \mid \text{Gerçek Spam}) = \frac{\text{TP}}{\text{Gerçek spam}} = \frac{60}{80} = 0{,}75 \text{ (\%75)}$$

3. **Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (Kesinlik / Precision):**
   $$P(\text{Gerçek Spam} \mid \text{Spam İşaretli}) = \frac{\text{TP}}{\text{Spam olarak işaretlenen}} = \frac{60}{100} = 0{,}60 \text{ (\%60)}$$

4. **Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı (Yanlış Pozitif Oranı / FPR):**
   $$P(\text{Spam İşaretli} \mid \text{Gerçek Normal}) = \frac{\text{FP}}{\text{Toplam normal e-posta}} = \frac{40}{320} = 0{,}125 \text{ (\%12,5)}$$
