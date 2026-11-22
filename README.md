# MCT Emlak Rize — Modern tasarım

Next.js, TypeScript, Drizzle ORM, Neon PostgreSQL, Cloudinary ve korumalı işletme yönetimi.

### Fotoğraf galerisi ve adres haritası

İlan detayında ana fotoğraf ve altında bütün fotoğrafların küçük önizlemeleri görünür. Ana fotoğrafa tıklayarak büyük galeriyi açabilirsiniz; sağ/sol ok, klavye okları veya telefonda kaydırma ile gezilir. Escape veya kapatma düğmesi galeriyi kapatır. Fotoğraflar tam genişlikte uzun bir şerit yerine 4:3 alan içinde gösterilir. Yeni ilanı yayınladıktan sonra genel bakışa dönülür; fotoğraf eklemek için ilan satırındaki düzenleme bağlantısını kullanabilirsiniz.

Koordinat girildiğinde OpenStreetMap işaretçisi kullanılır. Koordinat yoksa açık adres + ilçe + il ile Google Maps adres araması haritada gösterilir; kesin bina konumu için ilanı düzenleyip doğru pini seçin. Harita dış servis üzerinden yüklenir ve adresin doğru/eşleşebilir olmasına bağlıdır. Galeri ve giriş alanı düzeltmesi için güncel kaynakları birlikte kullanın; kendi .env.local dosyanızı koruyun.

### Portföy ve mobil gezinme

Satılık menüsü `/satilik`, Kiralık menüsü `/kiralik` sayfasını açar. Bu sayfalarda ilan türü sunucuda sabitlenir; yalnızca seçilen türün yayınlanmış ilanları gösterilir. Bölgeler menüsü `/bolgeler` sayfasından ilçelere göre portföyü açar. Menüde yinelenen İletişim bağlantısı kaldırıldı; sağdaki iletişim düğmesi korunur.

Portföy kartları masaüstünde iki, mobilde tek sütundur. Tablet/mobil filtreler sayfa içinde açılır; ekranı kaplayan sabit filtre katmanı kaldırıldı. URL parametreleri değişince filtre formu yeniden oluşturulur; Satılık/Kiralık geçişinde eski seçim kalmaz. Tüm kaynak dosyalarını birlikte güncelleyin ve çalışan sunucuyu yeniden başlatın; kendi `.env.local` dosyanızı koruyun.

Portföy ilk açılışta ilanları gösterir. Filtre formu varsayılan olarak kapalıdır; tüm ekranlarda “Gelişmiş arama” düğmesiyle isteğe bağlı açılır. Menüde Satılık ve Kiralık kendi türündeki bütün yayınlanmış ilanları sayfalı listeler.

İlan listesindeki “Yan yana kartlar” ve “Alt alta liste” düğmeleri görünümü değiştirir; mevcut filtreler ve sayfa URL içinde korunur. Öne çıkan işaretli ilan yoksa ana sayfadaki bağlantı “Tüm ilanları göster” olur. Eski öne çıkan bağlantısı da boş sonuç yerine açıklamayla yayındaki ilanları gösterir.

### Adresin işaretçi olarak kaydedilmesi

İlan oluşturma/düzenleme formunda açık adres, il ve ilçeyi girin; “Adresten konum bul” düğmesine basın. Doğru sonucu seçin, haritada işaretçiyi kontrol edin ve ilanı kaydedin. Seçilen enlem/boylam veritabanında saklanır; ziyaretçiler haritada aynı noktayı görür. Mevcut ilanlarınızı düzenleyip konumu bir kez seçmeniz gerekir. Adres/il/ilçe/mahalle değişirse eski koordinat temizlenir. Harita verisinde bina yoksa kesin noktayı otomatik garanti etmek mümkün değildir; haritada doğru noktaya dokunup pini sürükleyebilirsiniz.

Adres araması Nominatim üzerinden yalnızca yönetici düğmeye bastığında yapılır; sonuçlar 24 saat önbelleklenir, uygulama genelinde iki saniyede en fazla bir arama ve yönetici başına dakikada 10 arama kabul edilir. Yeni API anahtarı gerektirmez. Sağlayıcı değiştirmek için opsiyonel NOMINATIM_URL ayarlanabilir. Servis internet erişimine ve adres veri kapsamına bağlıdır. https://operations.osmfoundation.org/policies/nominatim/

