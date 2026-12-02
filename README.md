# Flashcards — version 0.1

Application web en français, statique et sans compte. Créer des paquets, modifier les rectos et versos, ajouter une image à chaque face, réviser avec FSRS, imprimer des cartes à plier.

## Essayer sur un ordinateur

Décompresser l'archive. Ouvrir `index.html` dans Edge, Chrome ou Firefox. Pour un fonctionnement plus fiable des modules WebAssembly, utiliser un serveur HTTP local : dans le dossier, lancer `python -m http.server 8000`, puis ouvrir http://localhost:8000. La création, le CSV/JSON et l'impression ne nécessitent aucune bibliothèque distante. Pour FSRS et Anki, les bibliothèques sont chargées depuis un CDN si elles ne sont pas présentes dans `vendor/`.

## Publier sur GitHub Pages

1. Créer un dépôt, branche `main`.
2. Déposer tous les fichiers, y compris les dossiers `vendor` et `.github`.
3. Settings → Pages → Build and deployment → Source : GitHub Actions.
4. Actions → Publier Flashcards → Run workflow (si nécessaire).

Le workflow assemble les bibliothèques open source dans le site publié. Aucun serveur applicatif ni clé API.

## Imprimer en PDF A4

Sélectionner un paquet, onglet Imprimer / PDF. Choisir 4, 6 ou 8 cartes par page. Cliquer sur Imprimer / Enregistrer en PDF, choisir Enregistrer au format PDF, A4 portrait, échelle 100 %, marges aucune, désactiver les en-têtes et pieds de page. Découper chaque rectangle le long du contour continu, plier sur le trait pointillé et coller les faces dos à dos. Impression sur une seule face du papier.

## Compatibilité et limites

- Anki : import/export APKG historique (schema 11), notes simples, deux champs et un modèle de carte. L'export est un nouveau paquet de cartes sans progression Anki. Import : dans Anki, cocher « Prendre en charge les anciennes versions d’Anki ». Les fichiers modernes compressés (.anki21b), les clozes, les modèles personnalisés, la mise en forme HTML, les sons et les historiques Anki ne sont pas reproduits. Une image par face est conservée parmi les images supportées. Une carte complexe peut être ignorée.
- FSRS : moteur officiel ts-fsrs 5.3.2, paramètres par défaut, rétention réglable. Les dates, états et journaux sont conservés dans le JSON local ; pas de synchronisation des révisions avec Anki.
- Stockage localStorage : données propres au navigateur et au site, quota limité (notamment images). Exporter le JSON régulièrement. Import JSON ajoute des paquets plutôt que de remplacer les existants.
- CSV/TSV : deux colonnes texte, sans images ni historique. Les virgules, points-virgules et tabulations sont acceptés.
- Le paquet Technologie est un exemple modifiable.

## Dépendances

JSZip 3.10.1 (fourni, MIT ou GPLv3), sql.js 1.13.0 (MIT), ts-fsrs 5.3.2 (licence du projet). Les deux dernières nécessitent un téléchargement initial via CDN ou le workflow Pages. Sources : https://github.com/Stuk/jszip ; https://github.com/sql-js/sql.js ; https://github.com/open-spaced-repetition/ts-fsrs. Documentation Anki : https://docs.ankiweb.net/exporting.html.

Les fichiers de l'application sont sous licence MIT (voir LICENSE). Les dépendances conservent leurs licences respectives.
