# Görev 2 - Yapay Zekânın Hatalarını Bulma (20 Puan)

Yapay zekâ aracının sistem hakkındaki değerlendirmeleri `8-9` veri seti ile test edilerek aşağıda analiz edilmiştir.

### 1. İfade: "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."
* **Değerlendirme:** **Yanlış**
* **Nedeni ve Veri Seti ile Doğrulama:** Veri setimizde toplam 400 e-posta vardır. Doğru sınıflandırılan e-postalar `TP (60) + TN (280) = 340` tanedir. `FN (20)` gerçek spam kaçırılmış ve `FP (40)` normal e-posta yanlışlıkla spam olarak işaretlenmiştir. Toplamda **60 hatalı karar** verilmiştir (Doğruluk oranı: 340 / 400 = %85).
* **Düzeltilmiş İfade:** "Toplam 400 e-postanın 340'ı (%85) doğru, 60'ı (%15) hatalı sınıflandırılmıştır."

### 2. İfade: "Gerçek spamlerin tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."
* **Değerlendirme:** **Yanlış**
* **Nedeni ve Veri Seti ile Doğrulama:** İlk olasılık (Recall), gerçek spamlerin ne kadarının yakalandığını ölçer ve paydasında `Gerçek spam (80)` vardır. İkinci olasılık (Precision) ise spam denilenlerin ne kadarının gerçekten spam olduğunu ölçer ve paydasında `Spam olarak işaretlenen (100)` vardır.
  * Tespit edilme olasılığı (Recall): `60 / 80 = %75`
  * Spam işaretli olanın gerçek spam olma olasılığı (Precision): `60 / 100 = %60`
  Bu iki değer birbirine eşit değildir.
* **Düzeltilmiş İfade:** "Gerçek spamlerin tespit edilme olasılığı (%75) ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı (%60) farklı metriklerdir ve her zaman aynı değildir."

### 3. İfade: "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."
* **Değerlendirme:** **Yanlış**
* **Nedeni:** Güven skoru bir kesinlik değil, olasılık tahminidir. %95 güven skoru, modelin benzer 100 durumdan yaklaşık 95'inde doğru, 5'inde yanlış karar verebileceği anlamına gelir.
* **Düzeltilmiş İfade:** "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali düşüktür ancak hâlâ yaklaşık %5 oranında hata payı vardır."

### 4. İfade: "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."
* **Değerlendirme:** **Yanlış**
* **Nedeni:** Üniversite ortamında normal bir e-postanın (örneğin sınav duyurusu, ödev geri bildirimi, burs/staj onayı veya resmi yazı) spam klasörüne düşmesi öğrencinin ve personelin kritik bilgileri kaçırmasına neden olur. Veri setimizde 320 normal e-postadan 40'ı (%12,5) bu hataya maruz kalmıştır.
* **Düzeltilmiş İfade:** "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi (False Positive), kritik bilgilere erişimi engellediği için ciddi sonuçlar doğurabilen önemli bir hatadır."

### 5. İfade: "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."
* **Değerlendirme:** **Yanlış**
* **Nedeni:** Yapay zekâ modelleri özellikle sınırda kalan veya yeni tür (belirsiz) e-postalarda hata yapabilir. Bu nedenle yüksek riskli veya belirsiz durumlarda insan denetimi (human-in-the-loop) şarttır.
* **Düzeltilmiş İfade:** "Yapay zekâ sistemleri rutin işleri hızlandırsa da hataları önlemek ve belirsiz kararları doğrulamak için insan kontrolüne ihtiyaç duyar."