İlanı kaydederken koordinat boşsa açık adres + ilçe + il otomatik aranır. Bina düzeyinde eşleşme varsa koordinatlar otomatik kaydedilir. Genel şehir/ilçe eşleşmesi kesin bina konumu olarak kaydedilmez. Önceden kaydedilmiş ilanlarda Düzenle → Kaydet işlemi aramayı tetikler. Servis hatası veya eşleşme yoksa doğru noktayı konum aracından seçmeniz istenir; konumsuz kayıt yapılmaz. Mobil alt alta görünüm artık fotoğraf solda, bilgi sağda olan tek sütunlu satırlar kullanır.


### Haritada iğne ile konum seçimi
Yönetim → ilan düzenle → Harita konumu: haritaya dokunun, iğneyi bina üzerine sürükleyin ve ilanı kaydedin. Seçilen koordinatlar ilan sayfasında OpenStreetMap işaretçisiyle gösterilir. Varsayılan Rize merkezi seçilmiş konum olarak kaydedilmez. Adres değişirse eski işaretçi temizlenir. MapLibre 6.13.0 dosyaları siteyle birlikte sunulur. OpenMapTiles tabanlı OpenFreeMap harita katmanı için internet gerekir.


### Konum alanındaki localhost engeli ve yükleme optimizasyonu
Konum seçici /map-picker.html için genel X-Frame-Options: DENY kuralı, yalnızca bu dosyada SAMEORIGIN olarak geçersiz kılınır. CSP frame-ancestors self ile başka sitelerden gömme engellenir. Diğer sayfalar DENY korumasını sürdürür. Harita JavaScript/CSS dosyaları yereldir; sürümlenmiş Leaflet dosyaları uzun süre önbelleğe alınır, seçici sayfa yeniden doğrulanır.
Mobil harita varsayılan olarak sayfanın dikey kaydırılmasına izin verir; Haritayı taşı düğmesi harita üzerinde gezinmeyi açar. Harita ve ilan fotoğrafları gerektiğinde yüklenir. İlan fotoğrafı sizes değerleri mobil kart ve liste genişliklerine göre ayarlanmıştır.
Güncelleme: yeni dosyaları uygulayıp çalışan sunucuyu yeniden başlatın. Geliştirmede npm run dev; üretimde npm run build ardından npm start. next.config.ts değişikliğinin uygulanması için eski çalışan süreç kullanılmamalıdır. Eski bir ilanın konumunu değiştirmek için ilanı düzenleyin, noktaya dokunun ve kaydedin.
Kontrol: npm test, npm run lint, npm run typecheck, npm run build. Üretim HTTP testi: SMOKE_PRODUCTION=true npm run test:http (önce build gerekir).


### MCT dairesel marka logosu
Logo bileşeni yenilendi: dolu koyu yeşil çember, altın dağ hattı, açık renk ev ve deniz dalgaları. Manrope MCT yazısı ve EMLAK RİZE alt başlığı kullanılır. Mobil simge 46px, masaüstü 54px. public/logo-mark.svg bağımsız vektör amblem, public/favicon.svg aynı marka simgesidir.


### Ana görsel kartı
İYİ BİR HAYATIN BAŞLANGICI kartının beyaz yüzeyi, deniz ve doğa tonlarıyla uyumlu yarı saydam yeşil-mavi degrade ve arka plan bulanıklığıyla değiştirildi. Yazı ve ikon kontrastı her iki tema için açık tonlarda ayarlandı.


### Seçili favori rengi
Favori düğmesinin seçili durumu tema uyumlu mint zemin, kontrastlı yeşil kalp ve yeşil çerçeve kullanır. Koyu temada soluk yeşil üzerine soluk yeşil sorunu giderildi. Klavye odağı görünürdür.


