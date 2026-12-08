# Hotel Kandil Android App (Kotlin + GitHub Actions)

Ye app aapki website ko safe WebView me kholta hai. Website Netlify par update karte rahoge to app me apne aap
naya menu dikhega, APK dobara banane ki zarurat nahi.

## Setup (ek baar)

### 1. Website URL daalo
`gradle.properties` kholo aur ye line badlo:

    siteUrl=https://apni-site.netlify.app/

(Jab tak ye nahi badlte, build jaan-boojh kar fail hota hai, taaki galat APK na bane.)

### 2. Signing key banao (ek baar, bahut zaruri)
Isse har naya APK purane ke upar install (update) ho pata hai. **Is `.jks` file ko kho mat, kisi ko mat bhejo,
aur GitHub repo me mat daalo.**

    keytool -genkeypair -v -keystore hotel-kandil.jks -alias kandil -keyalg RSA -keysize 2048 -validity 10000

Fir file ko text me badlo:

    Linux/Windows(Git Bash):  base64 -w0 hotel-kandil.jks
    Mac:                      base64 -i hotel-kandil.jks

GitHub repo > Settings > Secrets and variables > Actions > New repository secret, ye 4 secrets banao:

| Secret            | Value                                   |
|-------------------|-----------------------------------------|
| KEYSTORE_BASE64   | upar wale base64 command ka poora output |
| KEYSTORE_PASSWORD | keytool me jo password diya tha          |
| KEY_ALIAS         | `kandil`                                 |
| KEY_PASSWORD      | wahi password (same rakho)               |

### 3. Push karo
Code ko GitHub repo me push karo (`main` branch). Actions tab me "Build Hotel Kandil APK" chalega (3-5 min).

APK yahan milegi:
- Actions > latest run > Artifacts > `hotel-kandil-apk`
- Releases page par `hotel-kandil.apk` (public link: `https://github.com/<USER>/<REPO>/releases/latest/download/hotel-kandil.apk`)

Public download link ke liye repo **Public** hona chahiye. Private repo me Releases ka link bina login ke nahi khulta,
us case me APK ko website ke `downloads/hotel-kandil.apk` me rakho (website ke README / chat dekho).

## Safety kya-kya hai
- Sirf HTTPS; HTTP band
- App sirf aapki website kholta hai; WhatsApp / call / maps jaise links phone ke apne app me khulte hain
- Koi JavaScript bridge nahi, file access band, mixed content band, SSL error par page nahi khulta
- Koi extra permission nahi (sirf INTERNET), camera / location / mic nahi maangta
- Release APK minify + signed; backup band

## Folder
- `app/src/main/java/com/hotelkandil/app/MainActivity.kt` : poora app code
- `app/src/main/assets/offline.html` : internet na ho to dikhne wala page
- `.github/workflows/build-apk.yml` : GitHub build
