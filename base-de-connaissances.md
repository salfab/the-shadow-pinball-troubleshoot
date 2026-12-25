# Base de connaissances — Bally *The Shadow*

Pour les prochains services du flipper : ce qui reste à traiter, et ce qu'il faut regarder en premier si un problème revient. Le détail des mesures est dans `journal-diagnostic-the-shadow.md`, sous la référence indiquée.

Dernière mise à jour : 25/12/2026.

**Certitude :** *confirmé* = mesuré ou vu ; *probable* = très bon indice, pas encore prouvé ; *hypothèse* = à vérifier.

## 1. Remarqué, pas encore traité

### À faire avant les essais de bobines ou les premières parties

| Point | Ce qui a été vu | À faire | Quand | Référence |
|---|---|---|---|---|
| **Clips du fusible F107 lâches** | Le fusible tourne et bouge dans ses clips, plus que les autres. Le haut de la tête s'est éteint, puis rallumé après manipulation | ✅ Resserrés le 25/12, toute la tête s'allume. Vérifier qu'elle ne s'éteint plus | À surveiller | S5-E3-GI-7, S5-E3-GI-8, S6-F107 |
| **Vis manquantes sous le plateau** | Au moins une patte du support du **déviateur gauche** (bobine AE-25-1000, manuel p. 2-24) ; liste à compléter | Remettre les vis, pas plus longues que leurs voisines pour ne pas percer le plateau | Avant les parties | S5-MECA-VIS-MANQ, S6-MECA-VIS |
| **Porte rouge du Sanctum qui s'enclenche plusieurs fois à l'allumage** | Vu le 25/12. Le jeu réessaie peut-être parce qu'il ne voit pas changer le contact 51 (*hypothèse*) | Dans T.1, bouger la porte à la main : le contact 51 doit être fermé porte baissée. Puis lire le rapport de test | Écran remis | S6-E5-SOL08-16 |
| **Écrou manquant** | Glissière métallique près de la cage du mini-playfield | Mesurer la tige, remettre un écrou | Avant les parties | S5-MECA-VIS-MANQ-2 |
| **Cage du mini-playfield décalée** | Une colonne d'origine (base lisse, filetée aux deux bouts) a été remplacée par une colonne creuse. Cage déposée hors de la machine le 22/12 | Retrouver la colonne, sinon caler avec des rondelles | Avant les parties | S5-MECA-CAGE-15 à -18 |

### Peut attendre une prochaine révision

| Point | Ce qui a été vu | À faire | Référence |
|---|---|---|---|
| **Fusible F108** | Dépôt brun dans le verre ; il conduit | Le remplacer par un 5 A temporisé neuf, vérifier le clip | G2, G3 |
| **Fusibles F101, F102, F105** | Vert-de-gris sur les embouts ; ils conduisent | Les remplacer (3 A temporisé), nettoyer les clips, vérifier leur serrage | S4-FUS |
| **Écran qui couine à l'allumage** | Bruit de « roue de caddie mal huilée ». Écran fatigué ou haute tension : *hypothèses* | Surveiller l'image (lignes pâles ou manquantes) | S5-BRUIT |
| **Condensateur roussi, carte de l'écran** | 150 µF 160 V, gaine brunie, ni gonflé ni fuyant | Remplacement préventif possible | S5-DMD-CONDO |
| **LED1 de la Power Driver éteinte** | Le +12 V est présent : LED1 ou R193 est défaillante | Remplacer. Simple témoin, sans effet sur le jeu | S5-E1-4 |
| **Plexiglas sur mesure du panneau d'écran marqué** | Marques faites en remettant le panneau, le 23/12 ; profondeur non vérifiée (`photos/2026-12-23_S5_plexiglas-panneau-ecran_marques.jpg`) | Laver à l'eau savonneuse, puis juger. **Ni alcool, ni produit à vitres, ni chiffon sec.** Savoir de quel côté est l'impression avant tout polissage. Protéger la face avant à chaque dépose | Séance du 23/12 |
| **Soudure du milieu de Q82** | Aspect granuleux, mesures bonnes | Nettoyer à l'isopropanol, juger, refaire si besoin | S4-Q82-NEUF |

## 2. Si le problème revient : où regarder d'abord

| Symptôme | Cause trouvée sur cette machine | Certitude | Premier contrôle, hors tension |
|---|---|---|---|
| **Moitié haute de la tête éteinte** (petites ampoules) | Mauvais contact du fusible F107 dans ses clips | *Probable* | Le fusible tourne-t-il ? Sinon : fil vert de J120, position 5. **Un bip ne suffit pas** : F107 bipait alors que le contact était douteux |
| **Écran noir, carte processeur qui démarre** | Fiche à 3 fils étiquetée « J116 » débranchée : l'écran n'avait ni +5 V ni +12 V | *Confirmé* | Cette fiche est-elle bien enfoncée ? |
| **Bobine du lanceur (Sol 01) collée** | Transistor Q82 en court-circuit | *Confirmé* (la raison de sa mort reste inconnue) | Couper tout de suite. Contrôler Q82. Remplacé le 08/12 ; premier essai réussi le 25/12 (S6-E5-SOL01) |

## 3. Quel circuit éclaire quoi

Tableau de la p. 2-42 du manuel, croisé avec le schéma de la Power Driver. J120, J121 et J119 ont été vérifiées sur la machine.

| Circuit | Zone | Fiche | Fusible | Triac |
|---|---|---|---|---|
| 01 | Bas du plateau | J121 (1 et 7) | F110 | Q18 |
| 02 | Haut gauche du plateau | J121 (2 et 8) | F109 | Q10 |
| 03 | Bas de la tête | J120 (3 et 9) | F108 | Q14 |
| 04 | Haut de la tête | J120 (5 et 10) | F107 | Q16 |
| 05 | Haut droit du plateau, et porte avant par J119 | J121 (6 et 11) | F106 | Q12 |

## 4. Pièges de la documentation

- **La p. 3-28 du manuel inverse J120 et J121.** Se fier à la p. 2-42 (S5-DOC-GI).
- **Les étiquettes J116, J117 et J118 ne correspondent pas forcément au manuel.** Ces trois embases portent les mêmes tensions. Ne jamais y mêler J119, qui porte l'alternatif de l'éclairage.
- **Les grosses ampoules de la tête sont des flashers** : elles ne s'allument pas avec l'éclairage général (p. 3-7).
- **Porte avant ouverte, ne pas croire la machine sans danger.** Le manuel (p. 1-14) dit que les bobines et les flashers sont coupés, mais le témoin du +20 V (LED5) reste allumé porte ouverte sur cette machine (S5-E3-T1).
- **Un seul « ding » à l'allumage** signifie que la carte son va bien (p. 1-50).

## 5. Pièges de mesure

- **Sorties des bobines (embases J127 et J130, fiches débranchées, noire sur TP5, rouge sur la broche) : la valeur dépend du calibre**, car le courant passe par une diode. Valeurs saines sur cette carte : environ 155 à 195 kΩ, ou hors calibre, sur **200 kΩ** ; environ 0,8 à 1,0 MΩ sur **2 MΩ**. Toujours comparer sur le même calibre. Une valeur proche de 0 signale un transistor en court-circuit (M4, S6-DOC-J127, S6-J127-EMBASE-3).
