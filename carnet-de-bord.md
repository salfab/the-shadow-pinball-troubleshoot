# Carnet de bord — réparation d'un Bally *The Shadow* (1994)

> Récit chronologique des séances, destiné à devenir un article de blog une fois la réparation terminée.
> Le suivi technique détaillé (mesures, hypothèses, checklist) est dans `journal-diagnostic-the-shadow.md` ; les photos sont dans `photos/`, la documentation dans `docs/`.

## Le point de départ

- **La machine** : Bally *The Shadow*, 1994, système WPC-S. La carte de puissance (Power Driver A-12697-3) commande les bobines, les flashers et les lampes.
- **L'historique**, tel que je m'en souvenais :
  - un court-circuit, peut-être au mini-playfield, sur un flasher ou un mini drop target ;
  - le fusible F103 qui fondait ;
  - un transistor grillé, puis une diode de la carte brûlée, que j'ai remplacée en corrigeant le court-circuit ;
  - ensuite, plusieurs transistors qui chauffaient, avec des « points lumineux » en bas à droite de la carte.
- **Le symptôme** : dès l'allumage, la bobine du lanceur automatique (Sol 01, Ball Launch) restait alimentée et tenait le plongeur.
- **L'objectif** : avant de rebrancher une carte réparée, s'assurer que rien dans la machine ne la détruira de nouveau.

## Séance 1 — dimanche 25 octobre 2026 (12 h 40 – 19 h 55)

### La méthode

- Rassembler la documentation : manuel de *The Shadow*, schéma de la Power Driver, manuel de théorie WPC.
- Ouvrir un journal de diagnostic.
- Règles retenues :
  - tout faire hors tension, cordon débranché ;
  - une mesure à la fois, avec son interprétation prévue à l'avance ;
  - ne jamais tenir un souvenir pour un fait.

### Trouver le court-circuit (≈ 13 h – 14 h 30)

1. **Le bip inattendu.** Carte encore branchée, le multimètre sonnait entre TP6 (+50 V) et la masse. En ohms, on lisait 4,5 Ω : la valeur d'une bobine dont l'autre bout touche la masse. Ce n'était donc pas un court-circuit direct.
2. **Couper en deux.** Le fusible F105 résistait. On a plutôt débranché le connecteur J130, qui relie les bobines Sol 1 à 8 à la carte. Le chemin a disparu (10 kΩ, la résistance de décharge R260 seule). Le défaut était donc **sur la carte**, et pas un fil du faisceau à la masse.
3. **Trouver la sortie.** Broche par broche sur l'embase J130 : la broche 1 (Sol 01) était à 0,5 Ω de la masse, les autres saines. **Le transistor de sortie Q82 (TIP36C) était en court-circuit.**
4. **Les diodes de protection.** Testées en mode diode, D25 à D32 étaient saines et bien orientées. Un premier essai avait été fait pointes inversées : les valeurs montaient lentement, parce que le multimètre chargeait le condensateur du 50 V.
5. **Les marquages.** Q82 est le TIP36C ST d'origine (code date 9431), comme ses voisins. Q71 à Q74 sont des 2N5401 National d'origine, et Q81 a le même aspect que les autres TIP102. Aucune pièce de mauvais type : c'est le transistor d'usine qui a lâché.

### La surprise des fusibles (≈ 14 h 40 – 17 h 10)

1. **F105**, enfin retiré : un 313 de 3 A temporisé, propre. Conforme au manuel.
2. **Première énigme.** La Sol 01 n'était pas reliée à F105, alors que le manuel l'y place, mais à F104, un Bussmann MDL 3 A temporisé, propre. Le Knocker (Sol 07) aussi.
3. **Faut-il remettre sous tension pour vérifier ?** Non : F104 et F105 retirés, aucune liaison ne restait entre le fil de la Sol 01 et le 50 V. Une mesure hors tension suffisait et ne risquait rien.
4. **Sous le plateau.**
   - La bobine Sol 01 (AE-23-800) fait 4 Ω, elle est saine.
   - Elle n'a pas de diode. C'est normal sur WPC : pour les sorties 1 à 16, la diode de protection est sur la carte.
5. **Défaut électrique ou erreur du manuel ?**
   - Les lignes de F104 et F105 sont bien séparées : pas de court-circuit entre elles.
   - La fiche J107 porte les couleurs du manuel.
   - Sur la carte, F104 arrive sur la broche 2 (Rouge-Marron) et F105 sur la broche 3 (Rouge-Noir), exactement comme sur le schéma.
   - Conclusion : **c'est le tableau des fusibles du manuel qui inverse F104 et F105.** La machine est conforme.

### Vérifier les bobines une par une (≈ 17 h 30 – 19 h)

- **Une astuce** : fiche J107 rebranchée et fusibles retirés, les clips vides des fusibles deviennent des points de mesure qui tiennent seuls la pointe du multimètre.

| Groupe | Résultat |
|---|---|
| Sol 1–8 (J130) | Toutes sur F104 sauf la Sol 08 (F105). 4 Ω pour les trois AE-23-800, 7 Ω pour les quatre AE-25-1000, 32 Ω pour la bobine spéciale de la Sol 02 |
| Sol 9–16 (J127) | Toutes sur F105 ; les paires de même modèle sont identiques (11/11, 14/14, 7,5/7,5 Ω) |
| Sol 24–25 + tieback (J126, J122) | 7,7 Ω et 10,9 Ω ; les deux fils de tieback sont bien raccordés (0,5 Ω) |

Aucune bobine trop basse, donc aucune ne peut griller un transistor.

### Ce qui reste ouvert en fin de séance

- **Pourquoi Q82 a lâché.** Ce n'est pas prouvé. Côté machine, rien ne l'explique. La Sol 01 ne collait qu'*après* l'épisode F103, d'où une piste : la commande de Q82 (Q81, Q71, logique) aurait été abîmée par cet épisode.
- **Les diodes de tieback elles-mêmes** (D5 à D12). M12 n'a vérifié que les fils du faisceau ; les diodes seront testées sur l'établi.
- **Les « points lumineux ».** Ils étaient en fait au-dessus de J133 et J137, sur les transistors qui pilotent les lampes. C'est une piste distincte, à suivre côté câblage des lampes et sur l'établi.
- **Les contrôles restants avant de rebrancher** : courts-circuits entre lignes d'alimentation (M13), vers les lampes, les contacts et la logique, les flippers. Ensuite viendront la réparation de la carte et la remise sous tension progressive.

### Corrections en cours de route (pour l'honnêteté du récit)

- L'assistant avait annoncé, en se fiant au manuel, que F105 arrivait sur la broche 2 de J107. Le schéma, relu de près, disait l'inverse, et la mesure lui a donné raison.
- Il avait aussi annoncé une diode sur la bobine Sol 01 : erreur, ce n'est pas le cas sur WPC pour les sorties 1 à 16.
- Un premier tableau de 16 mesures était plus lourd que nécessaire. Il a été allégé à 5 mesures, en expliquant à chaque fois à quoi servait la série.

