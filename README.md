# Notlar

Telefona kurulabilen, çevrimdışı çalışan not ve hatırlatma uygulaması.

**Uygulama:** https://karadenizmehmet-debug.github.io/notlar/

## Neler yapabilir

- Not ve yapılacaklar listesi (maddeleri işaretle, tamamlananlar alta iner)
- El yazısı not: parmakla ya da kalemle yaz/çiz; renk ve kalınlık paneli, fosforlu kalem, silgi, geri al; resim olarak paylaş
- El yazısını metne çevirme (internet gerekir; Google yazı tanıma hizmeti kullanılır)
- Hatırlatma: tek seferlik ya da her gün, hafta içi, her hafta, her ay, her yıl
- Saati gelince bildirim, titreşim ve tam ekran uyarı; 10 dakika erteleme
- Google Takvim'e ya da `.ics` dosyasıyla telefon takvimine ekleme
- Sesle yazma (Türkçe)
- Renkler, etiketler, sabitleme, arşiv, 30 günlük çöp kutusu
- Arama, ızgara/liste görünümü, açık/koyu tema
- Bulut yedeği: Google hesabıyla giriş, notlar Firebase'de saklanır, her cihazda aynı notlar görünür
- Yedek alma ve yedekten geri yükleme (JSON)

## Telefona kurma

Android'de Chrome ile adresi aç, menüden **Ana ekrana ekle**'yi seç. iPhone'da Safari'de **Paylaş → Ana Ekrana Ekle**.

## Bilmen gerekenler

- **Ayarlar → Bulut → Google ile giriş yap** açıksa notlar buluta da yazılır. Tarayıcı verisi silinse bile tekrar giriş yapınca geri gelir. Giriş yapılmamışsa notlar yalnız bu cihazda durur.
- Web uygulamaları tamamen kapalıyken tam saatinde alarm çalamayabilir. Kaçırılmaması gereken hatırlatmaları hatırlatma penceresindeki **Google Takvim'e ekle** düğmesiyle takvime de ekle.

## Dosyalar

| Dosya | Görev |
| --- | --- |
| `index.html` | Uygulamanın tamamı (arayüz, stil, kod) |
| `sw.js` | Çevrimdışı çalışma ve bildirim tıklamaları |
| `manifest.webmanifest` | Ana ekrana kurulum bilgileri |
| `icons/` | Uygulama simgeleri |
| `firestore.rules` | Firestore güvenlik kuralları (her kullanıcı yalnız kendi notlarını görür) |

## Bulut kurulumu (Firebase)

1. Firebase Console'da proje aç, **Web uygulaması** ekle, `firebaseConfig` nesnesini `index.html` → `FB_CONFIG` satırına yaz.
2. **Authentication → Sign-in method → Google**'ı aç. **Settings → Authorized domains**'e `karadenizmehmet-debug.github.io` ekle.
3. **Firestore Database** oluştur (bölge: `eur3` ya da `europe-west1`). **Rules** sekmesine `firestore.rules` içeriğini yapıştırıp yayınla.

Veri yapısı: `users/{uid}/notes/{notId}` → `{ j: notun JSON hâli, u: son değişiklik zamanı }`.

---

Mehmet Karadeniz, 2026-2027