### Mobil yönetim ve konum silme
Yönetim menüsü 1000px altında iki sütun olarak görünür. 640px altında ilan yönetim tablosu kartlara dönüşür; istatistikler iki sütun, formlar tek sütun olur. Dokunma hedefleri en az 44px, mobil giriş alanları 16px olarak düzenlendi.
/admin/locations bölümünde il başlığını açın: il, ilçe ve mahalle satırlarında Sil düğmesi bulunur; gayrimenkul türleri de silinebilir. Silme öncesi onay alınır. İlanı veya alt kaydı olan konumlar veritabanı kısıtlarıyla korunur, HTTP 409 ve anlaşılır mesaj döner. Önce bağlı ilanların konumunu değiştirin, mahalleleri ve ardından ilçeleri silin. Kullanılmayan kayıtlar kaldırılır, sayfa yenilenir. Yeni veritabanı migration işlemi gerekmez.


### Arsa, fiyat ve yakın çevre
Arsa/arazi/tarla türlerinde oda, bina yaşı, kat, ısıtma, banyo ve konuta özgü seçenekler gizlenir; bunlar ilan detayında ve kartlarında gösterilmez. Konut doğrulaması zorunlu alanları korur. Pazarlık, imar durumu ve kat karşılığı seçenekleri mevcut listing_features tablosuna kaydedilir; migration gerekmez.
Konum seçici ve koordinatlı ilan haritası yerel MapLibre GL JS 6.13.0 ile OpenFreeMap Liberty/OpenMapTiles katmanını kullanır. Katman servisini biz sürümlemiyoruz; sağlayıcının sunduğu veriler görüntülenir.
Yakın çevre: konum kaydedilmişse yeni ilan kaydından sonra arka planda analiz başlatılır. Detay bölümü ekrana yaklaşınca veriler otomatik yüklenir. 5 km içindeki adlandırılmış OSM noktaları Overpass üzerinden alınır, tekrarlar elenir, en fazla 80 sonuç önbelleğe alınır. Varsayılanda kategori başına en yakın 3 nokta (en fazla 24), tek kategoride en yakın 10 sonuç gösterilir. Parklar Spor kategorisindedir. Yerler ve koordinatlar örnek verilerden üretilmez; OSM kayıt kapsamına bağlıdır.

### Adres ve gerçek rota kurulumu
Açık adres alanından çıkınca otomatik arama yapılır; tek hassas sonuç bulunursa pin otomatik yerleşir. Belirsiz sonuçlarda adres önerileri seçilir. Haritaya tıklamak veya pini sürüklemek mümkündür; kullanıcı enlem/boylam girmek zorunda değildir. Koordinatlar mevcut veritabanı alanlarında tutulur, migration gerekmez. Adres değişirse eski pin temizlenir; eski arama yanıtı yeni adres veya elle seçilen pini geçersiz kılamaz. Kaydetme sırasında da koordinatsız adres bir kez çözülmeye çalışılır. Serviste kayıtlı olmayan adres için otomatik kesin bina konumu garantisi yoktur; haritada düzeltin. Kesin konum bulunamayan yeni/düzenlenen ilan, pin seçilene kadar 422 açıklamasıyla kaydedilmez; sessizce konumsuz yayınlanmaz. Public Nominatim autocomplete kullanımını yasakladığı için her tuş vuruşunda sorgu gönderilmez. Tamamlanan adres için sonuç önerileri sunulur; arama 24 saat cache ve global hız sınırı kullanır.

Yaya ve araç gerçek rota süreleri için ücretsiz kotası olan openrouteservice hesabının anahtarını sunucuda ORS_API_KEY olarak ayarlayın. İki ayrı matrix profili foot-walking ve driving-car kullanılır; anahtar tarayıcıya gönderilmez. Alternatif: kendi OSRM araç sunucunuz OSRM_URL ve foot.lua ile hazırlanmış ayrı yaya sunucunuz OSRM_FOOT_URL. Sadece URL yolunu walking yapmak araç verisini yaya rotasına dönüştürmez. Anahtar/yaya sunucusu yoksa varsayılan OSRM yalnızca araç verisi sunar, yaya süresi “mevcut değil” olarak gösterilir. Servis başarısız veya rota bulunamazsa süre uydurulmaz; kuş uçuşu mesafe açıkça etiketlenir. Araç süreleri canlı trafiği içermez. Matrisler kategori başına en yakın 3 nokta için hesaplanır; diğer noktalar kuş uçuşu mesafe ve dış yol tarifi bağlantısı sunar.

