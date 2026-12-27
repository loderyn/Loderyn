# Loderyn Gizlilik Politikası ve Kullanım Koşulları

Son güncelleme: 27 Aralık 2026

Bu metin, Loderyn masaüstü uygulamasının hangi bilgileri nerede tuttuğunu, hangi durumlarda bilgisayarından dışarı bilgi gittiğini, bunun amacını, hukuki sebebini, alıcısını ve haklarını açıklar. Bu metni okuman, hiçbir işleme için açık rıza vermen anlamına gelmez. Açık rıza gereken durumlarda rızan bu metinden ayrı olarak, ilgili özelliği kullanmadan hemen önce istenir.

## 1. Kısaca

- Loderyn hesap açmanı istemez. Ad, e-posta ya da şifre sorulmaz.
- Loderyn'in kendine ait bir sunucusu yoktur. Uygulamaya girdiklerin bilgisayarındaki yerel veritabanında tutulur ve geliştirici bu verilere erişmez.
- Loderyn reklam göstermez; takip, analiz ya da kullanım istatistiği toplamaz.
- Bilgisayarından bilgi yalnızca şu durumlarda çıkar: yapay zekâ özelliklerini kullandığında (4.1) ve hazır seçeneklerden oluşan anonim geri bildirim gönderdiğinde (4.2). Bu aktarımları sen başlatırsın.
- Bunlardan ayrı olarak Microsoft, Store ve Windows kapsamında kendi topladığı verileri kendi kurallarına göre işler (4.3).
- Loderyn'in GitHub'daki tanıtım sayfasını açarsan GitHub, IP adresin gibi bilgileri kendi kurallarına göre işler (11. bölüm).
- Loderyn'e sosyal medyadan yazarsan geliştirici mesajını ve kullanıcı adını görür (13. bölüm).

## 2. İletişim

Loderyn'i bağımsız bir geliştirici yapar. Loderyn'in destek e-postası yoktur ve geliştirici kullanıcılarla e-postayla yazışmaz. Sorun ve önerilerini uygulamanın içindeki "Geri bildirim gönder" penceresinden, hazır seçenekleri işaretleyerek iletebilirsin; orada kişisel bilgi gönderilmez.

## 3. Bilgisayarında tutulan bilgiler

Uygulamaya girdiğin her şey bilgisayarındaki "Loderyn Verileri" klasöründe, yerel bir SQLite veritabanında durur:

- Dersler, konular, sınavlar, çalışma planı ve odak süreleri
- Yapılacaklar panosundaki işler ve alışkanlık takibi
- Kurduğun hatırlatmalar. Saati gelince Loderyn ekranda bir pencere açar ve hatırlatmanın adını Windows bildirim merkezine yazar. Bu, bilgisayarının içinde olur; Loderyn hatırlatmalarını hiçbir yere göndermez.
- Derslere yazdığın öğretim elemanı, ders saatleri, sınıf ve kredi bilgileri
- Devamsızlık kayıtların, sınav notların, harf notların ve bunlardan hesaplanan not ortalaman
- Notlar, kartlar, soru kayıtları, kavramlar ve sözlüğüne eklediğin kelimeler
- PDF'lerdeki vurgular ve notlar
- Kitaplığa eklediğin dosyaların kopyaları ve küçük önizlemeleri
- Ayarlar ve otomatik yedekler
- Gönderdiğin geri bildirimlerin birer kopyası
- Yapay zekânın verdiği cevapların kopyası (aynı belge için tekrar istek gönderilmesin diye)
- Yapay zekâ için yapıştırdığın Google Gemini anahtarı. Bu anahtar Windows'un kendi şifreleme sistemiyle (DPAPI) şifrelenir ve yalnızca senin Windows hesabınla çözülebilir.

