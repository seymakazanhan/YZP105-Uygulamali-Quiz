# Görev 5 - Bireysel Değerlendirme (10 Puan)

### 1. Hesaplamalar sırasında hangi sonuca ulaşmak sizi şaşırttı?
`8-9` veri setinde modelin doğruluğu %85 (340/400) gibi yüksek görünmesine rağmen, sistemin spam olarak işaretlediği her 100 e-postanın 40'ının aslında normal e-posta olması (Precision'ın %60'ta kalması) beni şaşırttı. Bu durum, tek başına "doğruluk" oranına bakmanın yanıltıcı olabileceğini gösterdi.

### 2. Yapay zekânın ürettiği hangi cevabı yetersiz buldunuz?
Görev 4'te basit prompt kullanıldığında, yapay zekânın belirsiz e-posta için yalnızca "spam olabilir" şeklinde gerekçesiz ve yönlendirme içermeyen bir cevap vermesini yetersiz buldum. Gerçek bir güvenlik sürecinde gerekçe, risk skoru ve doğrulama adımları mutlaka olmalıdır.

### 3. İnsan kontrolünün gerekli olduğu bir durum belirleyiniz.
Resmi bir kurumdan geliyormuş gibi görünen ancak bağlantı veya form doldurulmasını isteyen **belirsiz** e-postalar (Görev 3'teki %45-%84 arası skor alan C ve D e-postaları gibi) ile içerisinde "sınav", "burs", "kayıt" gibi kritik kelimeler geçen mesajlar mutlaka insan kontrolüne düşmelidir.

### 4. Sistemi geliştirme imkânınız olsaydı ilk olarak neyi değiştirirdiniz?
İlk olarak tek bir eşik değer yerine Sistem 2'deki gibi üçlü karar mekanizmasını (Spam / İnsan Kontrolü / Normal) devreye alırdım. Ayrıca e-posta içeriğine ek olarak gönderici alan adı doğrulaması ve bağlantı güvenliği kontrolünü (SPF/DKIM gibi) zorunlu bir kriter olarak sisteme eklerdim.
