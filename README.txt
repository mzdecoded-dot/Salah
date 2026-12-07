SALAH TRACKER - GitHub se APK banane ke steps
=============================================

1. GitHub par naya repository banayein (New repository). Public ya Private, dono theek.
2. Repository mein "uploading an existing file" par click karein.
3. Is zip ko extract karein. Folder ke ANDAR ki saari cheezein select karein
   (www, assets, .github, package.json, capacitor.config.json, debug.keystore)
   aur GitHub ke page par drag kar dein. Folder khud drag na karein, uske andar ki cheezein karein.
4. Neeche "Commit changes" dabayein.
5. Upar "Actions" tab kholein. "Build APK" chalta nazar aaye ga (takreeban 5-8 minute).
6. Green tick aane par us run par click karein, neeche "Artifacts" mein
   "Salah-Tracker-APK" download karein, zip extract karein, app-debug.apk phone mein install karein.

Zaroori baatein
- Agar ".github" folder upload na ho (kabhi kabhi hidden folder drag nahi hota):
  GitHub mein Add file > Create new file, naam likhein:  .github/workflows/build-apk.yml
  aur is zip wali build-apk.yml file ka content paste kar dein.
- Dobara build karna ho to Actions > Build APK > Run workflow.
- App ka data phone mein hi save hota hai. Naya APK purane ke upar install karein (uninstall na karein),
  warna data chala jata hai. Pehle Settings se backup export kar lein.
- Naya HTML update karna ho to sirf www/index.html replace karein (GitHub mein file kholein > edit/upload).

Made by Muhammad Mudassar