Liste ve harita aynı kategori filtresini kullanır. Kartın Haritada göster düğmesi noktaya odaklanır; marker adı, kategori ve kuş uçuşu mesafeyi güvenli DOM içeriğiyle açar. Marker seçimi ilgili kartı vurgular. İlan ev/arsa simgesiyle ayrı görünür. Mobilde kategoriler yatay kaydırılır, harita üstte ve kartlar tek sütundadır. Harita dokunma hareketi varsayılan olarak sayfa kaydırmasını engellemez.

Servis uçları NOMINATIM_URL, OVERPASS_URL, OSRM_URL, OSRM_FOOT_URL ve ORS_URL ile değiştirilebilir. Yakın çevre 24 saat cache, global servis ve ziyaretçi hız sınırı kullanır. Harita internet ve WebGL gerektirir. Bu çalışma ortamında gerçek sağlayıcı ve cihaz tarayıcısı testi yapılamadı; otomatik testler kontrollü servis yanıtlarını, mesaj güvenliğini, SQL kayıtlarını ve üretim HTTP yanıtlarını doğrular. Canlı sistemde anahtar, sağlayıcı erişimi ve Rize adres kapsamı ayrıca kontrol edilmelidir.

Kaynaklar: https://operations.osmfoundation.org/policies/nominatim/ · https://project-osrm.org/docs/v26.4.0/http · https://openrouteservice.org/dev/ .

### Konum düzeni ve kat karşılığı
İlan detayında önce Konum, açık adres ve harita; ardından Çevrede Neler Var?, yatay kategori şeridi ve yan yana kaydırılan yakın yer kartları görünür. Kartlar mobilde tek sıra halinde yatay kaydırılır; sayfanın dikey kaydırması korunur. Öne çıkan etiketi iki temada sabit koyu yeşil yazı ve mint yüzeyle kontrastlıdır.
Arsa ilanında Kat karşılığına uygun seçildiğinde fiyat alanı gizlenir ve fiyat yerine bu ifade kartlarda, detayda ve yönetim listesinde görünür. Bu ilanlar mevcut zorunlu pozitif numeric fiyat alanında teknik yer tutucu 1 saklar (satış fiyatı olarak gösterilmez); normal ilanlarda sıfır fiyat reddedilir. Fiyat görünümünü mevcut Kat karşılığı özelliği belirler, migration gerekmez.

### Türkiye’nin bütün illeri ve ilçeleri
Güncel kaynakları uyguladıktan sonra /admin/locations içindeki “Türkiye’nin tüm il, ilçe ve mahallelerini ekle” düğmesine basın veya kendi veritabanı ortamınızda npm run db:seed çalıştırın. Projeye gömülü TurkiyeAPI ad listesinden 81 il ve merkez ilçeler dahil 973 konum eklenir; çalışma sırasında dış servise ihtiyaç yoktur. Mevcut il/ilçe kimlikleri, mahalleler ve ilan bağlantıları korunur; tekrar çalıştırmak aynı kayıtları çoğaltmaz. Özel konumlar silinmez. 32.279 kaynak kaydından aynı ilçede aynı adlı mahalleler birleştirilerek 31.947 mahalle seçimi eklenir. İlçe seçildiğinde yalnızca o ilçenin mahalleleri yüklenir; yönetimde “Mahalleleri göster” ile seçilen ilçenin kayıtları açılır. Kaynak ve MIT lisansı db/seed/LOCATION-DATA-SOURCE.md ve TURKIYEAPI-LICENSE.txt içindedir. Bu çalışma ortamında canlı Neon veritabanı erişimi yoktur; aktarımı yukarıdaki düğme veya komutla kendi ortamınızda başlatın.

