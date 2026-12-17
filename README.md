# TSOME NE NYO · MODULO 9

Application installable sur téléphone, utilisable hors ligne, construite à partir du fichier Excel TABLEAU_GRILLES_MODULO9.xlsx.

Chaque feuille GROUPE 1 à 9 contient 8 blocs. Un bloc = 20 ensembles côte à côte (noms en ligne 2, grilles en A3:DO8 pour le premier bloc). Chaque ensemble porte un nom du type « bloc 1_pivot 10(G1-G2) » : bloc 1, pivot 10, groupe 1 avec le groupe 2, chaque ensemble donnant 6 grilles de 5 numéros : le pivot du groupe avec 5 numéros d'un autre groupe, les 6 grilles étant les 5 numéros pris parmi ces 6. Soit 960 grilles par feuille et 8 640 grilles pour les 9 feuilles. Les feuilles de l'application sont identiques à celles du fichier (59 976 cellules comparées, aucune différence).

L'application permet aussi de saisir le tirage officiel, repère les grilles gagnantes (2 bons ou plus), tient le compteur des blocs (« Sortie de bloc par groupe » : un bloc sort quand au moins une de ses 120 grilles est gagnante), analyse les numéros, importe des tirages, et contient les 49 tirages LOTO Diamant 2026 (N°1298 à N°1346). La section « Bilan, carnet de mises et budget » calcule le coût, les gains et le solde, et tient un carnet par tirage et par bloc : pour chaque tirage, vous cochez les blocs joués (un bloc = 120 grilles = 12 000 F à 100 F la grille), puis l'application affiche pour chaque bloc la mise, les 2, 3, 4 et 5 bons, le gain et le solde, avec le total du tirage. Un budget maximum par tirage et un budget maximum total peuvent être fixés : une mise qui les dépasserait est refusée. Le barème est : grille à 100 F, 2 500 F par paire de numéros gagnants (2 bons = 2 500 F, 3 bons = 7 500 F, 4 bons = 15 000 F, 5 bons = 25 000 F), barème modifiable.

LOME-TOGO · Tel.: +22890399015 · Tel.: +22898708818

## Fichiers (tous au même niveau, sans dossier)

index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon-32.png

## Mise en ligne sur GitHub Pages

1. Sur github.com, créez un dépôt public, par exemple `tsome-modulo9`.
2. « Add file » puis « Upload files », ajoutez les fichiers ci-dessus (au même niveau) puis « Commit changes ».
3. « Settings » puis « Pages » : « Deploy from a branch », branche `main`, dossier `/ (root)`, puis « Save ».
4. Après une à deux minutes, l'adresse apparaît en haut de la page « Pages ».

## Installation sur le téléphone

Ouvrez l'adresse une première fois avec internet, attendez l'affichage complet, puis :

- Android (Chrome) : menu ⋮ puis « Installer l'application ».
- iPhone (Safari) : Partager puis « Sur l'écran d'accueil ».

## Mise à jour

Remplacez `index.html` sur GitHub et changez `tsome9-v8` en `tsome9-v9` dans `sw.js`.

## Données

Tirages, compteurs, carnet de mises, barème et budget restent dans le navigateur du téléphone (clés propres à cette application). Ils ne passent pas d'un appareil à l'autre.

## Si l'icône ne s'affiche pas sur le téléphone

1. Vérifiez que les 5 images (icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon-32.png) sont bien dans le dépôt GitHub, au même niveau que index.html : ouvrez `https://VOTRE-NOM.github.io/tsome-ne-nyo/icon-192.png`, l'image doit s'afficher.
2. Désinstallez l'application du téléphone (appui long sur l'icône, puis « Désinstaller » ou « Supprimer »), videz le cache de Chrome si besoin, rouvrez l'adresse avec internet, puis refaites « Installer l'application ». Android garde l'ancienne icône tant qu'on ne réinstalle pas.
3. Choisissez « Installer l'application » et non « Ajouter à l'écran d'accueil » (qui crée seulement un raccourci).
