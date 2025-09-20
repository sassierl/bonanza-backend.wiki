Ce document décrit l'architecture du projet.

```
bonanza-backend/
  src/
    game/             # logique du jeu
      Joueur.js
      Carte.js
      Jeu.js
      ...
    api/              # ton serveur Express
      routes/
        joueurs.js
        parties.js
      server.js
  test/               # tests unitaires
    jeu.test.js
    joueur.test.js
  package.json
```