Bu bilgiler, sen yapay zekâ özelliğinde belirli bir içeriği seçip gönderimi başlatmadıkça geliştiriciye ya da üçüncü kişilere gönderilmez. Bu bilgileri uygulama yalnızca senin bilgisayarında, senin kullanman için işler; sen silene kadar bilgisayarında kalır. Hepsini (yedekler ve yapay zekâ cevap kopyaları dahil) Ayarlar, Veriler ve yedek, Bütün verilerimi sil ile silebilirsin. Bilgisayarını kullanan başka kişiler Windows hesabına erişebiliyorsa bu klasörü de görebilir.

## 4. Dışarı giden bilgiler

### 4.1. Yapay zekâ özellikleri (Google Gemini)

Yapay zekâ özellikleri isteğe bağlıdır ve kapalı gelir. Açmak için kendi Google hesabından aldığın Gemini anahtarını girmen ve ayrı bir pencerede izin vermen gerekir. Açmazsan uygulamanın geri kalanı aynen çalışır.

**Bu özellik nasıl çalışır?** Gemini'yi kendi anahtarınla, kendi Google hesabın üzerinden kullanırsın. Loderyn yalnızca bilgisayarındaki aracıdır: seçtiğin içeriği doğrudan bilgisayarından Google'a gönderir ve gelen cevabı sana gösterir. İçerik geliştiriciye ya da Loderyn'e ait bir sunucuya uğramaz. Geliştirici ne gönderdiğini, ne sorduğunu, hangi cevabı aldığını ve anahtarını göremez.

**Ne zaman, ne gönderilir?** İçerik yalnızca sen bir yapay zekâ özelliğini kullandığında gönderilir:

- **Özet, deneme testi ve kart üretme:** Seçtiğin belgenin metni. Belge taranmışsa ya da metni okunamıyorsa PDF dosyasının kendisi. Test yarıda kesilirse kalan sorular istenirken o ana kadar hazırlanan sorular da gönderilir.
- **Belgeye soru sorma:** Belgenin metni ya da PDF'i, sorduğun soru ve aynı konuşmadaki son 4 soru ile cevap.
- **Okuduğun bölümden 3 soru:** Sınav planında okuduğun bölümün sayfaları, PDF olarak. Bölüm çok büyükse sayfaların bir kısmı. Verdiğin cevaplar ve sonucun gönderilmez, bilgisayarında kalır.
- **Kavram çıkarma:** Seçtiğin sayfaların içeriği.
- **Kelime anlamı:** Aradığın kelime ve varsa içinde geçtiği cümle.
- **Her istekte:** Gemini anahtarın ve ne yapılacağını anlatan hazır yönerge. İnternet bağlantısı gereği Google IP adresini de görür.
- **Anahtarı denerken ve model seçilirken:** Yalnızca anahtarın gönderilir; belge gönderilmez.

Word ve PowerPoint dosyaları gönderilmeden önce bilgisayarında PDF'e çevrilir. Diğer notların, derslerin, sınavların, hatırlatmaların, çalışma sürelerin ve seçmediğin dosyalar gönderilmez.

**Amaç:** İstediğin özeti, testi, kartı, kavramı ya da cevabı üretmek.

**Alıcı:** Google (Gemini API). Google bu içeriği kendi şartlarına göre işler: Google API Hizmet Şartları, Gemini API Ek Hizmet Şartları ve Google Gizlilik Politikası.

**Google içeriği nasıl kullanır?** Bu, Google hesabının ücretsiz ya da ücretli kullanımda olmasına bağlıdır:

- **Ücretsiz kullanımda** Google, gönderdiğin içeriği ve cevapları ürünlerini ve yapay zekâ teknolojilerini geliştirmek için kullanabilir. İçeriği insanlar okuyup inceleyebilir. Google, incelemeden önce içeriğin hesabınla ve anahtarınla bağının koparıldığını belirtir. Google, ücretsiz kullanımda hassas, gizli ya da kişisel bilgi gönderilmemesini ister.
- **Ücretli kullanımda** Google, içeriği ürünlerini geliştirmek için kullanmadığını belirtir. Kötüye kullanımı önlemek için içeriği sınırlı bir süre saklayabilir.

