# TP06 — Animations et transitions CSS · SOLUTION COMPLÈTE

Module M104 — Développement des sites web statiques · Studio Nova

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `landing.html` | La landing fournie, avec la ligne `<link ... animations.css>` **décommentée** (Ex. 1 du mode d'emploi) |
| `css/base.css` | Mise en page fournie — **inchangée** (aucune animation ici) |
| `css/animations.css` | **La solution** : les 8 exercices complétés et commentés |
| `assets/` | `visuel.png` et `apercu.png` fournis avec le TP |

Ouvrir `landing.html` dans le navigateur (double-clic) : tout est déjà en mouvement.

## Ce que fait chaque exercice (réponses attendues)

- **Ex. 1 — transition** : `.btn` anime `background`, `transform`, `box-shadow` (0.3 s, `ease`) ; les liens de navbar/pied n'animent que `color`. La syntaxe complète = propriété animée + durée + timing-function (+ délai optionnel).
- **Ex. 2 — délais et transitions multiples** : `.carte-service` anime `transform` (0.35 s) et `box-shadow` avec un délai de `.05s` ; le 2ᵉ bouton du hero démarre avec `transition-delay: .12s` → effet cascade.
- **Ex. 3 — transformations 2D** : l'icône pivote de 8° et grossit de 15 % au survol de sa carte ; `display:inline-block` + `transform-origin:center` sont les deux conditions pour qu'un `span` accepte `transform`.
- **Ex. 4 — flip 3D** : `perspective: 800px` sur `.scene`, `transform-style: preserve-3d` + `rotateY(180deg)` au survol sur `.flip-inner`, `backface-visibility: hidden` sur `.face`. La face arrière est pré-retournée dans `base.css`.
- **Ex. 5 — @keyframes** : `fond` fait osciller `background-position` (le dégradé est étiré à 300 %×300 % pour rester visible), `infinite`.
- **Ex. 6 — sous-propriétés et cascade** : `apparait` (opacity + translateY) avec `both`/`forwards` comme fill-mode ; délais 0 / .15 s / .30 s dans le hero et 0 / .18 s / .36 s pour les témoignages ; `pulse` en `infinite alternate`, mis en pause au survol avec `animation-play-state: paused`.
- **Ex. 7 — accessibilité** : bloc `@media (prefers-reduced-motion: reduce)` qui neutralise durées et itérations (obligatoire dans la grille).
- **Ex. 8 — effets modernes** : zoom `scale(1.08)` + `filter: brightness/saturate` sur le visuel de la carte.

## Correspondance avec la grille d'évaluation (sur 20)

| Critère de la grille | Où c'est corrigé | Points |
|---|---|---|
| Hero animé (dégradé + cascade titre/boutons) | Ex. 5 + Ex. 6 (`fond`, `apparait`) | 3 |
| Boutons et liens avec transitions fluides | Ex. 1 + Ex. 2 | 3 |
| Cartes : survol scale + ombre + icône transformée | Ex. 2 + Ex. 3 | 3 |
| Flip card 3D fonctionnelle | Ex. 4 | 3 |
| Témoignages en cascade (délais + fill-mode) | Ex. 6 | 2 |
| CTA pulsant (infinite + alternate + pause au survol) | Ex. 6 | 2 |
| `prefers-reduced-motion` présent et correct | Ex. 7 | 2 |
| Performance : uniquement transform et opacity | l'ensemble (+ `filter` Ex. 8 uniquement sur le visuel) | 2 |

## Pièges rappelés par le TP (tous évités ici)

1. Animer `width`/`height`/`top`/`margin` (recalcul de mise en page) → on n'utilise que `transform` et `opacity`.
2. Oublier `both`/`forwards` → l'élément saute à son état final ou reste invisible.
3. Oublier `display:inline-block` sur les icônes `span` → `transform` sans effet.
4. Dégradé animé sans `background-size: 300% 300%` → rien ne bouge visiblement.
5. `perspective` oubliée sur `.scene` → la rotation 3D paraît plate.
6. Sur-animer : plus de 4 `@keyframes` ici serait pénalisé ; en garder 3 suffit.
