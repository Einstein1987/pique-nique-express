# Pique-nique Express : Quiz & Skate

Jeu de révision de physique-chimie pour la 5e : un quiz, puis une course à skate en 3 couloirs.

## Modifier le jeu

Tout est dans `index.html` :

- **Questions** : tableau `NIVEAUX`, en haut du script. Une ligne = question, bonne réponse, deux mauvaises réponses, phrase à retenir.
- **Barème, chrono et vitesse** : `REGLAGES`, juste en dessous.
- **Histoire de départ** : `HISTOIRE`.
- **Classement partagé** : `CLASSEMENT_URL`, adresse du script Google. Vide = classement masqué.

## Autres fichiers

| Fichier | Rôle |
| --- | --- |
| `manifest.json` | Nom, icônes et couleurs de l'application |
| `sw.js` | Jeu hors connexion |
| `confidentialite.html` | Politique de confidentialité, demandée par le Play Store |
| `icones/` | Logo et captures |
| `polices/` | Polices Lilita One et Figtree (licence OFL) |