### Adres araması, bölgeler ve daire özellikleri
Adres yeniden yazıldığında arama imzası sıfırlanır. Tamamlanan adres normalize edilir (bölü çizgileri virgüle, No: bina numarasına, Rize Merkez yalnızca Rize’ye). Tek bina eşleşmesi otomatik seçilir; tek sokak eşleşmesi sokak konumu uyarısıyla seçilir. Şehir merkezi kesin ilan konumu sayılmaz. Birden fazla sokak/bina sonucu varsa doğru sonucu seçin; bina pinini sürükleyerek düzeltin. Otomatik sorgu adres alanından çıkınca yapılır; public Nominatim’e tuş başına autocomplete gönderilmez.
Bölgeler /bolgeler sayfası önce illeri listeler; il kartı /bolgeler?city=... ile yalnızca ilgili ilçeleri açar. Mimari konsept görseli alt yazısı kaldırıldı. Daire formuna Tapu Durumu, Kullanım Durumu, Site İçerisinde ve Net alan eklendi. İç/Dış Özellikler öneri veya serbest etiket olarak eklenir ve çıkarılır, mevcut listing_features tablosunda saklanır. Detayda oda, banyo, brüt/net alan, bina yaşı, kat sayısı ve bulunduğu kat ikonlu ayrı kutudadır. Ek migration gerekmez. Canlı Nominatim Rize Atatürk Caddesi yanıtı ve bina/sokak/şehir/belirsiz sonuç senaryoları kontrol edilmiştir; her bina numarasının servis verisinde bulunduğu garanti edilmez.

### İlan fiyatı ve isteğe bağlı brüt/net alan
Fiyat ilan detayının yan iletişim panelinden İlan özellikleri bölümüne taşındı. Brüt alan ve net alan ayrı girişlerdir; boş bırakılabilir. Boş brüt alan SQL NULL olarak kaydedilir, boş net alan belirtilmemiş olarak saklanır ve gösterilir. Brüt alan verildiğinde pozitif tam sayı doğrulaması korunur. Güncelleme sırası: kaynakları uygulayın, kendi DATABASE_URL ortamınızda npm run db:migrate çalıştırın, npm run build ardından sunucuyu yeniden başlatın. 0002 migration yalnızca area_m2 NOT NULL kısıtını kaldırır; mevcut değerleri ve ilanları silmez. Canlı veritabanına bu ortamdan bağlantı olmadığı için migration kendi ortamınızda çalıştırılmalıdır.

### Sade fiyat, form sırası ve ilk kayıtta fotoğraf
İlan detayında özellik başlığı kaldırıldı, fiyat sol sütunda özellik panelinin üstünde kutusuz gösterilir. Genel işletme iletişim düğmesi kaldırıldı; telefon ve WhatsApp bağlantıları korunur. Tapu, kullanım durumu ve net alan haritanın önüne taşındı.
Yeni ilan formu tek seferde en fazla 20 JPG/PNG/WebP (dosya başına 4 MB) seçer. İlan kayıt ID’si alındıktan sonra mevcut korumalı images API’siyle dosyalar yüklenir; yüklemeler tamamlanınca genel bakışa yönlenir. Kısmi hata halinde sayfayı kapatmadan tekrar kaydetmek aynı ilanı günceller ve başarılı dosyaları yeniden yüklemez. Cloudinary bağlantısı gerekir; bu ortamda gerçek Cloudinary yüklemesi test edilemedi.
Adres alanından arama düğmesine geçiş artık iki sorguyu tetiklemez. Aynı adresin eşzamanlı sorguları birleştirilir. Global Nominatim hız sınırında en fazla üç bekleyerek tekrar deneme yapılır; bina ve mahalle verisi bulunamazsa gerçek sokak sonuçları sunulur. İl/ilçe eksik olduğunda sessizce durmak yerine açıklama gösterilir. Otomatik arama alan dışına çıkınca çalışır; belirsiz sonuçlar kullanıcı seçimi gerektirir.

Son fiyat düzeni: masaüstünde fiyat sağdaki iletişim panelinin başında; 900px ve altında fotoğraf galerisinin hemen altında görünür. İki gösterim CSS ile karşılıklı gizlenir. Brüt Alan ve Net Alan diğer özelliklerle aynı liste düzenindedir; arsa için tek başına büyük alan kutusu gösterilmez.

Kiralık dairelerde WC sayısı isteğe bağlıdır. Boş bırakıldığında özellik gösterilmez; düzenlerken temizlenirse kayıt kaldırılır. Satılık ve diğer gayrimenkul türlerinde bu alan açılmaz.

## 2026-10-08: Adres ve yakın çevre düzeltmeleri

