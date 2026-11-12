# Servis Rotası – PWA

Düzenli saha servis ziyaretleri için aylık rota planlayıcı. Telefona uygulama gibi kurulur, internet yokken de çalışır. Veriler yalnızca kullanıcının kendi cihazında saklanır.

## Dosyalar

| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın tamamı (arayüz + plan hesabı) |
| `manifest.webmanifest` | Ana ekrana ekleme bilgileri (ad, ikon, renk) |
| `sw.js` | Çevrimdışı çalışma (service worker) |
| `icons/` | Uygulama ikonları |
| `fonts/`, `vendor/` | Yazı tipleri ve Excel modülü (internetsiz çalışsın diye uygulamayla birlikte) |

## Yayınlama

PWA'nın çalışması için **https** adresli bir yerde yayınlanması gerekir. İki ücretsiz yol:

### A) Netlify (en kolayı, 5 dakika)
1. https://app.netlify.com adresinde ücretsiz hesap açın.
2. "Add new site → Deploy manually" seçin.
3. Bu klasörü (zip'ten çıkarılmış hâliyle) sayfaya sürükleyip bırakın.
4. Size `xxxx.netlify.app` gibi bir adres verilir. "Site configuration → Change site name" ile adı `servisrotasi` gibi yapabilirsiniz.

### B) GitHub Pages
1. GitHub'da yeni bir **public** depo açın (ör. `servis-rotasi`).
2. "Add file → Upload files" ile bu klasördeki tüm dosya ve klasörleri yükleyin.
3. Settings → Pages → Branch: `main`, klasör: `/ (root)` → Save.
4. Birkaç dakika sonra `https://KULLANICIADI.github.io/servis-rotasi/` adresinde yayında olur.

## Geri bildirim formunu açma (bir kez)

Uygulamadaki "Geri bildirim" düğmesi Netlify'ın ücretsiz form özelliğini kullanır.
1. Netlify'da projenize girin → **Forms** (ya da Project configuration → Forms).
2. **Enable form detection** (form algılamayı aç) düğmesine basın.
3. Zip'i **bir kez daha yükleyin** (algılama yükleme sırasında yapılır).
4. Forms sayfasında `geri-bildirim` formu görünür; gelen mesajlar burada listelenir.
5. E-posta almak için: Forms → **Form notifications** → Add notification → Email notification.

Form algılama kapalıyken gönderilen mesajlar kullanıcının cihazında bekler ve sonraki açılışlarda tekrar gönderilmeye çalışılır.

## Güncelleme yayınlarken

`sw.js` dosyasının en üstündeki `VERSION` değerini ve `index.html` içindeki `APP_VERSION` değerini artırın (ör. `v1.0.0` → `v1.0.1`). Açık olan uygulamalarda "Yeni sürüm hazır – Güncelle" uyarısı çıkar.

## Bilgisayarda kullanma

- **Yayınladıysanız:** Adresi Chrome ya da Edge'de açın. Adres çubuğunun sağındaki "Yükle" simgesine basarsanız bilgisayarda da ayrı bir pencerede, uygulama gibi açılır (Başlat menüsünde / masaüstünde kısayolu olur).
- **Yayınlamadan:** Zip'i bir klasöre çıkarın ve `index.html` dosyasına çift tıklayın. Tarayıcıda açılır, internet gerekmez. Bu modda veriler o tarayıcıda, o klasöre bağlı saklanır: klasörü taşımadan önce Ayarlar → Yedek al yapın.
- Telefonla bilgisayar arasında veri aktarmak için: bir cihazda **Yedek al**, diğerinde **Yedekten yükle**.

## Telefona kurma

- **Android (Chrome):** Adresi açın → uygulamadaki "Uygulamayı yükle" düğmesi ya da menü → "Ana ekrana ekle".
- **iPhone (Safari):** Adresi açın → alttaki Paylaş düğmesi → "Ana Ekrana Ekle".

## Excel'den içe aktarma sütunları

Firma · Konum · Ayda ziyaret (1/2/4) · Süre (dk) · Yetkili · Telefon · E-posta · Adres — yalnızca ilk iki sütun zorunludur.

## Servis formları

Fotoğraf ve PDF'ler cihazın tarayıcı depolamasında (IndexedDB) tutulur; fotoğraflar en fazla 2000 piksele küçültülür. "Yedek al" varsayılan olarak formları da yedeğe ekler.

## Bilinen sınırlar (bu sürüm)

- Kullanıcı hesabı yok; veriler cihazda. Telefon değişince "Ayarlar → Yedek al / Yedekten yükle" kullanılır.
- Yol süreleri mesafeden tahmin edilir (trafik dahil değil).
