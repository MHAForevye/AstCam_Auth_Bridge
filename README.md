# AstCam FOREVYE ID dönüş köprüsü

Bu depo yalnızca AstCam Android uygulamasının FOREVYE ID girişinden uygulamaya dönmesini sağlayan GitHub Pages sayfasını barındırır.

## GitHub kurulumu

1. `mhaforevye` GitHub hesabında tam olarak `astcam-auth` adlı **Public** depo oluştur.
2. Bu ZIP içindeki `index.html` ve `README.md` dosyalarını deponun en üst seviyesine (root) yükle. `astcam-auth/` adlı alt klasör oluşturma. ZIP dosyasını olduğu gibi depoya yükleme.
3. Depoda **Settings → Pages** bölümünü aç.
4. **Build and deployment → Deploy from a branch** seç.
5. Branch olarak `main`, klasör olarak `/(root)` seçip kaydet.
6. Yayınlandıktan sonra adres şu olmalı: https://mhaforevye.github.io/astcam-auth/

## Depo kökünde beklenen yapı

```text
astcam-auth/  (GitHub depo adı)
├── index.html
└── README.md
```

Bu depo için başka uygulama kaynak kodu, API anahtarı, özel imza anahtarı, parola veya Android dosyası ekleme. Sayfa yalnızca FOREVYE ID'nin tek kullanımlık `code` ve `state` değerlerini `astcam://auth` bağlantısıyla AstCam'e aktarır.
