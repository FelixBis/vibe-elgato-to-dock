# Vol, boost et encart « Mon vaisseau » (conception)

Date : 2026-11-21. Validé par Remi : proposition d'après les captures en vol de l'Arrow (5.0 PTU) et maquette
`scratchpad/maquette/8-encart-vaisseau.png`. Sortie prévue dans une 0.3.x.

## Ce que montrent les captures (Arrow, 60 s en vol)
- Vitesse jusqu'à 99 m/s ; vitesse verticale de −16 à +11 m/s ; altitude radar 0,1–29 m ; altitude (niveau de la mer)
  invalide (3,4e38) → ignorée.
- `g_meter.current` : 1,0 G à l'arrêt, 6,4 G en virage, 14,6 G au plus fort. `g_meter.max` = **pic enregistré**
  (6,6 puis 92 G), pas la limite du vaisseau → aucune couleur sur les G.
- `boost` : `engaged`, `output` (0–1), `reserves` (0–1, tombée à 97,7 % puis remontée), `critical` (jamais vu).
- `hydrogen_fuel` envoyé sur l'Arrow (0,99), absent sur le Prospector ; `quantum_fuel` jamais envoyé.

## Objectifs
- **Ship Display** (touche + molette) : nouvelles valeurs, après `gimbals` :
  `ship` (vaisseau), `speed`, `vertical_speed`, `radar_altitude`, `g_force`, `boost`, `hydrogen`.
  - `ship` : constructeur court en libellé (« Anvil »), nom du modèle en valeur (« Arrow »), état en dessous (« En vol » /
    « Posé ») ; taille du texte adaptée à la longueur du nom, raccourci au-delà de 12 caractères.
  - `speed` « 99 m/s » ; `vertical_speed` « +11 m/s » / « −16 m/s » ; `radar_altitude` « 29 m » ; `g_force` « 6,4 G »
    (sans jauge) ; `boost` réserve en % avec jauge (vert ≥ 50 %, orange 25–50 %, rouge < 25 % ou `critical`),
    libellé « Boost ▲ » quand il est engagé ; `hydrogen` en % avec jauge, « — » si le jeu ne l'envoie pas.
  - Disponible si la section `vehicle` est fraîche et le perso assis (`actor` absente = assis), sinon « — ».
- **Appli web** :
  - instruments ajoutés : `vertical_speed`, `g_force`, `boost` (vitesse, altitude radar, hydrogène existent déjà) ;
  - `shipStatus` gagne `model` (`{ code, manufacturer, manufacturerShort, type, typeLabel }` ou `null`) et
    `boostEngaged` ;
  - **encart « Mon vaisseau »** : nouveau type de case `ship_card` dans les vues (taille 2 = complet : badge, nom,
    constructeur · type, pastilles en vol / posé, mode, rôle, boost ; mini-tableau boucliers, coque, puis hydrogène,
    armes ou leurres s'ils sont disponibles ; siège — taille 1 = compact) ; même encart en tête de l'onglet Vaisseau.
- **Constructeurs** : petite liste intégrée (code → nom court, nom complet) ; code inconnu → le code lui-même.
- Textes FR + EN, contrat OpenAPI, README, journal.

## Non-objectifs
- Caractéristiques du vaisseau (taille, équipage, soute, prix) : absentes de l'API, pas de base externe.
- Altitude au niveau de la mer, quantum (non envoyés).
- Changer les actions existantes autres que Ship Display.

## Laissé au constructeur
Noms des fichiers et fonctions, découpage des tests, mise en page fine de l'encart, textes définitifs.
