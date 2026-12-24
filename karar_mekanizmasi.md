# Görev 3 - Karar Mekanizması Tasarlama (20 Puan)

## 1. Sistemlerin Karar Aralıkları

* **Sistem 1 (Daha fazla spam mesajı engellemeyi amaçlayan sistem):**
  * **Spam:** %60 – %100
  * **İnsan Kontrolü:** %30 – %59
  * **Normal E-posta:** %0 – %29

* **Sistem 2 (Normal mesajların yanlışlıkla engellenmesini azaltmayı amaçlayan sistem):**
  * **Spam:** %85 – %100
  * **İnsan Kontrolü:** %45 – %84
  * **Normal E-posta:** %0 – %44

## 2. E-Postaların İki Sistemde Karşılaştırılması

| E-posta | Spam Skoru | Sistem 1 Kararı | Sistem 2 Kararı |
| :---: | :---: | :---: | :---: |
| **A** | %98 | Spam | Spam |
| **B** | %85 | Spam | Spam |
| **C** | %67 | Spam | İnsan Kontrolü |
| **D** | %52 | İnsan Kontrolü | İnsan Kontrolü |
| **E** | %29 | Normal | Normal |
| **F** | %8 | Normal | Normal |

## 3. Hangi Sistemi Tercih Ederim ve Nedeni?

**Tercihim: Sistem 2**

Bir üniversite e-posta sisteminde, normal bir e-postanın yanlışlıkla engellenmesi (False Positive), bir spam e-postanın gelen kutusuna düşmesinden daha risklidir. Çünkü bir öğrencinin sınav iptali, teslim tarihi değişikliği veya önemli bir resmi duyuruyu kaçırması telafisi zor sonuçlar doğurur.

Sistem 2'de **C (%67)** e-postası doğrudan spam kutusuna atılmak yerine **İnsan Kontrolü**'ne yönlendirilmektedir. Bu sayede hem çok belirgin spamler (A ve B) otomatik engellenir hem de orta riskli e-postalar kaybolmadan güvenli şekilde incelenebilir.
