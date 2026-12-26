# vecteur-largage — consignes pour Claude

Appli web (PWA, sans serveur ni compilation) qui calcule le vecteur de largage d'un avion de parachutisme : centre de la DZ, PRV, axe face au vent ou imposé par la zone, nombre de sorties et intervalle, zone de relaxation, vents en ligne, PDF.
En ligne : https://henrinls.github.io/vecteur-largage/ (GitHub Pages, branche main). Auteur et utilisateur : Henri. Textes de l'appli et commentaires en français.

Ce fichier porte ce qui est propre à vecteur-largage. Les règles communes aux applis d'Henri (début de session, fichiers communs aux applis carte, étapes pour publier, outils du Mac, manière de travailler avec lui) sont dans le `CLAUDE.md` du dossier « 07-Applis para (conception) » de son Mac, chargé tout seul quand le dépôt est à sa place : `vecteur-largage/vecteur-largage`. Dépôt cloné ailleurs, sans ce fichier : le dire à Henri avant toute modification.
Ajouter ici chaque règle propre à l'appli donnée par Henri et chaque piège rencontré (court, vérifié dans le code). Le dépôt est public : jamais de jeton, de mot de passe ni d'information personnelle.

## Rôle des fichiers
| Fichier | Rôle |
|---|---|
| index.html | page unique ; charge les scripts dans un ordre imposé |
| app.js | toute l'appli (~2 000 lignes) : prévision, calcul (`solve()`), carte, mise en place guidée, tableau des vents, mesure, zones, PDF, export / import |
| geo.js | géométrie locale (`toLocal`, `fromLocal`, graduations) ; le reste vient de prepo-pa et ne sert pas ici |
| wmm.js | déclinaison magnétique (WMM2025, valable jusqu'en 2029) |
| windpick.js | vents en un point choisi sur la carte |
| fonds.js, bgfiles.js, terrain.js, tiles.js | fonds de carte et photos géoréférencées ; import GeoTIFF / MBTiles ; projections ; découpage en tuiles |
| lpmove.js | menu « Déplacer » après un appui long, et place des bandeaux jaunes |
| mypos.js | point bleu, « Ma position » |
| undo.js, showmenu.js, pdfview.js, clubs.js | ↶ ↷ ; menu « Affichage » ; aperçu PDF ; liste des centres |
| sw.js | service worker : cache de l'appli (`APP_CACHE`) et des tuiles (`TILE_CACHE`, même nom que dans app.js, à ne pas renommer : il porte le hors-ligne) |
| vendor/ | Leaflet, leaflet-rotate, jsPDF, pdf.js : ne pas modifier |

Ordre de chargement : tous les modules **avant** app.js, sauf mypos.js et showmenu.js **après**.
Dans le code : `current` = zone ouverte, `sol` = résultat du calcul, `prof` = profil de vent, `profile` = paramètres, `prvs` = les PRV, `dz` = centre de la DZ, `holdWx` = vecteur gardé, `headingOverride` = cap à la main (**vrai**), `axis.mag` = axe imposé (**magnétique**). Données du téléphone : clés `vl.*`.

## Publier une version (ce qui est propre à vecteur-largage)
Les étapes sont dans le `CLAUDE.md` du dossier parent. Ici :
- Numéro : `VERSION` (app.js), `APP_CACHE` (sw.js, `vl-app-v…`) et tous les `?v=` (index.html, 17 lignes). Avec A = ancien et N = nouveau numéro :
  `A=0.32.1 N=X.Y.Z; perl -pi -e "s/(\?v=|VERSION = '|vl-app-v)\Q$A\E/\${1}$N/g" index.html sw.js app.js; grep -c "?v=$N" index.html`
- Pas de banc d'essai dans ce dépôt : essai Playwright, format téléphone, service worker bloqué, prévision simulée, en comparant avant / après et en relevant les erreurs JS.

## Différence voulue avec trace-isv, à ne pas aligner
Ici, la prévision d'un vecteur non gardé se retélécharge toute seule au bout d'une heure (`ensureWx`), au retour sur l'appli, au retour du réseau ou à l'ouverture d'une zone. Celle d'un vecteur gardé (`holdWx`) reste figée jusqu'à « Maintenant » ou un changement de date ou d'heure.
La liste des fichiers communs aux 4 applis carte est dans le `CLAUDE.md` du dossier parent.

## Vocabulaire
- **PRV** = point de rendez-vous (1, 2 ou 4). **Centre de la DZ** = verticale du terrain.
- **Vecteur** : du **vert** (première sortie) au **rouge** (dernière). « Vert 1,0 avant · décalé 0,2 N » = position du vert par rapport à la verticale, en nautiques, sans l'unité ; « plein axe » si l'axe passe dessus.
- **Zone de relaxation** : trait plein cyan = sans les 15 s perpendiculaires (ici c'est un vrai cercle, contrairement à trace-isv) ; pointillés = zone réelle, avec les 15 s.
- **Ouverture haute des derniers** : prolongation en pointillé noir du vecteur (trait rouge si elle le raccourcirait).
- « Vect. auto », « ⇅ Sens », « PRV auto », « Garder ce vecteur ». Onglets **Paramètres** et **Zones**.
- **Cadrage** (⤢ et PDF, `figurePoints`) : le PRV utilisé et le centre de la DZ y sont toujours, même loin du vecteur (choix d'Henri, v0.32.1) ; les autres PRV seulement s'ils sont dans le cercle de relaxation.
- Hauteurs en « m sol » ; largage en FL ou en m sol, la valeur saisie en dernier est gardée. Vitesse avion saisie en badin.

## Règles de calcul à ne pas changer
- **Intervalle entre sorties = séparation ÷ vitesse sol de l'avion le long de l'axe**, arrondi à la seconde au-dessus (`exitsOn`). Ne jamais exiger la séparation pendant la projection (avant la v0.9.1 : 13 s au lieu de 7 s par vent nul).
- **Durée de chute = chute réelle simulée** (`projection`, `fallTime` : accélération du début, ~300 m en 10 s), jamais hauteur ÷ vitesse de chute.
- Ouverture : freinage régulier de la vitesse de chute à la vitesse sous voile, sur la perte à l'ouverture.
- Sous voile : 15 s perpendiculaires à l'axe, du meilleur côté, puis route directe vers le PRV. **Le dernier para ne fait pas les 15 s** : le vecteur s'allonge d'autant, d'un intervalle au plus (`lastExtra`).
- **Arrivée au PRV à 300 m, finesse 2,5** (Vh 10 m/s, Vz 4 m/s) : valeurs par défaut, réglables dans les Paramètres.
- **Pas de marge de sécurité** : option retirée en v0.9.3. `margin` reste dans le code, toujours à 0 ; ne pas la remettre.
- Vecteur = plus long segment de l'axe d'où chacun rejoint le PRV. Déplacé à la main, il est bloqué au bord de la zone.
- Cap : à la main d'abord, sinon axe imposé (dans les deux sens : le plus face au vent), sinon face au vent de largage.
- PRV automatique = le plus au vent (vent moyen du sol à `lowTop`, 300 m par défaut, réglable dans les Paramètres).
- Vitesse badin convertie en vitesse vraie à la hauteur de largage (pression et température prévues).
- **Tous les caps affichés ou saisis sont magnétiques** (`hdg`, `hdgN` ; `hdgAt` pour les vents en un point choisi : déclinaison de ce point) ; géométrie et vents restent en vrai.
- Les paramètres (`PROFILE_KEYS`) sont communs à **toutes** les zones. Importer des zones = ajouter, jamais écraser ; importer des paramètres = remplacer.

## Pièges à ne pas réintroduire
- **Clé de cache de `compute()`** : toute valeur qui change le calcul doit y être. Ce qui est dessiné à partir du calcul suit la même clé (`solKey`), jamais une clé à part (v0.31.3 : la zone de relaxation restait à l'ancien endroit quand on déplaçait le PRV).
- **Bandeau jaune** : `draw()` le remet à jour à chaque redessin, zoom compris. Consigne de l'appli : `setBanner(texte, true)`. Un autre mode (point des vents, photo géoréférencée) garde la sienne : tester `bannerHeld()` avant d'y toucher (v0.31.3 : la consigne disparaissait au zoom, mais le mode prenait toujours l'appui suivant).
- **Champ de saisie dans le bandeau** : ne pas le recréer à chaque redessin, sinon la saisie en cours est perdue.
- **PRV utilisé** : jamais de `setIcon`, qui recrée l'élément (le doigt perd le PRV pendant un glissement) ; basculer la classe `used` sur l'élément.
- **Calque Leaflet retiré puis remis** : son `<path>` est recréé. Comparer l'élément (`vecHit.attachedEl`), jamais de booléen « déjà branché ».
- **Fenêtre à texte variable** : jamais ancrée par le bas, sinon ses boutons bougent sous le doigt quand le texte change. Ancrer en haut (`#jumpBox`), ou en haut et en bas avec défilement intérieur (`#windsBox`). Seuls `#toast` et `#measureBox`, sans bouton, sont ancrés en bas.
- **Rechargement après mise à jour** : il attend qu'aucune question ni aucun travail ne soit en cours (`busyNow()`, v0.31.4). Avant, seule `#dialog` était surveillée : l'appli pouvait se recharger pendant « Nouvelle zone : où ? », un calage de photo ou un import. Nouvelle fenêtre ou tâche à ne pas couper : l'ajouter à `BUSY_WINS` ou à `busyNow()`.
- **PDF** : la figure est redessinée à part (`renderPdfCanvas`). Tout changement de dessin à l'écran se reporte dans le PDF.
- **Nouvel avion** : `AIRCRAFT` et `AC_SHORT` dans app.js, et les deux listes d'index.html.
- Colonne de boutons `#quick` : prendre le bord droit de ses boutons, pas sa largeur (Safari garde celle d'une seule colonne).
- Haut de l'écran sur petit iPhone (375 px) : la colonne de droite (boutons ronds, cartouche du cap) ne rétrécit jamais, c'est le nom de zone à gauche qui se raccourcit (v0.32.0 : ils sortaient de l'écran).
- Rotation du téléphone : attendre la fin avant de recadrer (iOS envoie plusieurs `resize`).
- iPhone : après une saisie, remettre la page en place (`focusout`), sinon les appuis tombent à côté.
- Partage de fichier : jamais de `title` dans `navigator.share` (iOS ajoute un .txt).
- Garder les `?v=` et le `no-cache` de sw.js : sans eux, page et scripts de versions différentes.
- Valeur recalculée toute seule et rangée dans la zone (comme `vector`) : l'ajouter à la liste ignorée d'undo, sinon ↶ « ne fait rien ».
- Élément d'interface changé ou supprimé : chercher (grep) les textes d'aide qui le citent.
