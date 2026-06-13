# Carbon Tracker

Aplikasi pelacak emisi karbon berbasis GPS.

## 🚀 Deploy ke Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
# Edit .firebaserc — ganti project ID dengan punyamu
firebase deploy
```

## 📦 Push ke GitHub

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/carbon-tracker.git
git push -u origin main
```

## ⚠️ Catatan

- GPS hanya bekerja di **HTTPS** atau **localhost**, tidak di `file://`.
- Setelah deploy ke Firebase, GPS akan otomatis berfungsi.