Adres araması seçilen il, ilçe ve mahalleyi birlikte kullanır. Sonucun il/ilçe/mahalle ve sokak adları kontrol edilir. Bina numarası varsa yalnızca aynı numara doğrulanınca otomatik kesin pin oluşur. Yapılandırılmış adres sorgusu da denenir. Ana adres servisi yanıt vermediğinde veya kesin eşleşme yoksa Photon yedeği kullanılır; yedek sonuçlar da aynı il/ilçe/mahalle/sokak/numara kontrollerinden geçer. NOMINATIM_URL ve PHOTON_URL ile kendi servisinizi tanımlayabilirsiniz. OSM’de bina adresi yoksa sokak merkezini bina olarak kaydetmez: yaklaşık bölgeyi gösterir; bina üzerine dokunup iğne yerleştirin. Bu durumda kullanıcıdan koordinat yazması istenmez. Önceden yanlış kaydedilmiş konumlar kendiliğinden düzelmez; ilanı düzenleyip “Adresten konum bul” ile yeniden kontrol ederek kaydedin.

Yakın çevre 5 km içindeki gerçek OSM kayıtlarını sorgular. Adı olmayan duraklar ve marka adıyla kayıtlı marketler de gösterilir. Kategori başına en yakın 30 kayıt tutulur; kategoride önce 12, “Daha fazla yer göster” ile devamı açılır. Tümü sekmesi kategoriler arasında dengeli en yakın yerleri gösterir. Daha fazla kayıt varsa kategori sayısında + işareti görünür. Harita veri tabanı bütün işletmeleri kapsamayabilir.

Yer listesi yol/süre servisinden bağımsızdır. Rota hatası listedeki yerleri kaldırmaz. Süreler yalnızca gerçek routing yanıtından gelir; ORS_API_KEY veya OSRM_FOOT_URL olmadan yaya süreleri hesaplanamaz. Kamuya açık araç OSRM servisi yaya gibi sunulmaz. Varsayılan Overpass servisi Private.coffee, yedeği VK Maps'tir. Eski OVERPASS_URL ayarını `.env.example` ile karşılaştırın; OVERPASS_FALLBACK_URLS virgülle ayrılan uç noktalar alır. HTTP 200 içindeki Overpass timeout remark yanıtları tamamlanmış veri sayılmaz. Servis hatalarında yedek denenir, aynı konum istekleri birleştirilir ve başarılı veriler 6 saat cache edilir.

MapLibre GL JS 6.13.0 kararlı sürümü npm registry üzerinden doğrulandı ve tam sürüm olarak sabitlendi. Harita dosyaları yerel, sürümlü ve uzun süre cache edilir. Mobilde sayfa kaydırma açık kalır; “Haritayı taşı” ile harita etkileşimi açılır. Varsayılan site teması dark; kullanıcı açık tema seçimini korur. Yönetim istatistikleri altı ayrı sorgu yerine tek toplu sorguyla, ilan listesiyle paralel yüklenir.

Doğrulama: beş ayrı adres regresyon senaryosu; Overpass HTTP hatası/eksik yanıt/yedek servis senaryoları; isimsiz duraklar; koordinat ve marker mesajları. Canlı denemelerde beş adresin dördünde ve Overpass isteklerinde zaman aşımı/erişim hatası görüldü; Kadıköy için gerçek sonuç alındı. Bina numarası yazılmadığı halde bir işletme adresinin kesin pin sayılması da bu denemede tespit edilip engellendi. Otomatik testler kontrollü servis yanıtları ve yerel PostgreSQL uyumlu PGlite üzerinde çalışır; canlı Neon/Vercel doğrulaması değildir.


### 9 Ekim 2026 — adres ve çevre hata düzeltmeleri

- Adres sorgularından biri zaman aşımına uğrasa bile diğer başarılı sorguların sonuçları korunur.
- Açık adresle aramada yalnızca doğrulanan tek bina otomatik kaydedilir. Cadde sonucu haritada önizlenir; bina konumu için haritaya dokunulması gerekir. Cadde merkezi kesin bina konumu olarak kaydedilmez.
- Overpass kısmi veri döndürürse yedek servis denenir. Yedek de çalışmazsa bulunan gerçek yerler eksik veri açıklamasıyla gösterilir. Kısmi yanıt uzun süreli önbelleğe alınmaz; yeniden yükleme yeni sorgu yapar. Tam yanıtlar altı saat önbelleklenir.
- Koyu tema varsayılandır; ziyaretçinin önceden seçtiği açık tema korunur. MapLibre 6.13.0 npm kaydında güncel sürüm olarak doğrulandı.
- Doğrulama: beş adres regresyon senaryosu dahil 28 otomatik test, ESLint ve üretim derlemesi geçti. Bu testler canlı hizmet kapsamını veya canlı sitedeki belirli bir adresin doğru yerini kanıtlamaz. Canlı siteye erişilemedi; yayınlama yapılmadı. Önceki yanlış kaydedilmiş koordinatlar otomatik değiştirilmez.