Bu bilgiler Google'ın 23 Mart 2026 tarihli şartlarına dayanır. Google şartlarını değiştirebilir; geçerli olan Google'ın güncel metnidir.

**Yurt dışına aktarım ve riskleri:** İçerik Google'ın Türkiye dışındaki sunucularında işlenir. Bunun başlıca riskleri şunlardır:

- İçerik, kişisel verileri Türkiye'dekiyle aynı düzeyde korumayan bir ülkede işlenebilir.
- Haklarını o ülkede kullanman ya da bir kuruma başvurman daha zor olabilir.
- Ücretsiz kullanımda içerik insanlar tarafından okunabilir ve ürün geliştirmede kullanılabilir.
- Google'a ulaşan içeriği geliştirici geri alamaz ve silemez.

**Hukuki sebep:** Geliştirici bu içeriği almaz ve saklamaz. Geliştiricinin bu aktarımda sorumlu sayıldığı ölçüde aktarım, yukarıdaki riskler sana anlatıldıktan sonra ayrıca verdiğin açık rızaya dayanır (KVKK m.5/1 ve m.9/6-a).

**Neleri göndermemelisin?** Adın, kimlik ya da öğrenci numaran, sağlık bilgin gibi kişisel bilgileri, başkalarına ait kişisel bilgileri ve gizli belgeleri yapay zekâya gönderme. Belgede böyle bilgiler varsa önce çıkar.

**İzin ve yaş:** Yapay zekâyı ilk açtığında 18 yaşını doldurduğunu onaylaman ve açık rıza vermen istenir. Kutular boş gelir. Google'ın kuralları gereği 18 yaşından küçükler bu özellikleri kullanamaz.

**Avrupa ve Birleşik Krallık:** Google'ın kuralları gereği Avrupa Ekonomik Alanı, İsviçre ve Birleşik Krallık'taki kullanıcılar yalnızca ücretli Gemini hizmetini kullanabilir.

**Bilgisayarında kalanlar:** Aynı istek tekrar gönderilmesin diye özet, test, kart ve kavramların bir kopyası bilgisayarında saklanır. Bunları Ayarlar, Veriler ve yedek, Bütün verilerimi sil ile silebilirsin. Anahtarın Windows'un şifreleme sistemiyle (DPAPI) şifrelenerek saklanır.

**Vazgeçersen:** İznini istediğin an Ayarlar, Yapay zekâ, İzni geri al ile geri alabilirsin. Anahtarın bilgisayarından silinir ve Google'a yeni bir şey gönderilmez. Bu, geri almadan önceki gönderimleri etkilemez. Google'daki içerikle ilgili taleplerini doğrudan Google'a iletebilir, anahtarını da Google AI Studio'dan silebilirsin.

### 4.2. Anonim geri bildirim

"Geri bildirim gönder" penceresinde yazı yazılacak bir yer yoktur; yalnızca hazır seçenekler işaretlenir. Gönder'e bastığında yalnızca şunlar gönderilir:

- İşaretlediğin hazır seçenekler (örneğin "PDF okuyucu: Kaydırırken takılıyor")
- Loderyn sürümü. "Sistem bilgisini ekle" açıksa ayrıca Windows sürümü, dil ve tema

Ad, e-posta adresi, serbest yazı, dosya, hata metni, cihaz numarası ya da sana özel bir kod gönderilmez. Hazır seçeneklerin dışında bir şey içeren mesajlar geliştiricinin tarafında da reddedilir. Bu yüzden geliştirici, gelen bir geri bildirimin kimden geldiğini bilemez ve sana cevap veremez.

Loderyn'de bir hata olursa ayrıntısı yalnızca bilgisayarındaki "hata.log" dosyasına yazılır ve hiçbir yere gönderilmez.

