# Altyazı Çevirmen

PS5 oyunlarının İngilizce altyazılarını Android TV'de Türkçeye çevirir. Oyun HDMI'dan oynanır; çeviri görüntünün üstünde çıkar.

## İndir

**[AltyaziCevirmen-0.9.7-herkes.apk](https://github.com/onurtpzz/altyazi-cevirmen-indir/raw/main/AltyaziCevirmen-0.9.7-herkes.apk)**

1. Dosyayı TV'ye indir ve aç (USB bellekle ya da TV'deki bir tarayıcıyla).
2. TV sorarsa "bilinmeyen uygulamaları yükle" iznini ver.
3. Uygulamada **Kurulum** sayfasındaki adımları izle.

Yeni sürüm çıkınca uygulama kendisi söyler; **Kurulum > Diğer > Uygulama sürümü**'nden de bakabilirsin.

## Gerekenler

- Android 8 ya da üstü, ARM işlemcili Android TV / Google TV
- PS5 ve TV aynı ağda
- PS5'te açılmış **ikinci bir PSN hesabı** (Remote Play bununla bağlanır; sen ana hesabınla oynarsın)
- İsteğe bağlı: ücretsiz DeepL API anahtarı (daha iyi çeviri)

Girdiğin hesap bilgileri sadece TV'nde durur.

## Kaynak kod ve lisans

Bu sürümün kaynak kodu: [AltyaziCevirmen-0.9.7-kaynak.zip](https://github.com/onurtpzz/altyazi-cevirmen-indir/raw/main/AltyaziCevirmen-0.9.7-kaynak.zip). Lisans: **AGPL-3.0** ([LICENSE](LICENSE)).

- Remote Play motoru: [chiaki-ng](https://github.com/streetpea/chiaki-ng). Yamalar ve derleme betiği kaynak zip'inin içinde.
- Hazır oyun çevirileri ve bazı metin kuralları: [Oyun Çevirmen](https://github.com/ozzinvincible/oyuncevirmen). Çeviriler bu depoda değildir; uygulama onları kendi kaynağından indirir.

İmza anahtarı zip'te yoktur. Kendin derlemek için bir tane oluştur:

```
keytool -genkeypair -keystore app/debug.keystore -storepass android -keypass android -alias androiddebugkey -keyalg RSA -validity 10000 -dname "CN=Android Debug"
./gradlew assembleRelease -Ppaylasim=true
```

Sony ya da PlayStation ile bir ilgisi yoktur.