### 10 Ekim 2026 — canlı inceleme ve ek düzeltmeler

- Canlı site `mctemlak-rize.vercel.app` üzerinde Çayeli ilanının yakın çevre endpoint'i eski hata metnini döndürdü. `mctemldak-rize.vercel.app` DEPLOYMENT_NOT_FOUND döndürüyor. Bu paket canlıya otomatik yüklenmez; GitHub/Vercel dağıtımı gerekir.
- Beş gerçek Photon sorgusu denendi: Rize Çarşı, Rize Fener, Çayeli Yalı, Trabzon Kemerkaya, İstanbul Caferağa. Dördünde sonuç geldi; Çayeli Yalı sorgusu boş döndü. Bu sonuçlar tam bina doğrulaması değildir. Rize Çarşı gerçek yanıtındaki locality/district farkı kod hatasını ortaya çıkardı: mahalle için locality alanı önceliklendirildi.
- 12/3 ve 297/C kapı numaraları sorguda korunur. Boş koordinatlar 0,0 olarak kabul edilmez. Geç yüklenen iframe'e adres önizlemesi yeniden gönderilir.
- Tümü görünümü üç yer/kategoriyle sınırlı değil; yakınlığa göre 12 sonuç ve devamını açma desteği var. Kategori başına 90 sonuç korunur, aşan kategoriler + ile belirtilir. Rota matrisleri en fazla 24 hedefli, iki paralel grupta çalışır.
- MapLibre npm latest kontrolü: 6.13.0; aynı sürüm yerel varlıklarda kullanılıyor. Varsayılan koyu tema korunuyor.
- 34 otomatik test, lint, üretim derlemesi ve kimlik bilgileri olmadan HTTP smoke testi geçti. Gerçek adres/çevre servisinin tüm kayıtları içerdiği garanti edilmez. Canlı veritabanı veya kaydedilmiş koordinatlar değiştirilmedi. Mahalle seviyesindeki adres daire/arsa sınırını belirleyemez; açık adres veya haritada kesin nokta gerekir.


### 10 Ekim — Karadeniz ağırlıklı, Türkiye kapsamlı portföy
Marka adı MCT Emlak Rize olarak korundu. Ana sayfa, iletişim, bölgeler, portföy ve SEO açıklamaları Rize/Karadeniz ağırlığını ve diğer şehirlerdeki ilanları anlatıyor. Ana sayfadaki yalnız Rize ilçelerini gösteren arama tüm illeri seçmeye izin veriyor. Altı Karadeniz ili keşif kısayolu olarak önde; diğer iller erişilebilir. İl seçimi mevcut city filtresini kullanır. Bölgeler sayfasında il → ilçe akışı korunur. Lint, üretim derlemesi ve dış servis kimlik bilgileri olmadan HTTP smoke testi geçti; canlıya yükleme yapılmadı.


### 10 Ekim — ana sayfada tek ilan bölümü
Özenle seçilmiş adresler ve Yeni eklenen fırsatlar alanları tek Güncel ilanlar bölümünde birleştirildi. En yeni altı ilan bir kez gösterilir; toplam ilan sayısı ve Tüm ilanları gör bağlantısı vardır. Mobil başlık/buton yerleşimi düzenlendi. Ayrı featured sorgusu kaldırıldı. Lint ve üretim derlemesi geçti. Canlıya yüklenmedi.


