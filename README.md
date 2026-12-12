<img src="assets/icon.svg" width="64" height="64" alt="">

# 🎤 Duel Musical — Soirée Tubes

Tournoi de tubes pour les soirées, inspiré des vidéos « LES HITS DES ANNÉES 90-2000 » : deux tubes s'affrontent, on lance le clip, on vote, jusqu'au tube de la soirée.

- **Site** : https://mrthomaslef.github.io/duel-musical/
- 128 clips officiels YouTube : Hits 90-2000 (64), Années 80 (32), Années 2010 (32), ou tout mélangé.
- Tournoi de 8, 16, 32 ou 64 tubes, annulation du dernier vote, pile ou face, podium + partage.
- **Caster depuis l'iPhone** : recopie de l'écran AirPlay (clip lu dans la page) ou appli YouTube → Chromecast.
- PWA hors-ligne (`data/embedded_data.js`), reprise du tournoi en cours.

Ajouter des tubes : éditer `data/songs.json` puis régénérer `data/embedded_data.js` (`window.DUEL_DATA = …`).