### Ce que j'en retiens

- **Mesurer plutôt que croire le manuel** : le tableau des fusibles et celui des solénoïdes contiennent des erreurs.
- **Diviser pour localiser**, hors tension : carte branchée, on débranche un connecteur à la fois et on regarde si le défaut disparaît.
- **Quelques pièges du multimètre :**
  - à travers une diode, la valeur en ohms dépend du calibre ;
  - un condensateur fait monter la lecture ;
  - le sens des pointes compte.
- **Un fusible temporisé peut tenir plusieurs secondes à deux ou trois fois son calibre.** Une bobine collée a donc le temps de chauffer avant qu'il ne fonde.
- **Des photos annotées** pour repérer chaque composant : beaucoup plus simple que les seuls repères du schéma.

### Photos de la séance

- `photos/2026-10-25_O5_zone-J127-J130.jpg`, `..._O6_Q80-Q81-Q82.jpg`, `..._O6_Q82-D32-J130.jpg` : étage de la Sol 01.
- `photos/2026-10-25_O8_Q81-Q82-D32-fiche-J130.jpg`, `..._O9_vue-generale-PD.jpg` : vue générale de la carte.
- `photos/2026-10-25_O11_bobine-AE-23-800.jpg`, `..._O12_bobine-Sol01-cosses.jpg`, `..._O13_bobine-Sol08-cosses.jpg` : bobines sous le plateau.
- `photos/2026-10-25_O14_J107-fils.jpg`, `..._O15_fiche-J107.jpg` : connecteur J107.
- Images annotées : `photos/2026-10-25_annotee_*.jpg`, `photos/plan-PD_*.png`.

## Entre les deux séances

- Tout le projet est sauvegardé sur un dépôt GitHub privé : journal, carnet, photos, documentation, ainsi que la mémoire et les conversations avec Claude. Un script, `sauvegarde.ps1`, met la sauvegarde à jour.

## Séance 2 — dimanche 1er novembre 2026 (8 h 10 – 13 h 50)

### Une résistance qui varie (≈ 8 h 10 – 8 h 50)

- Entre TP7 (+20 V des flashers) et TP5 (masse), le multimètre bipait, affichait 39 Ω, puis montait au-delà de 171 kΩ. J'ai eu peur d'un court-circuit entre le 20 V et la masse.
- **Explication** : C11, le condensateur de 15 000 µF du 20 V, se chargeait avec le courant du multimètre. Un vrai court-circuit resterait bas et stable. Fausse alerte.

### Fin du contrôle des alimentations des bobines (≈ 8 h 50 – 9 h 15)

- Avec F103 retiré à son tour, les trois lignes 50 V des bobines se sont révélées isolées : entre elles, du 20 V et de la masse.
- C'était vrai même en faisant glisser à la main la palette du Mini Kicker, celle « façon Arkanoid » du mini-plateau.
- **Un souvenir revenu** : la machine redémarrait toujours peu après la sortie de la balle du mini-plateau. Noté, à surveiller à la remise sous tension.

### La matrice des lampes (≈ 9 h 20 – 10 h 45)

- **Première surprise** : sur *The Shadow*, J133 et J137 ne servent pas. Les lampes du plateau passent par J135 pour les rangées et J138 pour les colonnes.
- **Deuxième surprise** : les rangées 1 à 3 ont les mêmes couleurs que les alimentations des bobines (Rouge-Marron, Rouge-Noir, Rouge-Orange).
- **L'astuce** : depuis une colonne, le multimètre atteint toutes les rangées à travers les lampes et leurs diodes. Il suffit donc de sonder une seule fiche.
- **Une fausse piste** : une valeur montait de 1,2 à 1,6 V sur toutes les broches. Elle venait de l'embase de la carte, c'est-à-dire des transistors des colonnes et des condensateurs du +18 V, pas des fils. Sur la fiche, côté fils : OL.
- **Résultat** : aucun fil des lampes ne touche la masse, le 50 V des bobines ou le 20 V des flashers.
- **Question encore ouverte** : quelle pièce a brillé autrefois ?
  - La photo de la première séance, regardée en pleine résolution, ne montre aucune brûlure.
  - Les huit résistances bleues de 0,22 Ω des rangées sont les meilleures candidates.
  - On tranchera sur l'établi.

### L'éclairage général (≈ 10 h 50 – 11 h 50)

- **Mesure clé** : chaque fusible de GI est à 0,4 Ω de la masse, à travers le transformateur. Les mesures déjà faites couvraient donc aussi les fils de GI.
- **Photos de la zone** : les connecteurs sont sains.
- **Fusibles** : deux d'entre eux sont d'un autre modèle, avec un fil droit et une perle verte. Leur marquage, T5AL250V, les rend conformes.

### Les flashers (≈ 12 h – 13 h 15)

- Un flasher en court-circuit détruirait son transistor sur la carte. J'ai mesuré les 8 flashers du plateau et les 5 de la tête : aucun court-circuit.
- À revoir à l'allumage : le flasher Sol 26 de la tête (circuit ouvert) et trois flashers à la résistance élevée.

### Les lignes des flippers (≈ 13 h 20 – 13 h 45)

- Les fils 50 V des flippers ne touchent ni les lampes ni le 20 V.

### Bilan de la séance

- Côté machine, tout ce qui pouvait abîmer la Power Driver réparée a été vérifié.
- **Prochaine étape** : la carte sur l'établi (Q82 et sa commande, les pilotes de lampes, la zone qui a brillé), puis la remise sous tension progressive.

### Corrections en cours de route

- L'assistant avait situé les « points lumineux » au-dessus de J133 et J137 sans savoir que ces connecteurs ne servent pas sur ce jeu.
- À la première séance, il avait décrit les résistances bleues comme « montées debout ». Elles sont en fait montées à plat.
- Son premier contrôle des lampes ne couvrait pas les lignes des flippers (F101, F102). Il l'a ajouté en fin de séance.

### Ce que j'en retiens

- **Une valeur qui monte toute seule**, c'est un condensateur qui se charge, pas une panne.
- **Fiche ou embase** : pour tester les fils, on mesure la fiche débranchée, côté fils.
- **Le manuel du jeu fait foi** : un jeu n'utilise pas forcément tous les connecteurs du schéma de la carte.
- **La valeur plutôt que le bip** : elle dit ce qu'il y a sur le chemin (0,4 Ω, un fil ; quelques ohms, une bobine ou des ampoules ; 10 kΩ, une résistance).
- **Lire un fusible** : T5AL250V veut dire temporisé, 5 A, faible pouvoir de coupure, 250 V.

### Photos de la séance

- Zone de la GI : `photos/2026-11-01_G2_*.jpg`.
- Résistances des rangées : `photos/2026-11-01_annotee_resistances-0R22-rangees.jpg`.
- Plans annotés : `photos/plan-PD_TP7-TP5-C11*.png`, `plan-PD_lampes_*.png`, `plan-PD_C6-C7_18V_embase-J138.png`, `plan-PD_GI_F106-F110_TP5.png`, `plan-PD_J124-J125-J106-TP7.png`.