### 10 Ekim — sıralama, yönetici kısayolu ve bağımsız POI yedeği
- Sıralama gelişmiş aramanın yanındadır. Değişiklik URL üzerinden uygulanır; aktif filtreler, görünüm ve satılık/kiralık sayfası korunur, sayfa numarası sıfırlanır.
- Ana sayfada İlan Yönetimi bağlantısı yalnız sunucunun doğruladığı aktif işletme yöneticisi için oluşturulur. Normal kullanıcıya/ziyaretçiye gösterilmez. /admin yetkileri değişmedi.
- Doğrudan Overpass denemeleri 500/504 döndürdü; GET alternatifi de başarılı olmadı. Ayrı Photon reverse POI kaynağı eklendi. Overpass bütçesi 16 saniye; Photon sekiz kategori sorgusunu ikişer paralel, 8 saniye zaman aşımıyla çalıştırır. Gerçek OSM kimlikleriyle tekilleştirme, koordinat ve 5 km mesafe doğrulaması yapılır. Tamamen başarısız yanıtlar boş liste gibi gösterilmez.
- Sonuçlar 15 dakika koordinat bazında önbelleklenir. Alternatif kaynağın eksik olabilecek kapsamı sayfada belirtilir. Bu servis bütün işletmeleri içerme garantisi vermez. Canlı Çayeli koordinatında doğrudan okul ve alternatif akışta ibadethane kaydı alındı; diğer kategorilerde kapsam/bağlantı sınırlamaları görüldü.
- PHOTON_REVERSE_URL isteğe bağlıdır; varsayılan ücretsiz herkese açık endpoint kullanılır. API anahtarı gerektirmez.
- 36 otomatik test, lint, üretim derlemesi, kimlik bilgileri olmadan HTTP smoke testi başarılı. Canlı dağıtım yapılmadı.


### 10 Ekim — yönetim üst menüsü ve çıkış düzeltmesi
İlan Yönetimi linki ana sayfanın hero bölümünden alınıp üst navigasyonda İletişime geç butonunun hemen sağına taşındı; sunucuda doğrulanan yetkili yönetici dışında render edilmez. Çıkış düğmesi POST /api/auth/sign-out adresine aynı-origin kimlik bilgileri ve JSON gövdesiyle istek yapar; başarılı yanıtta ana sayfayı tam yenileyerek sunucu oturumunu günceller. Gövdesiz sign-out isteği de sunucuda güvenli boş JSON olarak kabul edilir; giriş uçları JSON doğrulamasını korur. Test, Better Auth ile gerçek login ve JSON sign-out ile oturumun kapandığını doğrular. 37 test, lint ve production build geçti. Canlıya dağıtılmadı.

### Türkçe / English / Deutsch

Ziyaretçi arayüzü Türkçe, İngilizce ve Almanca olarak sunulur. Dil seçimi footer’daki “RİZE’DEN TÜRKİYE’YE” başlığının hemen altında, “Türkçe / English / Deutsch” metin bağlantıları olarak sunulur. Türkçe varsayılandır; seçim bir yıllık `mct-locale` çerezinde hatırlanır. Dil değişimi mevcut sayfanın yolunu ve filtrelerini korur. Menü, ana sayfa, arama, ilan özellikleri, bölge sayıları, kaydedilenler, galeri, yakın çevre kategorileri ve harita kontrolleri yerel sözlüklerden çevrilir. Fiyatlar dönüştürülmez; sayı ve tarih biçimi dile göre değişir. Şehir, mahalle, adres ve yer adları korunur. Yönetim formlarının ana çalışma dili Türkçedir.

İlana özel İngilizce ve Almanca başlık/açıklamalar yönetimde **İlan çevirileri (isteğe bağlı)** alanına girilir. Başlık en fazla 180, açıklama en fazla 1600 karakterdir. Çeviriler mevcut `listing_features` tablosunda `i18n.en.title`, `i18n.en.description`, `i18n.de.title`, `i18n.de.description` anahtarlarıyla saklanır; yeni migration veya ücretli çeviri servisi gerekmez. Çevirisi olmayan alan orijinal Türkçe içerikle gösterilir ve açıklama alanında bu durum belirtilir. Serbest yazılan özel özellik adları için `lib/i18n/en.json` ve `de.json` sözlüklerine karşılık eklenebilir.

Doğrulama: `npm test`, `npm run typecheck`, `npm run lint`, ardından `npm run build` ve `node scripts/i18n-smoke.mjs`. Son komut yerel sunucuda üç dil için çerez → sayfa → iletişim → kaydedilenler akışını ve footer’daki metin dil bağlantılarını kontrol eder.
