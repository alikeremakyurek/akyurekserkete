# Erkete yama notları

Sürüm numarası: bu cumaki yayın 0.2 (şimdiye kadarki her şey tek başlıkta, tarih yok). Sonraki her cuma +0.1 (0.3, 0.4...). 1.0 ali karar verince.
Her cuma sabahı yayın. Geliştirmeler `gelistirme` dalında birikir, cuma ali onaylayınca `main`'e alınır.

## Sıradaki yama (sürüm 0.3)

- İYİLEŞTİRME: **Günlük çark renkleri canlandı** (arkadaşlar cansız buldu; ali "C · Parlak kontrast" seçeneğini seçti). Dilimler artık şeffaf değil: arena renginin açık ve koyu tonları sırayla, maske dilimleri ikinci renkte, dilimlerde hafif ışık (ortası açık, kenarı koyu), dış çember ve çizgiler ikinci renkte parlıyor. Tüm arenalarda. Çarkın sol yarısındaki ters (baş aşağı) yazılar düzeltildi, artık her dilimin yazısı düz okunuyor. (index.html drawWheel; önizleme: cark/cark-renk-secenekleri.pdf)
- YENİ: **Çark maske rotasyonu** (ali'nin kararı): her cuma yamasında çarktaki 2 maske gider, 2 yeni maske gelir. Giden maskeler dükkana düşmez; kodları oyunda "ÇARK ROTASYONU + ARŞİV" bölümünde kalır (CARK = bu haftanın maskeleri, ARSIV = emekliler, ETKINLIK = özel günlerde tarih aralığıyla arşivden çarka geri koyma; etkinlik maskesi Pas dilimine oturur). Kazanmış olan herkeste kalır, dolapta arşivdeki maske sadece sahibine görünür. 0.3'te Mumya ve Shogun arşive gitti.
- YENİ: Çarkta **Spartalı** (bronz Korint miğferi, enine kızıl sorguç, gölgede kor gözler; aurası halkada dönen 6 mızrak ucu, mermi yaklaşınca dışarı hamle yapar; ölümü: ekran kararır, maske büyür, üç dev mızrak üç yönden gelip saplanır, miğfer T yarığından ikiye ayrılır, sorguç telleri savrulur) ve **Sipahi** (Osmanlı çiçak miğferi, altın kakma, burun siperi, yanak plakaları; aurası altın kakma halka + kuyruklu dönen üç ok; ölümü: ok yağmuru miğfere saplanır, hilal kılıç darbesi kubbeyi yüzden ayırır, kubbe dönerek fırlar). Çark dilimleri: Spartalı %12, Sipahi %6. (taslaklar cark/rotasyon/, video cark/rotasyon/spartali-sipahi.mp4)
- Oyun içi PATCHES listesine 0.3 bölümü eklendi (yeni maskeler + çark renkleri).

## Yayınlananlar

### 0.2 (11 Aralık 2026)
- Yeni arena: **Kanlı ay** (göl üstünde kanlı dolunay, yüzen kağıt fenerler, torii ve pagoda; mermiler kunai; sakin göl + uzak tapınak çanı sesi). Kilit: 1 saat oyna
- Yeni arena: **Mezarlık** (sisli mezarlık, demir çit, çıplak ağaç, çan kulesinin penceresinde titreyen ışık, bulutların arkasından görünen ay, yarasalar; mermiler kızıl gözlü mini kurukafalar; rüzgâr + uzak kilise çanı + baykuş sesi; ölüm yazısı "Toprağa karıştın"). Kilit: 1 saat 25 dk oyna
- Dolapta uzun kilitler saatle yazılıyor ("1 saat 25 dk oyna")
- Yama notları: ana ekranın altında sürüm etiketi (yeni yamada sarı nokta), güncellemeden sonraki ilk açılışta bir kez "Yeni yama" kartı, tek sayfa liste (YENİ / DÜZELTME / İYİLEŞTİRME etiketleri). Notlar oyunda index.html içindeki PATCHES listesinde.
- **Günlük çark**: ana ekranda Dolap ve İstatistik'in yanında "Çark" düğmesi (hak varsa parlar). Günde 1 ücretsiz çevirme (gece yarısı yenilenir, telefonda tutulur). 8 dilim (genişlik = olasılık): +2 parça ×2 (%20'şer), +3 parça (%14), +5 parça (%8), tekrar çevir (%10), pas (%10), Mumya maskesi (%12), Shogun maskesi (%6). Parça dilimleri dışındaki her çevirme +1 parça verir. Kazanılan maskenin dilimi o oyuncunun çarkından kalkar: yerine sıradaki çarka özel maske gelir, kalmadıysa +3 parça olur. Çark renkleri seçili arenaya uyar. Satın alınan çevirmeler ileride aynı hak sayacına eklenecek.
- **Dükkan** (çark ekranında): parçayla alınan kalıcı maskeler: Beyaz oni, Kitsune, Kız maskesi (Noh), Hannya, Vampir (Mumya çarka taşındı). Fiyatlar kademeli: Kız maskesi 4, Hannya 7, Kitsune 10, Vampir 13, Beyaz oni 16 parça (ilk maske ~2 günde). Maskeler büyük çizilir ve her birinin kıl payı çemberine kadar uzanan kendi aurası var (mermi yaklaşınca parlar). Çarka özel Shogun: siyah lake miğfer ve boynuzlar, kızıl yüz plakası; arenanın renginde kenar ışığı (karanlık maplerde de seçilir), etrafında dönen iki büyük katana; kıl payında katanalar parlar; ölünce maske ekranı kaplayacak kadar büyür, ekran kararır, iki dev çapraz katana kesiği tüm ekranı biçer, maske dört büyük parçaya ve kıymıklara ayrılıp her yöne savrulur. Her maskenin kendine özel ölümü var: Beyaz oni ortadan ikiye ayrılır, Kitsune patlar, Kız maskesi çatlayıp dağılır, Hannya yanıp kora döner, Mumya'nın sargıları çözülür, Vampir yarasalara dönüşür. Dolap'ta "Özel maskeler" bölümü.
- **En iyi 3** tablosu: ana ekranda Dolap/İstatistik/Çark'ın altında herkesin gördüğü kutu. Her cihazın en iyi skoru sayılır; isim + skor, altın/gümüş/bronz. İlk 3'te değilsen altta "Sen: N. sıra · X sn". Engellenen cihazlar ve silinen skorlar görünmez. Supabase'de `top3()` fonksiyonu gerekir (supabase/ilk3.sql, ali çalıştırır); fonksiyon yoksa kutu gizli kalır.
- Derin uzay ve Lav mermilerinin kuyrukları kısaltıldı ve soluklaştırıldı (arkadaşlar dikkat dağıttığını söyledi); tamamen kaldırılmadı ki mermiler hareketsiz görünmesin
- 11 Aralık akşamı ek (ali hemen yayınlattı): Mumya sargıları Shogun katanaları gibi yavaş ve yumuşak dönüyor; ölünce önce hafif büyüyüp sonra sargıları çözülüyor

### 7 Aralık 2026 (ilk sürüm sonrası düzeltmeler)
- Açılış animasyonu (silikten netleşme)
- Duraklatıp dönünce nokta yerinde kalıyor
- Hile koruması: sunucu kontrolü, 150 sn sınırı
- Skor gönderimi sağlamlaştırıldı (gönderilemeyen skor tekrar denenir)
- Admin: cihaz kodları, sil, engelle, şüpheli, reddedilen skorlar
