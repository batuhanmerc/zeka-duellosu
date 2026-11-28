# Zeka Düellosu

İki kişilik, canlı sayısal ve sözel mantık yarışması. Telefonun ana ekranına uygulama gibi eklenebilir.

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Oyunun tamamı. En üstteki `FIREBASE_CONFIG` bölümünü doldurman gerekiyor. |
| `manifest.json` | Ana ekrana eklenince adı, simgesi ve tam ekran açılması |
| `sw.js` | Uygulama dosyalarını önbelleğe alır |
| `icon-*.png`, `apple-touch-icon.png` | Uygulama simgeleri |
| `database.rules.json` | Firebase veritabanı güvenlik kuralları |

## 1. Firebase kurulumu (bir kez, yaklaşık 5 dakika)

1. https://console.firebase.google.com adresine Google hesabınla gir. **Proje oluştur** de, adını `zeka-duellosu` koy (Google Analytics gerekmez).
2. Sol menüden **Build → Realtime Database → Create Database**. Konum olarak `europe-west1` seç, **Start in locked mode** ile oluştur.
3. Aynı sayfada **Rules** sekmesine geç. `database.rules.json` dosyasının içeriğini yapıştır ve **Publish** de.
4. Proje ana sayfasında **</>** (Web) simgesine bas, uygulamayı kaydet (Hosting kutusunu işaretleme).
5. Gösterilen `firebaseConfig` içindeki `apiKey`, `authDomain`, `databaseURL`, `projectId` ve `appId` değerlerini `index.html` dosyasındaki `FIREBASE_CONFIG` bölümüne yapıştır. `databaseURL` görünmüyorsa Realtime Database sayfasının üstündeki `https://...firebasedatabase.app` adresini kopyala.

Firebase `apiKey` değeri gizli bir şifre değildir, web uygulamalarında herkese açık durur. Veritabanına kimin ne yazabileceğini adım 3'teki kurallar belirler.

## 2. GitHub Pages'te yayınlama

1. GitHub'da **New repository** ile `zeka-duellosu` adında **Public** bir depo oluştur.
2. **Add file → Upload files** ile bu klasördeki bütün dosyaları yükle ve **Commit** de.
3. **Settings → Pages** bölümünde Source olarak **Deploy from a branch**, branch olarak **main** ve **/(root)** seç, **Save** de.
4. 1–2 dakika sonra oyun şu adreste açılır: `https://batuhanmerc.github.io/zeka-duellosu/`

## 3. Telefona kurma

- **iPhone:** Linki **Safari**'de aç, alttaki Paylaş düğmesine dokun, **Ana Ekrana Ekle**'yi seç.
- **Android:** Linki Chrome'da aç, menüden **Ana ekrana ekle** ya da **Uygulamayı yükle**'yi seç.

## Güncelleme

`index.html` dosyasını değiştirip GitHub'a tekrar yüklediğinde telefonlardaki uygulama da güncellenir. Bazen uygulamayı bir kez kapatıp açmak gerekir.