- **Amaç:** Hataları bulup düzeltmek ve uygulamayı geliştirmek.
- **Alıcı ve aktarım:** Seçeneklerin bir Google Apps Script aracılığıyla geliştiricinin destek için kullandığı ayrı bir Gmail hesabına iletilir ve Google'ın Türkiye dışındaki sunucularında saklanır. Her internet bağlantısında olduğu gibi, gönderim sırasında IP adresin Google tarafından teknik olarak görülebilir; bu bilgi geliştiriciye iletilmez.
- **Saklama süresi:** Geri bildirimler gönderildikten 90 gün sonra otomatik olarak çöp kutusuna taşınır ve Gmail tarafından en geç 30 gün içinde kalıcı olarak silinir.

Hiçbir geri bildirim sen Gönder'e basmadan gönderilmez. Bastığında internet yoksa geri bildirimin bilgisayarında saklanır ve sonra kendiliğinden gönderilir.

### 4.3. Microsoft Store ve Windows

Loderyn'i Microsoft Store'dan indirdiğinde indirme ve kurulumla ilgili istatistikleri Loderyn değil, Microsoft tutar. Microsoft bunları geliştiriciye Partner Center'da toplu rakamlar olarak gösterir: örneğin uygulamanın kaç kez indirildiği, hangi ülkelerden ve hangi Windows sürümlerinden indirildiği. Windows'un tanılama verisi ayarlarına bağlı olarak Microsoft, uygulama çöktüğünde ya da donduğunda oluşan teknik raporları da toplayabilir ve geliştiriciye gösterebilir.

Bu verileri geliştirici değil Microsoft toplar ve Microsoft kendi amaçları için işler; bunlara Microsoft Gizlilik Bildirimi uygulanır. Geliştiriciye gösterilen bilgiler toplu istatistiklerdir ve geliştirici bunlardan tek başına senin kimliğini belirleyemez. Store'a yazdığın puan ve yorumlar Store'da herkese açık görünür. Windows'un Microsoft'a ne kadar tanılama verisi göndereceğini Ayarlar > Gizlilik ve güvenlik > Tanılama ve geri bildirim bölümünden sen seçebilirsin.

## 5. Bilgilerin paylaşılması

Loderyn bilgilerini satmaz, kiralamaz ve reklam için kullanmaz. Geliştiriciye ulaşan geri bildirimler yalnızca 4.2'de anlatılan Google (Gmail) altyapısında tutulur ve başka kimseyle paylaşılmaz. Yapay zekâ içeriği 4.1'de anlatıldığı gibi doğrudan Google'a gider. Microsoft'un kendi topladığı veriler 4.3'te anlatılmıştır. Bir mahkeme kararı ya da yetkili bir kamu kurumunun yasal talebi olursa, yalnızca istenen bilgi, yalnızca bu yasal yükümlülüğü yerine getirmek amacıyla o makamla paylaşılır.

## 6. Hakların

KVKK'nın 11. maddesi gereğince şu haklara sahipsin:

- Kişisel verilerinin işlenip işlenmediğini öğrenme
- İşlenmişse buna ilişkin bilgi isteme
- İşlenme amacını ve amacına uygun kullanılıp kullanılmadığını öğrenme
- Yurt içinde ya da yurt dışında aktarıldığı üçüncü kişileri bilme
- Eksik ya da yanlış işlenmişse düzeltilmesini isteme
- KVKK 7. madde çerçevesinde silinmesini ya da yok edilmesini isteme
- Düzeltme ve silme işlemlerinin, verilerin aktarıldığı üçüncü kişilere bildirilmesini isteme
- İşlenen verilerin yalnızca otomatik sistemlerle analiz edilmesi sonucu aleyhine bir sonuç çıkmasına itiraz etme
- Kanuna aykırı işleme nedeniyle zarara uğrarsan zararın giderilmesini isteme