### Liste d'achats : vérification chez Mouser (≈ 23 h)

- Playwright était bloqué en « Access Denied » par Mouser, mais le navigateur intégré de l'application passe sans problème : la vérification à la main fonctionne.
- Le **TIP36C** (Q82) existe chez Mouser en **TO-247-3**, à CHF 2.62 et en stock ; Distrelec n'en a pas. Tout le reste de la liste est aussi en stock chez Mouser : total ≈ CHF 60 hors port (≈ 17 sans fusibles ni consommables).
- Restent à confirmer au moment de commander : le fusible 3 A (seul le 3,15 A trouvé), la puissance de la résistance 68 Ω, les frais de port et le HT/TTC.
- Conrad, frais de port et Reichelt vérifiés ensuite : Mouser coûte CHF 23 de port (gratuit dès 70), Conrad 9.95. Les TIP102 avaient déjà été achetés chez Reichelt (bon modèle : NPN Darlington TO-220 100 V 8 A). Reichelt a le TIP36C en TO-247 à CHF 1.17 : le reste de la liste y revient à ≈ CHF 29 port compris (il manque la soudure au plomb, les TIP107 et le 0,22 Ω 1 W).

## Séance 3 — jeudi 5 novembre 2026 (≈ 11 h 30 – 18 h 20)

### Photos et décharge (matin)

- Photos de toute la carte encore en place, puis des fiches débranchées, de J106/J107 (propres, pas de trace de chauffe) et du dessus de C7 (un dépôt gris, à vérifier).
- Tension des gros condensateurs, cordon débranché : TP6 0 V, TP7 0,25 V, TP8 0,614 V, TP1 0,01 V. Les petits restes sont normaux : les LED qui vident les condensateurs s'arrêtent sous leur seuil.

### La carte sort de la machine

