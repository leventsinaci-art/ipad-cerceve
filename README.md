# iPad Çerçeve (Rev08)

Eski iPad (iOS 12) için saat, hava durumu, fotoğraf çerçevesi, mutfak ve müzik paneli.
Bu sürüm sunucu gerektirmez: GitHub Pages üzerinden açılır, fotoğraflar `foto/` klasöründen okunur.

iPad'de Safari ile şu adresi açın ve "Ana Ekrana Ekle" deyin:

https://leventsinaci-art.github.io/ipad-cerceve/

Fotoğraf eklemek için `foto/` klasörüne yükleme yapın (Add file → Upload files). Bir veya iki dakika sonra çerçevede görünür.

## Şifre

Fotoğraflar ve videolar `FOTO_HAZIRLA.bat` ile AES-256 ile şifrelenerek yüklenir; çerçeve açılırken şifre sorulur.
Şifreyi bilmeyen biri `foto/` klasöründeki dosyaları açamaz. Şifre unutulursa dosyalar geri getirilemez.
