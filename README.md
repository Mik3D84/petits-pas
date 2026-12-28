# Petits Pas – Routine & activités pour enfant TDAH

Langues : français, anglais, portugais du Brésil (sélecteur en haut à droite ; détection automatique). Textes dans `i18n.js`.

Un seul code (HTML/JS, sans dépendance) pour deux versions :

## 1. Application web installable (PWA)
Hébergez le dossier sur un site HTTPS (GitHub Pages, Netlify…). Sur Android, ouvrez-le dans Chrome puis
menu ⋮ → « Installer l'application ». Fonctionne hors ligne (sw.js).
Test local : `python3 -m http.server 8765` puis http://localhost:8765

## 2. Application Android (APK) avec Capacitor
- Automatique : poussez le dossier sur GitHub ; l'action « APK Android » produit `petits-pas-apk` (onglet Actions → Artifacts).
- Manuel (PC x86_64 avec Node 24+, JDK 21, Android Studio) :
  ```
  npm install
  npm run build
  npx cap add android
  npx cap sync android
  npx cap open android   # puis Build > Build APK
  ```
Après chaque modification de index.html : `npm run android`.
Si vous ajoutez des pictogrammes, ajoutez-les aussi à la liste de `sw.js` et changez `petitspas-v1` en `v2`.

## Spécificités Android
- Lecture vocale : plugin natif @capacitor-community/text-to-speech (la synthèse web n'est pas fiable dans la WebView Android).
- Données (routines, étoiles, code parent) : stockage local de l'appareil.

Pictogrammes : Sergio Palao, ARASAAC (Gouvernement d'Aragon), licence CC BY-NC-SA – usage non commercial.

## Signature et Play Store
La compilation GitHub produit `petits-pas-play-store` : `petits-pas.aab` (à envoyer sur la Play Console)
et `petits-pas-release.apk` (signé, installable). La clé de publication est stockée dans les secrets
GitHub `ANDROID_KEYSTORE_BASE64` / `ANDROID_KEYSTORE_PASSWORD`. Ne jamais l'ajouter au dépôt.
Le numéro de version (versionCode) augmente automatiquement à chaque compilation ;
changez `version` dans package.json pour le nom de version affiché.