- Toutes les fiches étiquetées et débranchées, carte posée sur la table.
- Côté pistes, deux traces : **A**, du flux brûlé autour de Q32 et D11 (ma réparation d'il y a quelques années, saine et du bon type) ; **B**, une pastille noircie sous Q91 (Q91 sain).

### Les mesures sans dessouder (après-midi)

- **Résistances 0,22 Ω des rangées** : sept à 0,4 Ω, **R153 coupée**. Elle protège **Q86**, un TIP102… **en court-circuit**. Sans doute la lueur dont je me souvenais : le transistor ne coupait plus, et seule la résistance limitait le courant jusqu'à griller.
- Les autres pilotes de rangées et les huit pilotes de colonnes sont sains.
- **Q82** (Sol 01) : court-circuit franc, la confirmation au banc de la bobine collée. Q81, lui, porte bien un marquage TIP102 : ma note de la première séance était fausse.
- Les autres transistors des sorties : rien d'anormal, à refaire demain pour en être sûr. Toutes les diodes vérifiées deux fois : cohérentes.

### Ce que j'en retiens

- **Une 0,22 Ω en OL, c'est forcément coupée** : en circuit, les autres chemins ne peuvent que faire baisser la valeur.
- **Comparer avec un voisin identique** évite de prendre un chemin parallèle pour une panne (Q80 : 500 mV / 1775 mV, signature d'une sortie saine).
- **Un composant en court-circuit fausse la mesure de ses voisins** (Q81 derrière Q82) : on mesure le reste une fois la pièce enlevée.
- **La lumière rasante** fait apparaître des marquages invisibles sur une photo de face.

### Photos de la séance

- `photos/2026-11-05_S3_*.jpg` (carte en place, sortie, côté pistes, marquages).
- Annotées : `photos/2026-11-05_annotee_*.jpg`, `plan-PD_TP6-TP5_condensateurs.png`, `plan-PD_R151-R153.png`, `plan-PD_Q91-Q98_colonnes.png`.

## Samedi 7 novembre 2026 — la commande

### Le panier Mouser

- La liste de courses finale tient en une seule commande chez Mouser : les pièces de la carte, 20 fusibles de réserve et un stylo de flux. La tresse et la soudure au plomb sont déjà en stock.
- Les calibres des fusibles de réserve viennent de la liste des fusibles du manuel (p. 1-52). Les quatre qui manquaient (7 A temporisé, 8 A, 3/4 A et 3/8 A rapides) existent dans les mêmes séries Littelfuse que les autres.
- Panier monté dans le navigateur intégré : 14 lignes, toutes en stock. Seul accroc : la 220 Ω ½ W prévue était en rupture ; remplacée par une équivalente au carbone (CHF 0.08 au lieu de 0.38).
- Total : CHF 32.31 de pièces + 23.00 de port = **CHF 55.31**, plus la TVA si Mouser l'ajoute à la caisse. Un lien de partage permet de retrouver le panier tout fait.

## Lundi 9 novembre 2026 — Farnell contre Mouser

### Le même panier, ailleurs

- Avant de commander, j'ai comparé avec Farnell (ch.farnell.com).
  - 12 des 14 lignes y sont en stock, parfois sous une autre marque : des résistances Multicomp Pro au lieu de Yageo et Vishay, de même valeur et de même puissance.
  - La 0,22 Ω de remplacement mesure Ø5 × 12 mm : elle tient entre les trous.
- Panier monté dans le navigateur intégré : CHF 21.82 de pièces + 11.99 de port + 2.74 de TVA = **CHF 36.54**.
  - Pour les mêmes 12 lignes, Mouser demande 46.96 hors TVA.
  - L'écart tient surtout au port : 11.99 contre 23.00.
- Ce qui manque chez Farnell :
  - un stylo de flux prêt à l'emploi : il faudra l'acheter en magasin ;
  - un fusible 3/8 A à l'unité : il n'est vendu que par 100. Ce n'est qu'une réserve pour la carte d'affichage.
- Deux pièges vus en route :
  - certaines résistances bon marché partent de l'entrepôt américain de Farnell (10 à 14 jours) ;
  - plusieurs pièces ne se vendent que par 5 ou par 10.

### Et le flux ?

- Je ne pense pas trouver de flux pour l'électronique en magasin ici, en Suisse.
- En ligne, les vendeurs suisses trouvés le vendent CHF 14 à 17 hors TVA, plus le port.
- Reichelt a le stylo Stannol X32-10i à CHF 5.96. Son TIP36C (STMicroelectronics) ne coûte que CHF 1.16, contre 2.49 chez Farnell : autant les prendre là-bas aussi.
- Bilan, pièces + fusibles de réserve + flux :
  - Farnell + Reichelt : **≈ CHF 48.94 TVA comprise**, en deux colis, sans le fusible 3/8 A ;
  - tout chez Mouser : ≈ 59.79 si la TVA s'ajoute à la caisse, en un seul colis.

### Et tout chez Reichelt ?

- Reichelt a presque tout, mais aujourd'hui aucune 0,22 Ω qui tienne sur la carte. Il ne les a qu'en 5 W ou plus, longues de 19 à 60 mm, alors qu'il n'y a que 20 mm entre les trous.
- La seule qui conviendrait, une Vitrohm 3 W de 12,6 × Ø5,5 mm, est annoncée pour le 16/11. Les fusibles 3 A Littelfuse reviennent le 23/11.
- Une commande tout chez Reichelt après ces dates reviendrait à **CHF 34.51 TVA comprise**, en un seul colis. Il manquerait deux fusibles de réserve (3/4 A et 3/8 A).

### Ce que j'en retiens

- Sur une petite commande, le port pèse plus lourd que les pièces : chez Mouser, CHF 23 de port pour CHF 24 de composants.
- Avant de comparer deux paniers, regarder si les prix sont affichés avec ou sans TVA : Farnell l'ajoute au panier, Mouser ne l'affiche pas.
- Le flux vendu en magasin de bricolage sert à la plomberie. Il est souvent acide et ronge les pistes : jamais sur une carte électronique.

## Mardi 10 novembre 2026 — un LM339 de réserve

- U15 est un LM339 : il protège les rangées de lampes contre les surintensités, et il surveille justement l'émetteur de Q86. D'après mon analyse au journal (S3-U15), il n'a sans doute pas souffert : ses entrées supportent 36 V.
- Sur les photos du 25/10, U5, U11 et U15 sont soudées directement sur la carte, sans support. U15 est en fait une BA10339 de Rohm, l'équivalent du LM339. Si l'une d'elles doit être changée, on soudera un support à sa place : la puce neuve s'y enfiche ensuite sans être chauffée.
- Le 15/11, dernière passe sur le papier : relecture complète du journal et du schéma de la matrice des lampes. Il reste une quinzaine de contrôles hors tension, dont le fusible F114 et la référence 1,4 V des protections de rangée, jamais regardés. Une hypothèse relie enfin plusieurs pannes : un contact entre la bobine du Mini Drop Bank et un fil de lampe aurait fait commuter la bobine par le pilote de lampes Q86, d'où la diode D11 brûlée, Q32 et Q86 claqués, R153 coupée et F103 fondu. Rien ne la prouve encore, et elle n'explique pas Q82.
- Une réserve ne coûte presque rien, alors j'en ajoute un aux trois listes : CHF 0.20 chez Reichelt, 0.51 chez Mouser. Nouveaux totaux, TVA comprise : liste A 60.34, liste B 49.14, liste C 34.71.

## Dimanche 15 novembre 2026 — la veille de commander

- La liste C attendait la 0,22 Ω de Reichelt, annoncée pour le 16. Avant de commander, j'ai fait relire les stocks des trois listes. Reichelt l'annonce toujours pour le 16, et ses fusibles 3 A sont revenus avec une semaine d'avance.
- Mauvaise surprise chez Farnell : sa 0,22 Ω est en rupture jusqu'au 17 décembre. La liste B doit donc la prendre chez Reichelt. Elle attend le 16, elle aussi, et n'a plus d'avantage sur la liste C.
- Les réserves du 10 (74LS74, 74LS374, supports tulipe) ont maintenant leurs références et leurs prix. Des trois distributeurs, seul Mouser vend le 74LS374 ; Reichelt n'a que le 74HCT374, d'une autre famille.
- En une semaine, les prix ont pris environ 3 % chez Mouser et 1 % chez Reichelt. Nouveaux totaux, TVA comprise : liste A 72.38, liste B 50.95, liste C 36.32.
- Le panier Reichelt de la liste C est monté : 15 lignes sur 16, CHF 26.01 plus 9.50 de port. Il n'y a aucun supplément pour petite commande, enfin vérifié au panier. La 0,22 Ω ne peut s'ajouter qu'une fois en stock, donc demain, juste avant de commander.

## Lundi 16 novembre 2026 — la 0,22 Ω se fait attendre

- Le jour de commander. Le navigateur intégré était fermé, mais le panier Reichelt de la veille était toujours là : 15 lignes, CHF 26.01 plus 9.50 de port.
- La 0,22 Ω n'est pas revenue : Reichelt l'annonce maintenant pour le 7 décembre, trois semaines plus tard que prévu. Ses autres 0,22 Ω mesurent toutes 19,3 mm ou plus, trop longues pour tenir à plat entre les trous de R153.
- Farnell en a une en stock : une Vishay AC01 bobinée, 1 W comme l'originale, Ø4,3 × 11 mm, CHF 0.81 hors TVA la pièce. Quatre pièces reviennent à environ CHF 16.50 avec le port. Deux choix : le panier Reichelt et la 0,22 Ω de Farnell tout de suite (≈ CHF 52 en tout, deux colis), ou tout chez Reichelt après le 7 décembre (≈ CHF 36.32).
- Je ne veux plus attendre : la 0,22 Ω viendra de Farnell. Le panier Farnell est monté à côté de celui de Reichelt : 4 Vishay AC01, CHF 16.46 avec le port et la TVA. Il me reste à créer mon compte Farnell, puis à commander des deux côtés, pour environ CHF 52 en tout.
- Pourquoi pas tout chez Farnell, avec un seul colis ? Parce que Farnell n'a pas de stylo de flux prêt à l'emploi, seulement des stylos vides à remplir. Il faudrait donc une commande Reichelt de toute façon, et le total passerait à environ CHF 58. Reichelt est aussi bien moins cher sur le TIP36C et le LM339.
- Et du flux d'une autre forme chez Farnell ? Son rayon « Flux de soudure » est vide en Suisse. La seule pâte en stock, une Duratool à CHF 1.48, est sans doute un flux de plomberie : la même pâte en 10 g contient 20 % de chlorure de zinc, un acide qui ronge les cartes. Le flux viendra donc de Reichelt.
- Et chez Galaxus ? Du flux en stock, oui, et même le stylo Stannol de Reichelt, mais à 18 francs au lieu de 6. Le moins cher, une colophane Termopasty à 4.70, plus 4.90 de port, ferait revenir le « tout chez Farnell » à environ 51.40. C'est le prix de nos deux paniers, sans les supports et avec une pâte dont il faut nettoyer les résidus : pas d'économie. On garde donc les deux paniers, Reichelt et Farnell.
- Dernier ajustement : les fusibles 3 A de F101 à F105 passent de 5 à 10 dans le panier Reichelt. À partir de 10, Reichelt les vend 0.648 pièce au lieu de 0.94 : 1.76 de plus pour deux fois plus de réserve, utile pour la remise sous tension. Panier Reichelt : CHF 27.77 plus 9.50 de port ; les deux commandes reviennent à environ CHF 53.73.
- Puis les autres réserves, puisqu'elles ne coûtent presque rien : 5 TIP36C et 5 2N5401, 10 de chaque résistance, 5 LM339 et 5 74LS74. Pour les résistances, 10 coûtent même moins cher que 5, grâce au prix dégressif. Le site Reichelt a planté au milieu de la mise à jour (erreur 502) et n'a pris que trois lignes sur sept ; la seconde tentative a tout pris. Panier Reichelt : CHF 35.27 plus 9.50 de port ; les deux commandes reviennent à environ CHF 61.23.
- Finalement, pas de 1N4004 : j'ai 24 1N4007 au tiroir, qui les remplacent sans problème (même série, même courant, 1000 V au lieu de 400 V). La ligne quitte le panier Reichelt, malgré une nouvelle erreur 502 du site : 14 lignes, CHF 35.10 plus 9.50 de port, environ CHF 61.06 pour les deux commandes.

## Mardi 17 novembre 2026 — deux TIP107 en plus

- Avant de commander, une dernière réserve : deux TIP107, les transistors qui alimentent les huit colonnes de lampes en +18 V. Ils sont sains, mais rien ne les protège si une colonne touche la masse pendant les essais. Reichelt n'en aura plus avant juin 2027, Farnell en a encore six : j'en ajoute deux au panier Farnell, pour CHF 3.10 de plus. Farnell passe à CHF 19.56, et les deux commandes à environ CHF 64.16.
- Côté Reichelt, j'ai fait le compte de ce que je prends en réserve : environ CHF 26.60 sur 35.10. Seuls le TIP36C de Q82, le fusible 5 A de F108 et le stylo de flux (CHF 8.54) servent à coup sûr à cette réparation. Ce n'est donc pas pour économiser un port de 9.50 : c'est une assurance, pour ne pas attendre un colis si une pièce lâche pendant les essais.
- C'est commandé des deux côtés : Farnell (4 Vishay AC01 0,22 Ω et 2 TIP107) et Reichelt (14 lignes de pièces et de réserves), pour environ CHF 64 en tout, selon les paniers. Il ne reste qu'à attendre les deux colis, puis à vérifier les marquages avant de souder, et à attaquer la réparation sur le banc.
- Les confirmations sont arrivées. Reichelt : exactement le panier prévu, CHF 44.52 avec le port. Farnell : j'ai finalement pris un TIP36C de plus et 10 résistances AC01 au lieu de 4, en plus des 2 TIP107, pour CHF 27.50 avec la livraison. Au total, environ CHF 72 en deux colis, que j'attends maintenant.
- J'ai rangé les documents de commande dans `docs/commandes/` (le PDF de Reichelt et un relevé de la commande Farnell), puis fait le ménage dans la liste d'achats : elle ne garde plus que ce qui est commandé, la compatibilité avec la carte, ce qui reste à acheter et ce que je vérifie à la réception. Les anciens comparatifs de prix et les trois listes A, B et C restent dans l'historique git.

## Lundi 7 décembre 2026 — reprise

- Trois semaines sans toucher au flipper. Entre-temps, les deux colis sont arrivés : toutes les pièces, et le stylo de flux qui manquait pour dessouder.
- Avant de souder, on remet tout à plat. Trois contrôles sur la carte n'ont jamais été faits ou jamais notés : le fusible F114 du +18 V des lampes, les deux diodes de la référence 1,4 V des protections de rangée, et une partie des diodes de roue libre, notées « cohérentes » le 5 novembre mais sans valeurs. Puis viendra la vérification des pièces reçues.
- La réparation se fera de la plus facile à la plus difficile : R153 (deux pattes), Q86 (trois pattes), puis Q82, le gros transistor de la Sol 01. On ne touche pas aux puces : rien ne les accuse, et ce sont elles qui risquent le plus d'abîmer les pistes au dessoudage.
- Premier contrôle : le fusible F114, qui protège le +18 V des lampes. Le manuel demande un 8 A 32 V non temporisé ; la carte portait un **T10A 250V**, plus fort et temporisé, mis là un jour par quelqu'un. La matrice des lampes était donc moins protégée qu'à l'origine, ce qui a pu laisser une surintensité détruire Q86 et R153 sans faire fondre le fusible. Il conduit et son verre est clair : il n'a pas fondu. Il est remplacé par le 8 A rapide reçu, en céramique (corps blanc, pas du verre), testé au multimètre avant la pose. Ensuite : l'inventaire de tous les autres fusibles, puisqu'au moins un n'était pas le bon.
- Pourquoi cinq fusibles F101 à F105 sur le même bus 50 V ? Ce n'est pas redondant : c'est un tableau électrique. Une seule arrivée, et un fusible par branche (flipper gauche, flipper droit, et les trois lignes de bobines). Un défaut n'éteint que sa branche, chaque fil est protégé à sa mesure (3 A, alors que F112, en amont, fait 7 A), et le fusible fondu désigne la branche en défaut. Conséquence pratique : fusibles en place, tous leurs clips se répondent au multimètre à travers le bus, et c'est normal.
- L'inventaire des fusibles continue : tous les autres fusibles ont le bon calibre (F101 à F113, F115), mais **F116** (+12 V) est un 5 A au lieu d'un 3 A. C'est le deuxième fusible trop fort après F114 : quelqu'un a dû remplacer des fusibles fondus par ce qu'il avait sous la main, ou par plus gros parce qu'ils fondaient. Je le remplace par un 3 A neuf, et je garde l'ancien 5 A comme réserve pour la GI. Trois fusibles portent un peu de vert-de-gris (F101, F102, F105) : je les changerai à ma prochaine révision.
- Inventaire terminé : tous les fusibles sont en place, conducteurs et au bon calibre, après le remplacement de F114 et de F116. Prochaine étape : les deux petites diodes qui fixent le seuil des protections des rangées de lampes.
- Les deux diodes de la référence 1,4 V, D33 et D34, sont saines et montées dans le bon sens. Première mesure de diode en place pour moi : en mode diode, la pointe rouge côté anode donne environ 0,5 V, la diode conduit ; dans l'autre sens, elle bloque. En s'aidant de la bande imprimée sur la carte, on vérifie en même temps l'orientation.
- La grande trouvaille du jour, en contrôlant les diodes de « tieback » : la sortie de la bobine Sol 24 (Mini Drop Bank) n'arrivait plus au connecteur. On a remonté le chemin au multimètre, de bip en bip (Q32, D11, J125-9 : tout est relié ; J126-8 : rien), jusqu'à la trouver à l'œil : **une piste brûlée et coupée** entre J125-9 et J126-8, côté composants. Une piste ne brûle pas avec le courant normal d'une bobine : il a fallu un vrai court-circuit, sans doute celui de mon souvenir en haut du plateau, quand F103 fondait et que Q32 et D11 ont grillé. La piste a fait fusible, et la Sol 24 ne peut plus fonctionner depuis. Réparation prévue : un fil de pontage côté soudures. Photo : `photos/2026-12-07_S4_piste-brulee_J125-9_J126-8.jpg`.
- Fin des mesures avant soudure : les résistances qui commandent les rangées et les colonnes de lampes sont cohérentes. Bilan de la journée : deux fusibles trop forts remplacés (F114, F116), toutes les diodes saines, et une piste brûlée trouvée sur la sortie de la Sol 24. Prochaine étape : vérifier les pièces reçues, puis souder.
- Les pièces reçues sont vérifiées : le TIP36C neuf n'a pas le même boîtier que l'original (TO-247 au lieu de TO-218, trou dans le plastique au lieu d'une languette en métal), mais c'est le même transistor, avec le même brochage. La résistance de 0,22 Ω mesure juste et a exactement la taille de celles de la carte.
- Fin de séance : je soude un autre jour, à tête reposée et avec de l'alcool isopropylique pour nettoyer. Il me faudra aussi un bout de fil pour le pontage : un câble micro-USB de récupération fera l'affaire.
- Finalement, je fais quand même le pont le soir même : mon premier travail de soudure sur la carte. Un fil de données d'un vieux câble micro-USB, entre les soudures de J125-9 et de J126-8, côté pistes ; d'abord le vert, puis je le refais avec le blanc. Trois tests au multimètre, tous bons : la sortie de la Sol 24 et sa diode de roue libre rejoignent de nouveau le connecteur. C'est fonctionnel, pas encore beau : trop d'étain sur la soudure du bas, du flux bruni sur celle du haut. Je n'y touche plus ; je les regarderai de près après le nettoyage à l'alcool. Leçon pour la suite : arrêter d'ajouter de l'étain dès que la pastille est couverte. Et le pont répare la carte, pas la cause : le court-circuit qui a brûlé la piste reste à chercher dans le faisceau du Mini Drop Bank. Photo : `photos/2026-12-08_S4_pont-J125-9_J126-8_fil-blanc.jpg`.
- Le 8 au matin, une supposition : le problème se produisait peut-être quand la bille quittait le mini-playfield. Ce n'est pas absurde : un court-circuit qui contourne une bobine ou une lampe ne débite qu'au moment où le jeu commande cet appareil. Si le jeu actionne la Sol 24 à ce moment-là, ou allume une lampe de la rangée 5, ça collerait. Reste à savoir ce que le jeu déclenche à cet instant, et à inspecter le faisceau du mini-playfield en bougeant à la main le chariot et les cibles.
- Le 8 après-midi : je remplace R153, la résistance de 0,22 Ω coupée de la rangée 5. Une résistance verte neuve à côté des bleues d'origine. Côté pistes, deux soudures brillantes ; côté composants, moins jolies (flux brûlé), mais pas de pont. Les quatre résistances du bloc lisent 0,4 Ω : la coupée est bien remplacée. Prochain contrôle : les entrées du comparateur U15, dont une passe par les soudures de R153. Photos : `photos/2026-12-08_S4_R153-neuve_cote-soudures.jpg` et `photos/2026-12-08_S4_R153-neuve_cote-composants.jpg`.
- Contrôle fait : 2,2 kΩ sur les huit entrées des deux comparateurs U15 et U16, y compris celle qui traverse mes soudures. R153, c'est fini. Prochaine pièce : Q86, le transistor en court-circuit de la même rangée.
- Q86 confirmé en court-circuit avant la coupe (64 mV dans les deux sens), puis remplacé dans l'après-midi par le transistor de rechange (un CDIL TIP102). Debout comme ses voisins, ça a l'air dans le bon sens. Reste à raccourcir les pattes côté pistes, que j'avais laissées longues, et à tout remesurer. Photos : `photos/2026-12-08_S4_Q86-neuf_cote-composants.jpg` et `photos/2026-12-08_S4_Q86-neuf_cote-soudures.jpg`. J'ai repris les soudures avec du flux en pot : mieux. Par contre, j'ai abîmé avec le fer le vernis de R161, la petite résistance couchée juste devant : à mesurer. Mesurée : toujours 2,2 kΩ, ce n'est que le vernis. Pattes raccourcies, et le nouveau Q86 lit 580 mV dans un sens, rien dans l'autre : fini le court-circuit.
- Q91 retesté à ma demande : pareil que son voisin. Et l'ancien Q86 : sa jonction base–collecteur n'a pas claqué, donc pas de raison de toucher à la puce qui le commande. Prochaine pièce : Q82, le gros TIP36C de la Sol 01.
- Q82 confirmé en court-circuit (bip entre les trois pattes). Impossible de passer la pince sous le boîtier pour couper : je le dessoude patte par patte et je soude le TIP36C neuf dans la foulée. Côté pistes, les soudures sont belles. Reste à vérifier le sens de montage. Photo : `photos/2026-12-08_S4_Q82-neuf_cote-soudures.jpg`. Le sens est bon. Fausse alerte au passage : des bips entre le dos du transistor et la masse, mais c'est normal ici, le dos des TIP36C est à la masse. Et surtout, la sortie Sol 01, en court-circuit depuis octobre (0,5 Ω), lit maintenant 190 kΩ comme les autres. L'ancien Q82, testé hors de la carte : ses trois pattes bipent entre elles, complètement claqué. C'était bien lui. Q81, le transistor qui le commande, est sain : il lit comme tous ses semblables. Les trois résistances de l'étage aussi : mêmes valeurs que celles de la Sol 02. Bilan de la journée : R153, Q86 et Q82 remplacés et vérifiés. Q71, le petit transistor tout au début de la chaîne, a fallu le trouver par une mesure (son repère était caché) : sain lui aussi. Prochaine étape : côté machine, chercher ce qui a pu les faire claquer.
- Dernière photo de la soirée : les pattes de Q82 coupées, et mes demi-cercles au stylo pour repérer les pastilles à dessouder. Deux soudures nickel, celle du milieu bosselée : c'est celle reliée au grand plan de masse, qui pompe la chaleur. Je la reprends quand même ce soir : pas vraiment mieux, toujours granuleuse, même si elle couvre bien la pastille. On arrête là : nettoyage à l'alcool d'abord, et si elle reste moche, on la refait proprement à la tresse, plus chaud.
- Pour la prochaine fois, priorité : vérifier qu'il n'y a plus de court-circuit sur la machine. Il me semble qu'après le court-circuit qui avait brûlé la piste, j'avais trouvé une cosse qui touchait directement la masse, et que je l'avais corrigée. Et que le court-circuit ne se montrait que quand certaines ampoules étaient allumées. À confirmer par des mesures. Photo : `photos/2026-12-08_S4_Q82-neuf_cote-soudures_pattes-coupees.jpg`.

## Séance 5 — mercredi 9 et dimanche 13 décembre 2026 : plus de court-circuit, et la remise sous tension se prépare

### Chercher la cause côté machine (9 décembre, ≈ 15 h 30 – 17 h)

- Avant de rebrancher la carte réparée, une seule question : reste-t-il dans la machine de quoi la griller de nouveau ? Première référence : la terre du cordon secteur, à 1 Ω du point de masse de la fiche de l'afficheur.
- Un souvenir me revient en cours de route : la cosse qui faisait court-circuit ne touchait peut-être pas la masse, mais **le cadre métallique autour de la vitre**. Mesure : ce cadre n'est pas relié à la terre (OL). Un court-circuit contre lui ne se verrait donc pas avec une mesure à la terre, mais il pouvait relier deux cosses entre elles. On mesure donc les deux.
- Toute la matrice des lampes, colonnes et rangées, plateau et caisse : OL vers la terre comme vers le cadre. Avec un piège : une ampoule grillée ou absente cache le point entre l'ampoule et sa diode. On le contourne en mesurant en mode diode depuis les rangées : rien non plus.
- La Sol 24 (le Mini Drop Bank, les quatre cibles tout en haut du mini-playfield) : 7,5 Ω, stable même en bougeant le chariot dans tous les sens. Ni masse ni lampe à proximité. Petite correction de mon souvenir : ce dont je suis sûr, c'est que **F103 a fondu au moment où la bille sortait du mini-playfield**. Peut-être quand le jeu remontait les cibles, pas forcément pendant une animation de lampes.
- La Sol 01, la bobine du plongeur : 4,2 Ω, isolée de la masse. Fiches et câbles sains.

### Fin de la section D et contrôles de la carte (13 décembre, ≈ 18 h)

- Les deux sorties du moteur du chariot : OL. **Côté machine, plus aucun court-circuit trouvé.** La cause des pannes reste non prouvée : on ne l'a pas reproduite hors tension.
- Sur la carte : la sortie Sol 01 lit 193 kΩ (j'avais d'abord lu « OL », mais j'étais sur le mauvais calibre). Q86 sans pont, et la masse de la carte à 0,7 Ω de la terre, carte vissée.
- J'avais besoin de voir où on en était. On a fait la liste fermée de ce qui restait avant de rallumer, puis rédigé la remise sous tension progressive (section E du journal) : d'abord la logique sans 50 V, puis le 50 V seul, puis l'éclairage, les lampes, et enfin la Sol 01 toute seule.

### Préparer la première mise sous tension (13 décembre, ≈ 22 h 40 – 23 h)

- L'afficheur cache en partie la carte et ses câbles sont trop courts pour le poser à côté. Solution : je le replie hors de ses rails, écran face en bas sur un isolant. On n'a pas besoin de l'écran pour la toute première étape.
- F112, le fusible de tout le 50 V des bobines (7 A, temporisé), est retiré. Sans lui, pas de 50 V du tout sur la carte. Les cinq fusibles des branches restent en place : la barrière, ce sont les fiches des bobines, toutes débranchées.
- Un fusible que personne n'avait jamais regardé : celui du **filtre secteur**, sous un bouchon « FUSE » à baïonnette (il faut appuyer en tournant). Bussmann MDL 5 A temporisé : c'est la bonne valeur pour une machine en 230 V.
- En passant, sur la carte de l'afficheur, un condensateur 150 µF au bout roussi, près d'un radiateur. Ni gonflé, ni coulé : sans doute la chaleur. À surveiller quand l'écran rallumera.
- Les fiches d'entrée sont branchées (J101, J102, J104, J112, J113, J114, J115). Il reste à brancher la fiche de l'afficheur et le câble du panneau des haut-parleurs (à identifier avant). Ensuite : la première mise sous tension, sans 50 V.

### Photos de la séance

- `photos/2026-12-13_S5_Q82-probable_cote-soudures_apres-reprise.jpg`
- `photos/2026-12-13_S5_porte-fusible-secteur_T5A.jpg`
- `photos/2026-12-13_S5_carte-afficheur_condensateur-150uF-bruni.jpg`

## Lundi 14 décembre 2026 — première mise sous tension (≈ 20 h – 21 h 50)

### Finir la préparation

- Dernier doute avant d'allumer : dans quel sens va la nappe de l'écran ? Je voulais une preuve sur un schéma, pas sur une vieille photo. On a trouvé en ligne le recueil de schémas WPC (sur PinWiki) : sur le connecteur de la carte de commande de l'afficheur, toutes les broches paires sont à la masse, les impaires portent les signaux. Côté écran, l'embase a un cadre détrompeur, et le « 1 » sérigraphié est du côté du fil rouge. C'est bon dans les deux sens.

### E1 : la logique, sans 50 V

- J'allume. Ni fumée, ni odeur, ni crépitement. Juste le « pop » des haut-parleurs.
- Sur la Power Driver, 4 LED allumées. LED2 et LED3 ne sont même pas montées sur ma carte : on en attend donc 5. La manquante, LED1, est le témoin du +12 V des contacts. Mais TP3 mesure bien 12 V : seul le témoin est mort.
- La carte CPU démarre normalement : deux LED quelques secondes, puis celle du milieu qui clignote.
- Les tensions : 5 V (TP2), 15 V (TP1, non régulé, à vide), 21,5 V (TP7), 17,8 V (TP8), et 0,1 V sur TP6, puisque F112 est retiré. Tout est bon.

### L'écran qui restait noir

- Seul problème : l'écran ne s'allume pas. La haute tension est là (+62 V, −105 V, −120 V), mais le +5 V et le +12 V manquent. La carte de l'afficheur tournait « en fantôme », à 2 V, alimentée par les fils de données de la CPU. Sa petite LED s'allumait quand même, faiblement, ce qui nous a trompés un moment.
- Mon intuition : il manque J116. Claude penchait pour J117, d'après une étiquette « fronton » du schéma. Je branche J116 : **l'écran s'allume.**
- Le fin mot, je l'ai demandé moi-même : c'était documenté. La page 3-28 du manuel, dans le dépôt depuis le début, indique que J117 alimente l'afficheur. Mes étiquettes, posées il y a une dizaine d'années, ne suivent pas la numérotation du manuel. Et le compte n'y est pas : j'ai une fiche à 3 fils et deux à 2 fils, là où le manuel en annonce deux à 3 fils et une à 2 fils. À éclaircir avant de brancher le plateau. Sans conséquence : J116, J117 et J118 sont reliées en parallèle sur la carte.
- Ce que j'en retiens : une étiquette de schéma ne dit pas où va vraiment un câble. Il faut lire d'abord la documentation qu'on a déjà. Et une LED témoin allumée ne prouve pas qu'une alimentation est bonne.

### Une dernière surprise avant E2

- En relisant le schéma : J104, que l'on croyait être une entrée, envoie en fait le 50 V alternatif à la carte des flippers, après F112. Remettre F112 alimenterait donc aussi les flippers. Elle sera débranchée pour E2.
- On s'arrête là. F112 est remis en place ce soir, et J104 débranchée dans la foulée. E2 (le 50 V, seul) demain.
- Et non, je ne réordonne pas mes fiches pour coller au manuel : électriquement ça ne change rien, et ce serait autant d'occasions de se tromper en pleine remise sous tension. Si je le fais, ce sera à la toute fin.

### Et une vis perdue

- En fin de soirée, une question mécanique : la cage en fil qui amène la bille au mini-playfield me semble décalée, et une bille passe même à côté. Une discussion Pinside explique que sa sortie doit tomber centrée entre les cibles, mini-playfield vissé en position basse.
- Et là, je me rends compte que je n'ai jamais remis la vis à oreilles qui tient le mini-playfield. Introuvable. Pas question de relever le plateau sans elle, ni de rallumer sans être sûr qu'elle ne traîne pas sur une carte.
- D'après Pinside, l'originale (02-5142) est rare comme des dents de poule, et d'autres propriétaires la remplacent par une vis ordinaire avec une rondelle en caoutchouc. Reste à connaître le filetage, que rien ne documente. Au pied à coulisse : 4,2 mm à l'intérieur de la colonnette. Une vis 8-32 empruntée à un poteau du mini-playfield (4,02 mm) y passe sans accrocher. Ce sera donc très probablement du 10-32.
- Commande passée le 15/12 sur AliExpress : une 10-32 et une 10-24, par sécurité. Et le 20/12… je retrouve la vis originale, dans l'outlane droite, cachée sous un plastique. Les deux autres feront des rechanges.
- La cage, elle, ne sort toujours pas centrée entre les cibles, comme sur les photos de Pinside. Piste du fil : une rondelle posée sur un plastique au lieu d'en dessous, au pied du poteau arrière.

### Photos de la séance

- `photos/2026-12-14_S5_nappe-afficheur_cote-controleur-J603.jpg`
- `photos/2026-12-14_S5_nappe-afficheur_cote-ecran-P2.jpg`
- `photos/2026-12-14_S5_E1_PD-sous-tension_3-LED.jpg`
- `photos/2026-12-14_S5_E1_fronton-sous-tension_5-LED.jpg`
- `photos/2026-12-14_S5_E1_carte-afficheur_D10-allumee.jpg`

## Dimanche 20 décembre 2026 — la vis retrouvée, et l'enquête de la cage

- La vis à oreilles était dans l'outlane droite, cachée sous un plastique. Revissée. Les deux vis commandées feront des rechanges.
- Mais la cage qui amène la bille au mini-playfield ne sort toujours pas centrée entre les cibles. Ce n'était donc pas la vis.
- Le manuel ne détaille ni les colonnes ni les rondelles de la cage. Le fil Pinside parle d'une colonne avant un peu plus haute que l'arrière.
- Les photos de mon démontage d'avril 2014 ont tranché un point : à l'un des deux pieds de la cage, il y avait une colonne à base lisse, filetée aux deux bouts, qui traverse le plateau avec un écrou dessous. Aujourd'hui, à sa place, une colonne creuse tenue par des vis. J'ai dû l'échanger au remontage avec une colonne d'ailleurs, que je n'ai pas encore retrouvée.
- Plan B si elle reste introuvable : caler la cage avec des rondelles, une à la fois, jusqu'à ce que la sortie tombe entre la cible du coin et la suivante.
- En passant sous le plateau : plusieurs vis manquantes (dont une patte du support de la bobine du Mini Drop Bank) et l'écrou d'une glissière métallique près de la cage. À remettre avant les essais de bobines et avant de jouer.

### Photos de la séance

- `photos/2026-12-20_S5_mini-playfield_cage-fixations_1.jpg` à `_6_boucle-sur-plastique.jpg`
- `photos/2026-12-20_S5_mini-playfield_cage-colonne-filetage-interieur.jpg`
- `photos/2014-04-13_demontage_cage-mini-playfield_avant-nettoyage.jpg`, `photos/2014_demontage_colonnes-cage_base-lisse.jpg`
- `photos/2026-12-20_S5_dessous-plateau_vis-manquantes_1.jpg` à `_5.jpg`

## Mercredi 23 décembre 2026 — le 50 V est de retour

- Contrôle hors tension d'abord : cage du mini-playfield déposée, rien qui traîne, plateau redescendu.
- Pointe noire scotchée sur une vis de la carte, une seule main pour mesurer : 5 V sur TP2, puis 72 V sur TP6. Trente secondes après l'extinction, il ne reste presque rien.
- Le 50 V qui alimente les bobines est donc présent, sans aucune bobine branchée pour l'instant. Prochaine étape : le 12 V du plateau, puis l'éclairage général.
- L'éclairage général revient : une fiche allume la tête, l'autre le plateau. Une page du manuel annonçait l'inverse, une autre donnait raison à la machine. Moralité : le manuel se contredit, il faut recouper.
- Un petit « ding » dans les haut-parleurs au démarrage. D'après le manuel, un seul bip veut dire que la carte son va bien.
- L'écran plasma, lui, couine quand il s'allume, comme une roue de caddie mal huilée. À surveiller.
- Les fentes à pièces de la porte s'éclairent aussi. Mais la moitié haute de la tête restait noire. Fusible, ampoules, fils : tout bipait. Et au rallumage, tout s'est allumé. Sans doute un mauvais contact, au fusible F107 ou à la fiche J120, réveillé par les pointes du multimètre.
- Premier passage dans le menu de test. Les capteurs optiques du plateau répondent, ceux des quatre cibles tombantes aussi. Une cible restait enfoncée sans raison : c'était mon multimètre, posé sur le mini-playfield.
- Le seum du jour : en remettant le panneau de l'écran, j'ai marqué le plexiglas que j'avais fait faire sur mesure.
- Fin de séance. À la reprise : resserrer les clips du fusible F107, puis essayer chaque contact à la main.

### Photos de la séance

- `photos/2026-12-23_S5_E3_GI_tete_moitie-haute-eteinte.jpg`
- `photos/2026-12-23_S5_E3_GI_plateau-allume.jpg`

## Vendredi 25 décembre 2026 — le lanceur ne colle plus (≈ 16 h – 17 h 50)

- On commence par le fusible F107 : clips en bon état, un petit coup pour les resserrer, et toute la tête s'éclaire. Le mauvais contact était bien là.
- Avant de brancher les lampes, on vérifie que leurs fils ne touchent ni le 12 V ni le 5 V. Rien. Quatre fiches plus tard, le plateau clignote pour la première fois, et les transistors restent froids.
- Le panneau d'écran est encore sorti : autant en profiter pour les bobines, plutôt que de le démonter une fois de plus. Tout est contrôlé hors tension, un seul fusible alimente les sept premières bobines, main sur l'interrupteur.
- **Le lanceur claque quelques secondes après l'allumage, puis revient.** En octobre, il restait collé dès l'allumage. Le fusible est intact et le transistor remplacé est froid.
- Fausse alerte ensuite : une broche lit dix fois moins que ses voisines. Le schéma montre pourtant deux montages identiques. L'explication était dans ma main : le multimètre n'était pas sur le même calibre. À travers une diode, la valeur change avec le calibre.
- Deuxième groupe : la porte rouge du Sanctum et les déviateurs s'animent. Rien ne reste collé, rien ne chauffe.
- Une erreur corrigée au passage : la bobine au support mal vissé n'est pas celle des mini-cibles, mais celle du déviateur gauche. Plusieurs bobines portent la même référence.
- On s'arrête avant le dernier groupe, celui de la piste brûlée et de mon premier pont de fil. Mieux vaut l'attaquer reposé.

### Photos de la séance

- `photos/2026-12-25_S6_J134-J135-J136-J138_branchees.jpg`
- `photos/2026-12-25_S6_J107_F103-F105-retires.jpg`, `photos/2026-12-25_S6_J130_branchee.jpg`
- `photos/2026-12-25_S6_J127_branchee_F105-remis.jpg`
- `photos/2026-12-25_annotee_schema_J127-broches-8-9.png` (le schéma de la fausse alerte)