Loderyn senin hakkında otomatik bir karar vermez. Yapay zekâ özellikleri yalnızca seçtiğin belgeyle ilgili içerik üretir. Uygulama geliştiriciye kişisel veri göndermediği için, geliştiricinin elinde sana ait olduğu bilinebilen, düzeltebileceği ya da silebileceği bir kayıt bulunmaz.

Haklarını şöyle kullanabilirsin:

- Bilgisayarındaki bütün Loderyn verilerini istediğin an silebilirsin: Ayarlar, Veriler ve yedek, Bütün verilerimi sil. Bu işlem geri alınamaz ve ders klasörlerindeki kendi dosyalarına dokunmaz.
- Yapay zekâ için verdiğin açık rızayı istediğin an geri alabilirsin: Ayarlar, Yapay zekâ, İzni geri al.
- Geri bildirimler sana bağlanabilecek hiçbir bilgi içermediği için hangisinin sana ait olduğu bulunamaz; hepsi 90 gün sonra kendiliğinden silinir.
- KVKK'nın öngördüğü başvuru ve şikâyet yollarını kullanma hakkın saklıdır.
- Google'a doğrudan gönderilen yapay zekâ içerikleri geliştiricinin elinde değildir. Bunlarla ilgili taleplerini Google'ın kendi araçlarıyla ya da doğrudan Google'a iletebilirsin.

Türkiye dışında yaşıyorsan, bulunduğun yerin veri koruma yasası (örneğin Avrupa Birliği'nde ve Birleşik Krallık'ta GDPR) sana verilerine erişme, düzeltme, silme, işlenmesini kısıtlama, taşıma, işlenmesine itiraz etme, verdiğin rızayı geri alma ve yaşadığın ülkedeki veri koruma kurumuna şikâyette bulunma hakkı verebilir. Uygulamaya girdiklerin kendi bilgisayarında durduğu için bunları uygulamanın içinden görebilir, düzeltebilir, yedekleyebilir ve silebilirsin.

## 7. Çocuklar

Loderyn'in yapay zekâ özellikleri, Google'ın kuralları nedeniyle 18 yaşından küçükler için uygun değildir; 18 yaşından küçüksen bu özellikleri kullanma. Uygulamanın geri kalanı bilgisayarında çalışır ve geliştiriciye kişisel veri göndermez. 18 yaşından küçüksen, kişisel verilerinle ilgili taleplerini mümkünse velin ya da kanuni temsilcin aracılığıyla ilet.

## 8. Güvenlik

Verilerin senin bilgisayarında, Windows hesabının korumasındadır. Gemini anahtarı şifrelenerek saklanır. Yapay zekâ ve geri bildirim bağlantıları şifreli (HTTPS) olarak yapılır. Bilgisayarının güvenliği (Windows şifresi, güncellemeler, virüs koruması) senin sorumluluğundadır.

## 9. Değişiklikler

Bu metin değişirse en üstteki tarih güncellenir ve Loderyn bir sonraki açılışta yeni hâlini gösterir. Yeni ya da değişen bir işleme için açık rıza gerekiyorsa bu rıza, metinden ayrı olarak ve o özelliği kullanmadan önce istenir. Metnin güncel hâli her zaman Ayarlar, Kısayollar ve hakkında bölümünde ve Loderyn'in GitHub sayfasındadır.

## 10. Kullanım koşulları

