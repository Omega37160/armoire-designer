# Armoire Designer — contexte pour Claude Code

Logiciel de conception d'armoires électriques, en français, pour Windows.

## Fichiers
- `ArmoireDesigner.html` : TOUTE l'application (≈285 Ko, HTML/CSS/JS dans un seul fichier, aucune dépendance externe).
- `Lancer_ArmoireDesigner.bat` : ouvre l'app dans Edge/Chrome en mode `--app --start-maximized`.
- `Installer_le_raccourci.vbs`, `ArmoireDesigner.ico`, `Armoire Designer.lnk` : raccourci bureau.
- `icone\` : sources de l'icône « plan technique » (SVG + scripts de rendu Edge headless → .ico, voir LISEZMOI.txt).
  DA « noir et bleu » : accent d'interface `#4d9fff`, bouton principal `#1f6feb`, gris bleutés (fond `#121a25`, en-tête `#0a0f17`).
  Le vert `#3dcd58`/`#2ecc71` est réservé aux états (OK, en marche, voyants, bornes raccordées) et aux dessins d'appareils.
  L'écran de démarrage (`#splash`) reprend ce style : armoire dessinée, portes qui s'ouvrent, équipements posés (~7,6 s).
- `rust\` : coquille Rust (tao + wry/WebView2) + Velopack. `build.ps1 -Version x.y.z [-UpdateUrl …]`
  copie `..\ArmoireDesigner.html` dans `rust\assets\`, compile et produit `Releases\ArmoireDesigner-win-Setup.exe`.
  Données utilisateur dans `%APPDATA%\Armoire Designer` (hors dossier d'installation Velopack).
  Version portable : même code compilé avec `ARMOIRE_PORTABLE=1` (`--target-dir target\portable`) →
  `Releases\ArmoireDesigner-Portable.exe`, données dans `.\ArmoireDesigner-donnees`, pas de mises à jour.
  Runtime MSVC lié en statique (`rust\.cargo\config.toml`, `+crt-static`) : pas besoin de VCRUNTIME140.dll ;
  seul WebView2 (présent sur Windows 10/11 à jour) est requis.
  `vpk pack` refuse une version déjà présente dans `Releases\` : augmenter `-Version`.
  `build.ps1` remplace `const APP_VER='…'` (début du script de ArmoireDesigner.html) par `-Version` dans la copie
  `assets\` ; la version s'affiche dans le titre, le ruban « À propos », l'aide et la page de garde. Mettre APP_VER à jour
  dans le HTML à chaque release (pour la version lancée par le .bat).
  CI : `.github\workflows\release.yml` (tag `v*.*.*` → Release GitHub via `vpk upload github`).
  `build.ps1` doit rester en UTF-8 **avec BOM** (Windows PowerShell 5.1).
  Compilé et empaqueté le 2026-11-21 : Rust 1.100 (rustup, MSVC), wry 0.47.2, tao 0.30.8, rfd 0.15.4, velopack 1.2.161
  (= version de l'outil `vpk`, à garder alignées ; `UpdateCheck::UpdateAvailable` contient un `Box<UpdateInfo>`).
  Sur ce PC, nuget.org n'est pas une source configurée : `dotnet tool … --add-source https://api.nuget.org/v3/index.json`.

## Architecture de ArmoireDesigner.html
- État global `S` = {enc, devs, wires, uid, opts, ducts, door, proj, cabs, cur, custom, prices, margin, links, note, sim},
  sauvegardé dans localStorage (`armoire`, `armoireLib`, `armoirePrices`, `armoireBak`, `armoireHelpSeen`, `armoireTab`).
