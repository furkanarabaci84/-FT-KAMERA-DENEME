# buddX – Çift kamera testi (bupp!)

Telefonda canlı kamerayla deneme sürümü. Tasarım Figma'daki "TEST – Çift kamera" ekranlarıyla birebir.

## GitHub Pages'te yayınlama
1. GitHub'da yeni bir repo aç (ör. `buddx-cift-kamera`). Public olsun.
2. "Add file → Upload files" ile bu klasördeki **tüm dosyaları** (index.html, icons.js, .png dosyaları, .nojekyll) yükle → Commit.
3. Repo'da **Settings → Pages** → Source: "Deploy from a branch", Branch: `main`, klasör: `/ (root)` → Save.
4. 1–2 dakika sonra adres çıkar: `https://KULLANICIADIN.github.io/buddx-cift-kamera/`
5. Bu adresi telefonda **Safari** (iPhone) ya da **Chrome** (Android) ile aç, "Kamerayı aç"a bas, izin ver.

## Nasıl çalışır
- Telefon izin verirse ön ve arka kamera **aynı anda** canlı açılır, deklanşör ikisini aynı anda çeker.
- iPhone'larda tarayıcı iki kamerayı aynı anda açmaya izin vermez. Bu durumda tek basışta önce arka, hemen ardından ön kamera **otomatik** çekilir (ikinci basış yok).
- Kamera açılamazsa telefonun kamera uygulamasıyla iki adımda çekilir.
- Fotoğraflar hiçbir yere yüklenmez; sadece telefonda, sayfa açıkken durur.

Not: Sayfa `https` üzerinden açılmalı (GitHub Pages zaten https). Dosyayı doğrudan telefonda açarsan kamera çalışmaz.