- Bu kullanım koşulları, KVKK kapsamındaki açık rızalardan ayrıdır. Koşulları kabul etmen, yapay zekâ için açık rıza vermen anlamına gelmez.
- Loderyn ücretsiz sunulur. Kesintisiz ya da hatasız çalışacağı ve yapay zekâ çıktılarının doğruluğu garanti edilmez. Önemli verilerini düzenli olarak yedeklemen önerilir. Hatırlatmalar yalnızca Loderyn açıkken ekrana gelir; kaçırmaman gereken işler için tek başına buna güvenme.
- Bu hükümler, yürürlükteki emredici mevzuat gereği sınırlandırılamayan tüketici haklarını ve geliştiricinin kanundan doğan sorumluluğunu ortadan kaldırmaz.
- Yapay zekânın ürettiği özetler, sorular, kartlar ve kelime bilgileri yanlış ya da eksik olabilir. Bunları asıl kaynakla karşılaştırarak kullan.
- Yapay zekâ özellikleri senin kendi Google hesabınla ve anahtarınla çalışır. Anahtarın ücretsiz kullanımdaysa ("Free tier") Google ücret almaz. Google hesabında faturalandırmayı açtıysan ("Set up billing") Google, kullanımın için ücret alabilir. Bu ücret Google ile senin arandadır; anahtarının ücret durumunu ve harcamanı takip etmek senin sorumluluğundadır. Loderyn bu ücreti ödemez, iade etmez ve hesabının ücretli olup olmadığını göremez.
- Loderyn'e eklediğin dosyaların telif hakları sahiplerine aittir. Loderyn bu dosyaları yalnızca senin bilgisayarında gösterir ve kimseyle paylaşmaz. Dosyaları kullanma yetkisine sahip olduğundan, okulunun ya da iş yerinin ve dosya sahibinin kurallarına uyduğundan emin olmak senin sorumluluğundadır. Yapay zekâya göndermek de buna dahildir.
- Loderyn'i yasalara aykırı bir amaçla kullanamazsın.
- Loderyn'de kullanılan açık kaynak kod kütüphaneleri ve lisansları, uygulamanın içinde Ayarlar, Kısayollar ve hakkında, Kaynaklar ve lisanslar bölümünde listelenir.

## 11. Loderyn'in GitHub sayfası

Bu bölüm uygulamayı değil, Loderyn'in github.com üzerindeki tanıtım sayfasını anlatır.

Sayfa GitHub'ın kendi sitesinde durur ve GitHub, Inc. tarafından işletilir. Sayfayı açtığında IP adresin ve tarayıcı bilgin gibi teknik bilgileri GitHub alır, Türkiye dışındaki sunucularında da işleyebilir ve çerez kullanabilir. Buna [GitHub Gizlilik Bildirimi](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement) uygulanır.

Geliştirici IP adresini görmez ve kaydetmez. GitHub geliştiriciye yalnızca sayfanın kaç kez açıldığı ve ziyaretçilerin hangi sitelerden geldiği gibi toplu sayılar gösterir. Geliştirici sayfaya form, sayaç ya da takip aracı eklemez.

## 12. loderyn.com

loderyn.com tanıtım sayfası Cloudflare üzerinden yayınlanır. Sayfayı açtığında Cloudflare, sayfayı sana gösterebilmek için IP adresin gibi teknik bilgileri işler. Biz bu bilgileri kaydetmeyiz; sayfada çerez, form ya da ziyaretçi sayacı yoktur.

## 13. Sosyal medya ve deneme grubu

Loderyn'in Instagram, TikTok ve X hesapları vardır. Bu sitelere girdiğinde bilgilerini o platform kendi kurallarına göre işler. Loderyn'e mesaj ya da yorum yazarsan geliştirici kullanıcı adını ve yazdığını görür. Bunu yalnızca sana cevap vermek ve anlattığın sorunu çözmek için kullanır; uygulamadaki verilerle eşleştirmez ve kimseye satmaz. Yazdığını o platformdan silebilirsin. Mesajında kişisel ya da gizli bilgi paylaşma.

Uygulama herkese açılmadan önce denemek için Microsoft hesabının e-posta adresini verdiysen, bu adres yalnızca sana indirme izni açmak için Microsoft Partner Center'daki deneme listesine yazılmıştır. Listeden silinmesini istersen adresini verdiğin yerden yazman yeterlidir.
