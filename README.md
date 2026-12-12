<img src="assets/icon.svg" width="64" height="64" alt="">

# 🎤 Duel Musical — Soirée Tubes

Tournoi de tubes pour les soirées, inspiré des vidéos « LES HITS DES ANNÉES 90-2000 » : deux tubes s'affrontent, on lance le clip, on vote, jusqu'au tube de la soirée.

- **Site** : https://mrthomaslef.github.io/duel-musical/
- 302 clips officiels YouTube : Hits 90-2000 (110), Années 80 (48), Années 2010 (48), Rap FR (32), Génériques dessins animés (32), Disco & années 70 (32), ou tout mélangé.
- **Joueurs** : chacun vote à chaque duel, la majorité l’emporte, un point quand on vote comme le groupe → classement final (🎯 le plus dans le mood, 😈 le rebelle).
- **Paysage** : tout l’écran du duel tient sur un iPhone couché (recopie AirPlay), clip en plein écran avec bascule vers l’autre tube.
- Tournoi de 8, 16, 32 ou 64 tubes, annulation du dernier vote, pile ou face, podium + partage.
- **Caster depuis l'iPhone** : recopie de l'écran AirPlay (clip lu dans la page) ou appli YouTube → Chromecast.
- PWA hors-ligne (`data/embedded_data.js`), reprise du tournoi en cours.

Ajouter des tubes : éditer `data/songs.json` puis régénérer `data/embedded_data.js` (`window.DUEL_DATA = …`).
