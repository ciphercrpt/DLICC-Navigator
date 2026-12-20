DLICC Navigator - hosting on GitHub Pages
1. Create a new public repository on github.com (e.g. dlicc-navigator).
2. Upload ALL files in this folder to the root of the repo (index.html, data.json, snapshot.json, fav.svg).
3. Repo > Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root). Save.
4. After a minute your site is live at https://YOUR-USERNAME.github.io/dlicc-navigator/
Notes:
- Names, building shapes and map labels come from snapshot.json (a copy of what you saved in Claude on 20 Dec 2026). To update, ask Claude for a fresh snapshot.json and replace the file.
- Edit mode only works inside Claude (it needs your Claude login). Friends see the map read-only.
- Live location sharing and chat need your Firebase config pasted into FBCFG in index.html (search for FBCFG). Until then the Share panel says sharing is not switched on.
- Location only works over https (GitHub Pages is https).