- Catalogue `CAT`/`ALL` construit par `add(groupe,item)` ; kinds : gv2, gv2p, ic60, lc1d (P7 = 230 VAC, BD = 24 VDC),
  psu, cpu, io, ba, tb (borniers), custom, vfd (ATV12/320/630/650), dr (éléments de porte),
  gl (passe-cloisons `PCE(...)` : `gl` diamètre, `cab`, `use` mot/arr/cmd/ins/net, `cores` ; posés le long du bas/haut
  du coffret `glY`, dessin `glDraw`, props `dest`/`len`/`side`, section « Câbles extérieurs » de `cableCsv`).
  Répartiteurs `REP(...)` (custom, tagp RD) : Ph+N, N, PE, 24V, 0V, 24V/0V.
  Relais de commande Zelio : custom `sub:'rly'` (tagp KA, `coil`, `co` = nb d'inverseurs, bornes t0=A1/b0=A2, x1 en haut,
  x2/x4 en bas ; position des bornes au schéma fixée dans `sterms`, largeur `symW`), embase en accessoire `acc` → `bomRows`.
  Cartes de mesure d'énergie ET 200SP : io + `em:1` (bornes u0..u3 = L1/L2/L3/N en haut, i0..i5 = xS1/xS2 en bas,
  BaseUnit en `acc`) ; restent dans la station (`stations`) mais sont exclues de `plcPlan().ids` → dessinées sur les folios de puissance.
  S7-1500 / ET 200MP (groupe G15, `fam:'1500'`) : cpu (h 147, `eth` ports X1 P1/P2, X2…, acc carte mémoire + rail profilé),
  io (35 mm, voies sur 2 colonnes du connecteur frontal, L+/M = t0/t1 en bas, acc connecteur 40 pts `S15FC`),
  PS 25W/60W = custom (bornes bas), PM 1507 = psu ; dessin 3D commun `s15Draw` ; folio cfg affiche « S7-1500 ».
  Pupitres IHM en façade : entrées `DT` avec `s:'hmi'` + `ref`, `brand`, `fw/fh` (façade), `cw/ch` (découpe), `pw` (W) ;
  `hmiS(t)`, `dty(t)` (hauteur des bornes), `dHalf(t)` (encombrement pour `addDoor`) ; liste « ＋ Pupitre IHM… » (`#dhmi`).
  Pneumatique (kind `pn`, vissée sur le fond, PAS de rail DIN : `pnSnap` pose libre au mm, aimantée au voisin ; `pnFree` place libre
  hors rails/goulottes ; `check` = recouvrement de rectangles) : `pn:'pv'` distributeurs AZ Pneumatica (`fn` 52M/52B/53C/53A/53P/32M,
  `coils` 1–2, `mount` 'mld' = sur embase MLD1 00.071.2 en `acc`, 'inl' = G1/4), `pn:'emb'` embase de réserve, `pn:'frl'` SMC
  AW/AR/AF/AL/VHS/AV tailles 20/30/40 (`ax` = axe des orifices depuis le haut). `pnGroups()` : postes MLD1 côte à côte = panoplie PNx,
  modules SMC de même taille = ensemble FRLx (`pnFrames`, kit plaques d'extrémité / entretoises Y…00T dans `bomRows`).
  Bobines Ø22 `PNCOIL` (choix `d.coil`, bornes t#=1, b#=2, g#=PE ; 2e bobine = 12 en bas), ajoutées à `bomRows` avec connecteur.
  `pnOnly(d)` (sans bobine, ou passe-cloison `use:'pn'` KQ2E) exclu du schéma (`schDevs`, `schRows`) ; symbole `pnSymX`/`pnFn`.
  Simulation : bobines dans `bindings` (`c` = n° de bobine), `SIM.vpos` = position 14/12/0 (mémoire bistable).
  Tuyauterie d'air `S.tubes` [{id,a:{dev,p},b:{dev,p},d (Ø mm),col (`TCOL`),label,m (point de passage)}] (par coffret) :
  orifices `aports(d)` (pv 4/2 [+1 en ligne], '1' sur le 1er poste d'une panoplie, FRL in/out aux extrémités via `pnNb`,
  passe-cloison `use:'pn'` 'a'), tracé Bézier `tubeGeo` PAR-DESSUS les équipements (jamais dans les goulottes), `drawTubes`,
  mode `tubeMode` (bouton `#btube`, Ø `#tdia`, `portClick`, `tpend`), sélection `selT`/`tSel()`, `startTubeDrag`, `renderTubeProps`,
  `tubeBom` (couronnes TU…-20, raccords KQ2H, tés KQ2T), `tubeChecks`, `tPress()` (orifices sous pression en simulation).
  Relais de sécurité Pilz PNOZ / Dold Safemaster : custom `sub:'srly'` (tagp KS, `SRL(...)`). Bobines `rly` pilotées par la simulation (`bindings`).
  Contacts auxiliaires TeSys GV (gv2/gv2p) : `GVAUX` (contacts [haut,bas,type no/nc/fno/fnc], `s:1` = latéral gauche).
  `d.aux` = bloc frontal GVAE1/11/20 (bornes x0/x1-y0/y1, largeur inchangée) ; `d.auxs` = bloc latéral GVAN11/20 ou GVAD…
  (bornes x2/x3-y2/y3, `GVSW`=9 mm à gauche de d.x : `gvLW(d)` dans `snap`/`check`, `gvMakeRoom` décale les voisins ;
  `migS` migre les GVAD posés en frontal en 1.0.17). `gvAux(d)` = liste [{i,c,side,k}] ; contacts au
  schéma dans `symbol()`, `bomRows`, entrées automate via `bindings` (`k:'aux'`), `d.trip` = déclenché en simulation.
  Catalogue : groupe `GAUX` (`auxPal`, cartes `data-ref="aux:GVAE11"`, hors `ALL`) ; dépôt/double-clic → `dropGvAux` → `setGvAux`.
  Borniers PTTBS 2 niveaux (tb `lv:2`, var 'mtb' = fusible + couteau, 'og' = simple) : bornes centrées dans la longueur,
  `TBY` = [14 (niveau 1 orange, t0/b0), 4.2 (niveau 2 vert, t1/b1)] depuis chaque extrémité ; dessin `tbDraw2`. Barrettes
  `d.jb` = [niv1,niv2] vers la voisine accolée `tbRight(d)` ; `tbBridges()` (unions dans `netsMap` et le schéma), `tbBridgeSvg`
  (calque après les équipements, `TBJY`), `tbChains` → ponts « FBS n-5 / n-3,5 » dans `bomRows`, `tbBridgeSel(l,v)` (sélection
  multiple). Fusible MTB `d.fuse` (`TBFUSE`) : texte du levier, « F 2 A » au schéma, folio bornier, `FUS-5x20-T…` en nomenclature.
  Cartes à plusieurs bornes par voie : `pl` (libellés, voie j = bornes k où k % nb voies = j) → `pinsOf(it)`, `chPins(it,j)`, `pinCh(it,k)` ;
  AI 8xI 6ES7134-6GF00 (I0+…I7+, I0−…I7−), AQ 4xU/I 6ES7135-6HD00 (Q0+…Q3+, Q0−…Q3−), 4 voies par folio analogique.
  Bornier automatique (`ioTbRule`, `ioAutoTB(d)`, `tbSpot`, `TBAUTO`='3210405') : à la pose d'une carte par l'utilisateur
  (`place(ref,{…,user:1})`, `schPlace`) ; DI/AI → vert (t1) + orange ponté, DQ → orange (t0) + vert ponté, AQ → Q+ orange / Q− vert ;
  câbles 0,75 mm², + bleu foncé / − blanc. Bornier numéroté : `d.tag`=XDI-n commun, `d.tn`=n° → libellés n.H / n.B (`terms`),
  `tbFirst`, `tbNumber`, `tbNextName`, `bornStrips` sépare par nom. Folio module (`plcFolio`) : `chain(pin)` suit carte → bornier
  → 1 appareil terrain → bornier, barrettes = barre de potentiel (`buses`, alimentation en renvoi).
  Composants perso (`openEditor`) : `tp` = {t#/b#:[x,y,Ø]} mm depuis le coin haut-gauche (glisser dans l'aperçu, « Sur 2 lignes »),
  `tr` = Ø par défaut ; appliqués dans `terms` (custom). Symbole dessiné `sym` = {w, els:[l/r/c/t, g = groupe], tx:{id:x}} :
  `symEls` dans `symbol()`, `symW`, `sterms` ; onglet « ✏ Symbole au schéma » (outils, modèles `TPL`, grille 2,5).
  Filtre d'affichage des câbles : `O().hideT` (types masqués), bouton `#bwflt`, `wfltSync`, appliqué dans `drawWires`.
  Stations : `renderGroupProps` → `renderStationProps(st)` si la sélection = une station (`stModRow`, `stAct` l/r/x/e/d,
  « Remplacer par… »). `stSolo` = carte sélectionnée seule (double-clic détecté par `stLast` dans le pointerdown de capture, ou
  Alt+clic) ; `startDrag` resserre la station quand la carte en sort. `snap` arrondit au 0,1 mm (bornes de 5,2 mm).
  Variantes : ic60 + `sw:1` = interrupteur iSW (pas de déclencheur) ; lc1d + `mod:1,poles` = contacteur modulaire iCT
  (bobine toujours t3/b3, 4e pôle = t4/b4) ; custom + `sub` ('lrd','prd','ipc') = dessin dédié ; vfd + `in1` = entrée 1~.
  Préfixes de repère : `TAGP` par kind, ou `tagp` sur l'article. Groupes du catalogue fermés par défaut (`PALOPEN`).
- Rails DIN : automatiques (`railsAuto`, pas `S.enc.pitch`, pleine largeur) tant que `S.rails` n'existe pas ; sinon
  `S.rails` = [{id,y,x1,x2}] (par coffret, `cabStash`/`cabLoad`). `railObjs()` (triés, ids négatifs = auto), `rails()` = axes y,
  `railNear`, `railDevs`, `railGet(id)` convertit les rails auto au premier changement. Édition en vue 3D : `startRailDrag`
  (les équipements suivent), `startRailResize` (poignées `.rh`), panneau `renderRailProps`, `addRail`, `railDel`, sélection `selR`.
- Goulottes `S.ducts` {id,x,y,w,h,col} (horizontale si w≥h) : couleur `col` clé de `DCOL` (gris par défaut, rouge = puissance,
  bleu = commande…), largeurs standard `DWID` ; légende des couleurs sur le folio d'implantation (`implSvg`).
- `newProject()` (Fichier → Nouveau) remet S à zéro (porte, infos projet, coffrets, simulation) en gardant type/dimensions du coffret.
- Bornes : `terms(dev)` → {id,x,y,label} ; t# en haut, b# en bas, c# voies d'E/S/commande, p# réseau.
- Vues `viewMode` : '3d' (implantation), 'sch' (schéma multi-folios), 'door' (porte fermée), 'open' (porte ouverte).
- Fonctions utiles : `place(ref,{x,y})`, `rails()`, `nextTag`, `render()`, `fit()`, `setView()`, `modal(titre,html,boutons)`,
  `toast()`, `dl(nom,données,type)`, `esc`, `fN`, `runChecks`, `wireCalc`, `bomRows`.
- Modules : note de calcul (`noteModal`, `noteCalc`, `noteLoad`), câbles/thermique/prix, DXF, rapport HTML, révisions,
  aide (`HELP`, `showHelp`, `loadExample`).
- Schéma (vue 'sch'), mise en page copiée du PDF client : folios A4 paysage `FW×FH` = 1188×840, 21 colonnes numérotées
  en haut (`NCOL`, `fcol`), cartouche bas (`cartouche(L,f,titre)` : logo | dessiné/vérifié/approuvé | indices | doc n° |
  titre | folio ◄ ►). `layoutSch()` → {pos,nF,nN,off,nList,pages,plc,tf,…} ; `pages` dans l'ordre :
  {t:'garde'} (`gardeSvg`), {t:'liste'} (`listeSvg`), {t:'sch'} (`powerSvg`), {t:'plc'} (`plcFolio`), {t:'impl'} (`implSvg`),
  {t:'born'} (`bornSvg`, une barrette par rail `bornStrips`), {t:'cab'} (`cabSvg`, d'après `wireCalc`), {t:'nom'} (`nomSvg`).
  `pos[id].f` = index de page GLOBAL ; `fol` sur l'objet = n° de folio schéma (page = off + fol − 1, off = 1 + nList).
  Folios de puissance : `busPlan` (réseaux L1/L2/L3/N/PE/24V/0V en haut, union-find, répartiteurs/psu fusionnés),
  `powerCols` (départs en colonnes, profondeur BFS), `packCols`/`placeFolio`. Renvois « folio-colonne » via `refOf`.
  Champs du cartouche/page de garde : `projD()` / `projModal` (S.proj : author, dCre, verif, dVer, appr, soc, socAdr, logo,
  client, cliAdr, cliLogo, doc, aff, inst, loc) ; `PALM_LOGO` = logo Papeteries Palm (JPEG data URL) par défaut.
  `schFreeze()` fige la répartition. Panneau : `renderSchProps`, `folModal`. Édition : `schPlace`, `schTerm`, `addDoor(t,1)`.
  Bornes des éléments de porte réorientées par `sT()`. `schOut=true` pendant export/impression.
- Types de câbles `WT` : 24V bleu foncé, 0V blanc, Instru 4-20 mA + rouge / 0 V − blanc. Anciens noms migrés par
  `migS` (WT_OLD) au chargement ; `autoType(label)` choisit le type d'après la borne dans `termClick`.
- Folios automate : `plcPlan()` → pages {type:'cfg',st} puis {type:'io',m,ch0,ch1} (8 voies) ajoutées APRÈS les `nN`
  folios schéma (`L.plc[f]`, dessin `plcFolio`, titre `plcTitle`). Les équipements des stations y ont `pos.plc=true`
  (ni `fol` ni déplacement) ; `L.tf(term)` donne le folio d'une voie c# pour les renvois.
- Simulation (onglet Simulation, dock `#simdock`) : `SIM` (état d'exécution), `simD()` = S.sim {tags, prog (blocs ladder),
  gr (GRAFCET steps/trs, transition `any:true` = depuis n'importe quelle étape), inst (objets process), strict}.
  `stations()` regroupe CPU + modules Siemens collés et attribue %I/%Q ; `bindings()` déduit du câblage quelles sorties
  pilotent quelles bobines/voyants ; `simStep()` = entrées → GRAFCET → ladder → sorties → physique (`instPhys`).
  Pupitre (`pupHtml`, `doorPress`) dans l'onglet Installation.
- Exemples : `simExample()` (cuve), `polyExample()` (préparation de polymère, projet type de l'aide).

## Méthode de travail
- Modifier par remplacements de chaînes exactes ; vérifier la syntaxe :
  extraire le plus long `<script>` et `node -e "new Function(src)"`.
- Tester dans un navigateur (l'écran de démarrage dure ~9 s) : aucune erreur console, captures d'écran.
- Garder une copie de sauvegarde avant chaque grosse modification.
- Répondre en français.
