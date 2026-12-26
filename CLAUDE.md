# vecteur-largage — consignes pour Claude

Appli web (PWA, sans serveur ni compilation) qui calcule le vecteur de largage d'un avion de parachutisme : centre de la DZ, PRV, axe face au vent ou imposé par la zone, nombre de sorties et intervalle, zone de relaxation, vents en ligne, PDF.
En ligne : https://henrinls.github.io/vecteur-largage/ (GitHub Pages, branche main). Auteur et utilisateur : Henri. Textes de l'appli et commentaires en français.

Ce fichier est la mémoire du projet : y ajouter chaque règle donnée par Henri et chaque piège rencontré. Le dépôt est **public** : jamais de jeton, de mot de passe ni d'information personnelle, ici ou ailleurs.

## Début de session
1. Travailler dans le dossier de l'appli, sous-dossier `vecteur-largage/vecteur-largage` (le cloner là s'il n'y est pas), jamais dans un dossier temporaire. Ne pas toucher aux autres fichiers d'Henri à côté.
2. `git status`, `git pull`, puis lire ce fichier. Modifications non commitées : le dire à Henri avant de continuer.
3. Copie temporaire trouvée : vérifier que tout y est commité et poussé ; ne la supprimer qu'avec l'accord d'Henri.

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

## Publier une version
1. Numéro : 3e chiffre = correction ; 2e = nouvelle fonction ou ergonomie visible ; 1er = refonte.
2. Changer `VERSION` (app.js), `APP_CACHE` (sw.js, `vl-app-v…`) et tous les `?v=` (index.html, 17 lignes). Avec A = ancien et N = nouveau numéro :
   `A=0.32.0 N=X.Y.Z; perl -pi -e "s/(\?v=|VERSION = '|vl-app-v)\Q$A\E/\${1}$N/g" index.html sw.js app.js; grep -c "?v=$N" index.html`
3. Nouveau fichier JS : dans index.html (avec `?v=`) **et** dans `APP_FILES` de sw.js.
4. `node --check` sur chaque JS modifié (node n'est pas installé sur le Mac : prendre celui de Playwright, `playwright/driver/node`).
5. Essai dans un navigateur sans écran (Playwright, installé dans un dossier jetable, avec le Chrome du Mac), format téléphone, service worker bloqué, prévision simulée : comparer avant / après et relever les erreurs JS. Pas de banc d'essai dans ce dépôt.
6. Commit « vX.Y.Z : … », push sur main (accès GitHub dans le trousseau). Push refusé : le jeton a sans doute expiré, le dire à Henri, ne jamais lui demander de le coller.
7. Vérifier la publication (gh n'est pas installé) : `curl -s "https://api.github.com/repos/henrinls/vecteur-largage/actions/runs?per_page=1" | grep -E '"(head_sha|status|conclusion)"'`, puis le numéro dans `app.js` en ligne.
8. Dire à Henri : la version, ce qui a changé, la cause du bug, ce que Claude a choisi lui-même, ce qui n'a pas pu être testé.

## Fichiers communs aux applis carte (comparés le 26/12/2026)
Applis : vecteur-largage, trace-isv, setup-psv, prepo-pa (dépôts henrinls/…).
- Identiques dans les 4 : clubs.js, lpmove.js, mypos.js, terrain.js, tiles.js, undo.js, windpick.js, wmm.js.
- fonds.js : identique à setup-psv et prepo-pa ; trace-isv a une ligne à elle (message « Pose d'abord la ZMT… »).
- pdfview.js : identique à setup-psv et prepo-pa ; trace-isv a sa version (`saSrc`, appli autonome).
- geo.js : identique à trace-isv et prepo-pa ; setup-psv a la sienne (`turnGeom`).
- showmenu.js, bgfiles.js : identiques à setup-psv et prepo-pa ; absents de trace-isv.

Fichier commun à modifier : le faire seulement ici, puis donner à Henri le texte exact à coller dans les sessions des autres applis. Ne jamais modifier le dépôt d'une autre appli.

**Différence voulue avec trace-isv, à ne pas aligner** : ici, la prévision d'un vecteur non gardé se retélécharge toute seule au bout d'une heure (`ensureWx`), au retour sur l'appli, au retour du réseau ou à l'ouverture d'une zone. Celle d'un vecteur gardé (`holdWx`) reste figée jusqu'à « Maintenant » ou un changement de date ou d'heure.

## Vocabulaire
- **PRV** = point de rendez-vous (1, 2 ou 4). **Centre de la DZ** = verticale du terrain.
- **Vecteur** : du **vert** (première sortie) au **rouge** (dernière). « Vert 1,0 avant · décalé 0,2 N » = position du vert par rapport à la verticale, en nautiques, sans l'unité ; « plein axe » si l'axe passe dessus.
- **Zone de relaxation** : trait plein cyan = sans les 15 s perpendiculaires (ici c'est un vrai cercle, contrairement à trace-isv) ; pointillés = zone réelle, avec les 15 s.
- **Ouverture haute des derniers** : prolongation en pointillé noir du vecteur (trait rouge si elle le raccourcirait).
- « Vect. auto », « ⇅ Sens », « PRV auto », « Garder ce vecteur ». Onglets **Paramètres** et **Zones**.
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

## Manière de travailler avec Henri
- En français, franc et bref ; commentaires d'abord, livrable en dernier. Il dicte : corriger la dictée sans le dire.
- S'il veut seulement discuter : pas de code.
- Une valeur arbitraire va dans les Paramètres de l'appli, pas en dur.
- Bug vu en passant : le corriger et le dire.
- Question ou arbitrage : toujours un questionnaire à boutons (outil `AskUserQuestion`), le choix conseillé en premier, jamais une question laissée dans le texte.
