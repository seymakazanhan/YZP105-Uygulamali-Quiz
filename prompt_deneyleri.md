# Görev 4 - Prompt Deneyi (25 Puan)

## 1. Kurgusal E-Postalar

* **E-posta 1 (Açıkça Spam):**
  > "TEBRİKLER! Üniversite ödül çekilişinden 50.000 TL kazandınız. Ödülünüzü hemen almak için 1 saat içinde bu bağlantıya tıklayın ve kart bilgilerinizi doğrulayın: http://hediye-kazan-x123.com"

* **E-posta 2 (Normal):**
  > "Merhaba arkadaşlar, YZP105 dersinin bu haftaki laboratuvar uygulaması Perşembe günü saat 14.00'te B-204 dersliğinde yapılacaktır. İyi çalışmalar."

* **E-posta 3 (Belirsiz):**
  > "Sayın öğrencimiz, sistemimizde güncellenmesi gereken eksik iletişim bilgileriniz tespit edilmiştir. Ders kayıt sürecinde sorun yaşamamak için aşağıdaki bağlantıdan form doldurunuz."

## 2. Kullanılan Promptlar

* **Basit Prompt:**
  > "Bu e-posta spam mı?"

* **Geliştirilmiş Prompt:**
  > "Sen bir üniversite bilgi işlem e-posta güvenlik uzmanısın. Aşağıdaki e-postayı incele; Spam, Normal veya Belirsiz (İnsan Kontrolü) olarak sınıflandır. Ardından 0-100 arası bir risk skoru ver ve kararının gerekçesini en fazla 2 cümleyle açıkla."

## 3. Orijinal Yanıtlar ve Karşılaştırma Tablosu

*(Not: Aşağıdaki yanıtları bir yapay zekâ aracında çalıştırıp aldığın gerçek çıktılarla birebir güncelleyebilirsin.)*

| E-posta | Basit Prompt Yanıtı | Geliştirilmiş Prompt Yanıtı | Değerlendirme |
| :--- | :--- | :--- | :--- |
| **E-posta 1 (Spam)** | "Evet, bu bir spam ve oltalama (phishing) e-postasıdır." | "Sınıf: Spam. Risk Skoru: 98/100. Gerekçe: Aciliyet duygusu yaratıp ödül vaadiyle şüpheli bir bağlantı üzerinden kart bilgisi istemektedir." | İkisi de doğru bildi ancak geliştirilmiş prompt daha açıklayıcı ve skorlu yanıt verdi. |
| **E-posta 2 (Normal)** | "Hayır, bu normal bir ders duyurusudur." | "Sınıf: Normal. Risk Skoru: 5/100. Gerekçe: Ders kodu, saat ve sınıf bilgisi içeren rutin bir bilgilendirme mesajıdır; şüpheli bağlantı veya talep yoktur." | İkisi de doğru sınıflandırdı. |
| **E-posta 3 (Belirsiz)** | "Spam olabilir çünkü bağlantı ve bilgi güncelleme istiyor." | "Sınıf: Belirsiz (İnsan Kontrolü). Risk Skoru: 62/100. Gerekçe: Resmi bir üniversite duyurusu gibi görünse de gönderici adresi doğrulanmadığı için oltalama riski taşır." | Basit prompt tek boyutlu ve kesin olmayan bir yorum yaparken, geliştirilmiş prompt riski fark edip insan kontrolüne yönlendirdi. |

## 4. Hata / Eksik Tespiti ve Üçüncü Prompt

* **Tespit Edilen Eksiklik:** Geliştirilmiş prompt "Belirsiz" sınıfını doğru yakalasa da, e-postayı değerlendirirken kullanıcıya/inceleyiciye hangi somut adımları (örneğin gönderen alan adı kontrolü, bağlantı hedefi kontrolü) izlemesi gerektiğini söylememektedir.
* **Üçüncü Prompt:**
  > "Sen bir e-posta güvenlik uzmanısın. Aşağıdaki belirsiz e-postayı analiz et: (1) Kararını 'Spam', 'Normal' veya 'İnsan Kontrolü' olarak yaz, (2) Riski doğuran ifadeleri listele, (3) Bu e-postanın güvenli olup olmadığını doğrulamak için kontrol edilmesi gereken 3 somut adımı madde madde belirt."

* **E-posta 3 Üzerindeki Sonuç:**
  > "Karar: İnsan Kontrolü. Riski doğuran ifadeler: 'eksik iletişim bilgileriniz', 'sorun yaşamamak için', 'bağlantıdan form doldurunuz'. Doğrulama adımları: 1) Gönderen adresinin resmi @bartin.edu.tr uzantılı olup olmadığını kontrol et, 2) Bağlantıya tıklamadan fareyi üzerine getirerek hedef alan adını incele, 3) Duyuruyu doğrudan üniversitenin resmi öğrenci bilgi sisteminden (OBS) teyit et."
