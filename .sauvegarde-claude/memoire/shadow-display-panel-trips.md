---
name: shadow-display-panel-trips
description: "Regrouper le travail pour limiter les déposes du panneau d'écran (câbles trop courts, plexiglas sur mesure qui se raye)"
metadata:
  node_type: memory
  type: project
  originSessionId: 67a0b140-c89f-4ca5-be8f-b924fa2c867f
  modified: 2026-12-23T19:06:19.949Z
---

Les câbles de l'afficheur sont trop courts : panneau en place, l'écran se voit mais le bas de la Power Driver est caché ; panneau sorti, c'est l'inverse. Plan proposé le 23/12/2026, en deux déposes, que l'utilisateur a demandé de mémoriser :

1. **Panneau sorti** : resserrer les clips de F107 (rappel demandé, à faire avant tout rallumage), mesurer les lampes hors tension, brancher J134–J138.
2. **Panneau en place** : finir les contacts dans T.1, tester les lampes dans le menu.
3. **Panneau sorti** : rebrancher les bobines, un groupe à la fois, en vérifiant sans écran que rien ne colle à l'allumage. Plan à réévaluer avant cette étape.
4. **Panneau en place** : tester les bobines et le moteur dans le menu (T.4).

**Why:** chaque dépose risque de rayer le plexiglas sur mesure, déjà marqué le 23/12/2026, et les allers-retours agacent l'utilisateur.

**How to apply:** avant de demander une dépose ou une remise du panneau, regrouper tout ce qui peut se faire dans la même position. Rappeler le film sans colle sur le plexi, les rails dépoussiérés et le cordon débranché. Pas de rallonge bricolée sur l'alimentation de l'écran (plus de 100 V). L'état d'avancement est en tête de `journal-diagnostic-the-shadow.md`. Voir [[shadow-diagnostic-method]] et [[shadow-knowledge-base]].
