# Wiki Log

Append-only chronological record of all wiki operations.

Format: `## [YYYY-MM-DD] <operation> | <description>`

---

## [2026-12-03] Feature | Classement des variétés : notes en demi-étoiles

Demande de Pik : pouvoir mettre 3,5 ou 4,5 sur les 4 notes (goût, odeur, texture, facilité d'extraction). Le stockage acceptait déjà les décimales (colonnes `FLOAT` Postgres et SQLite local, Pydantic `ge=0, le=5`), et l'affichage `Stars` gérait déjà le remplissage partiel : seul `StarInput` était limité aux entiers. Nouveau `StarInput` : deux zones de clic par étoile (gauche = x,5, droite = x), remplissage partiel au survol, étoiles 30 px pour le tactile, re-clic sur la valeur = effacer. Note chiffrée ajoutée à côté des étoiles dans la modale de détail. Moyenne, tri et export CSV inchangés (déjà en décimal). `tsc` OK. Validé par Pik.

### Files modified
- `frontend/src/pages/ClassementVarietes.tsx`
- `wiki/frontend/pages.md`, `wiki/roadmap.md`, `wiki/log.md`, `CHANGELOG.md`

## [2026-11-19] Décision | Intégration des capteurs climat : CresControl & Home Assistant

Étude du CresControl Pro Climate Bundle (Crescience) pour GrowManager et Home Assistant. Décision : connecteur CresControl unique à deux modes (autonome : l'appli Android parle au WebSocket local ; serveur : connecteur dans le backend Docker, HA lit via l'API REST GrowManager), aucune dépendance au cloud Crescience, la régulation reste dans le boîtier. Connecteur Home Assistant générique séparé pour les autres matériels (dont OpenGrowBox). Écartés : intégration HA communautaire comme socle, dépendance à OpenGrowBox. Aucune modification applicative. Voir ADR-012 dans [[architecture/decisions]] et la section « Capteurs climat » de [[roadmap]].

### Files modified
- `wiki/roadmap.md`, `wiki/architecture/decisions.md`, `wiki/index.md`, `wiki/log.md`

---

## [2026-11-18] Fix | App mobile : le clavier ne masque plus les champs

Signalé par Pik : sur l'APK, le clavier passait par-dessus les champs en cours de saisie. Cause : bord à bord imposé par targetSdk 36, `adjustResize` ignoré, et le listener d'insets de Capacitor 7 (`adjustMarginsForEdgeToEdge: force`) ne tient compte que des barres système. Correctif : `MainActivity` personnalisée (marge basse = max(barres système, clavier)) copiée par la CI, et recentrage JS du champ actif (`focusin` + `resize`, écran tactile uniquement). `tsc` OK, Java compilé par la CI uniquement. Validé par Pik. Voir [[bugs/clavier-masque-champs-mobile]].

### Files modified
- `frontend/native/android/MainActivity.java` (nouveau), `frontend/src/utils/keyboardScroll.ts` (nouveau), `frontend/src/main.tsx`, `.github/workflows/android-apk.yml`
- `wiki/bugs/clavier-masque-champs-mobile.md` (nouveau), `wiki/features/mobile-app.md`, `wiki/roadmap.md`, `wiki/index.md`, `CHANGELOG.md`

---

## [2026-11-18] Fix | Capteurs Govee : vraie cause d'erreur + nouvel essai automatique

Après le déploiement de la v3.19.0, les deux H5179 sont passés hors ligne. Diagnostic avec Pik : logs `502 Bad Gateway` / `read operation timed out`, test serveur → Google OK, Govee `504` en IPv4 (pas d'IPv6 chez Govee). Panne côté Govee, aucune régression. Le message « Aucune donnée — vérifier device_id et SKU », affiché pour toute erreur, induisait en erreur. Correctif : lecture V2 qui renvoie la cause, nouvel essai sur erreur passagère, délais 20 s (fond) / 12 s (manuel), lecture manuelle en parallèle. Testé avec des réponses Govee simulées (504 puis OK, délais dépassés, 502, 401, 429, code 400, ConnectError, capacités vides) et sur la route `/api/govee/poll`. Validé par Pik. Voir [[features/sensor-integration#Résilience aux pannes de l'API Govee (2026-11-18)|la section]].

### Files modified
- `backend/app/services/govee_poller.py`, `backend/app/routers/capteurs.py`
- `wiki/features/sensor-integration.md`, `wiki/roadmap.md`, `CHANGELOG.md`

---

## [2026-11-18] Feature | Sexe des plantes & reproduction (graines régulières)

Préparation des runs en graines régulières et de la création de graines. Option B retenue par Pik (sexe + traçabilité reproduction), avec une simple case « conservée pour la repro » au lieu d'un statut dédié. Sexe sur la plante (inconnu par défaut pour une régulière, femelle sinon, hérité par les clones), sexage rapide, « Écarter les mâles » qui épargne les plantes conservées, collecte de pollen depuis une plante, plante mère réelle dans les croisements, liste des plantes candidates. Migration avec backfill unique (tout en femelle sauf les régulières). Correctif au passage : `PlantRead` filtrait les champs clonage (`nom_plant_mere`, `statut_clone`, `nb_clones`…) en mode serveur, ils sont maintenant renvoyés. Testé sur SQLite (routes FastAPI réelles + migration locale v5 → v6), `tsc` OK. Validé par Pik. Voir [[features/plant-lifecycle#Sexe & reproduction (2026-11-18)|la section]].

### Files modified
- `backend/app/models/all_models.py`, `backend/app/db_init.py`, `backend/app/schemas/culture.py`, `backend/app/schemas/croisement.py`, `backend/app/routers/cultures.py`, `backend/app/routers/croisement.py`
- `frontend/src/api/cultures.ts`, `frontend/src/api/croisement.ts`, `frontend/src/components/culture/PlantesTab.tsx`, `frontend/src/components/culture/CollectePollenModal.tsx` (nouveau), `frontend/src/pages/Croisement.tsx`
- `frontend/src/local/schema.ts`, `frontend/src/local/db.ts`, `frontend/src/local/handlers/cultures.ts`, `frontend/src/local/handlers/cultures-helpers.ts`, `frontend/src/local/handlers/croisement.ts`
- `wiki/features/plant-lifecycle.md`, `wiki/database/database-culture.md`, `wiki/database/database-overview.md`, `wiki/frontend/pages.md`, `wiki/features/mobile-standalone.md`, `wiki/roadmap.md`, `CHANGELOG.md`

---

## [2026-11-08] Fix | Suivi des constantes : fenêtre 72h + comparaison N-1

Ajout d'une fenêtre 72h entre 48h et 7j (agrégée à l'heure côté backend car > 48h). Correction de la courbe année précédente en 6h/24h/48h : la fusion se faisait par index alors que les relevés N-1 (import CSV) n'ont pas le même pas que les relevés live en données brutes. Appariement par horodatage avec tolérance (15 min brut, 90 min horaire). Validé par Pik. Voir [[features/sensor-integration#Comparaison année précédente (N-1) — fix 2026-11-08|la section]].

### Files modified
- `frontend/src/pages/SuiviConstantes.tsx`
- `wiki/features/sensor-integration.md`, `wiki/frontend/pages.md`, `wiki/roadmap.md`, `CHANGELOG.md`

## [2026-11-06] Fix | Capteurs hors ligne : valeurs masquées

Un capteur déconnecté (icône Wi-Fi barrée) affichait encore ses dernières valeurs en couleur. Désormais, au-delà de 15 min sans lecture : `--` partout, carte grisée, libellé « Hors ligne depuis X » (min < 1 h, h jusqu'à 48 h, j jusqu'à 30 j, puis « Hors ligne »). Choix de `--` plutôt que 0 (0 est une vraie valeur et colorerait le VPD). Graphiques inchangés. Validé par Pik. Voir [[features/sensor-integration#Statut hors ligne (2026-11-06)|la section]].

### Files modified
- `frontend/src/utils/sensorStatus.ts` (nouveau), `frontend/src/pages/SuiviConstantes.tsx`, `frontend/src/pages/Dashboard.tsx`, `frontend/src/pages/Parametrage.tsx`
- `wiki/features/sensor-integration.md`, `wiki/roadmap.md`, `CHANGELOG.md`

## [2026-11-04] Décision | Données standard : chantier 2 (breeders) abandonné

Un catalogue de 178 breeders et un bouton « Charger les breeders standard » avaient été préparés (non livrés). Décision de Pik : liste bien trop grande, un grower amateur n'aura jamais tous ces breeders dans son catalogue. Code retiré, aucune modification applicative. Voir [[features/donnees-standard#5. Chantier 2 : breeders, puis variétés|la section 5]].

### Files modified
- `wiki/features/donnees-standard.md`, `wiki/roadmap.md`, `wiki/architecture/decisions.md`, `wiki/index.md`

## [2026-11-04] Feature | Données standard : chantier 1 (listes de Paramétrage)

Boutons « Tout charger » et « Charger les valeurs standard » par section dans Paramétrage, standard unique `frontend/src/data/standard-parametres.json` (42 listes, 261 valeurs, construit depuis la base de prod de Pik avec ses arbitrages). Démarrage vide : `LISTE_DEFAULTS` supprimé des deux côtés, seules les valeurs verrouillées sont seedées ; types de stock Fleur, Trim, WPFF, Hash, Rosin verrouillés. Fournisseurs des packs de graines sur la liste paramétrable (migration unique table vers liste). Doublons comparés sans casse ni accents, y compris à l'ajout en mode autonome (corrigé). `govee_config` exclue. Validé par Pik. Voir [[features/donnees-standard#4bis. Chantier 1 : réalisation (validé 2026-11-04)|la réalisation]].

### Files modified
- `backend/app/routers/parametre.py`, `backend/app/db_init.py`
- `frontend/src/data/standard-parametres.json` (nouveau), `frontend/src/api/parametres.ts`, `frontend/src/pages/Parametrage.tsx`, `frontend/src/components/NouveauPackModal.tsx`, `frontend/src/local/seeds.ts`, `frontend/src/local/handlers/parametres.ts`
- `wiki/features/donnees-standard.md`, `wiki/roadmap.md`, `wiki/architecture/decisions.md`, `wiki/api/api-infrastructure.md`, `wiki/index.md`, `CHANGELOG.md`

## [2026-11-01] Décision | Données standard : démarrage vide + boutons

Révision par Pik : rien n'est rempli à l'installation, le standard se charge uniquement par les boutons de Paramétrage (global + par section). Les types de stock testés par égalité dans le code passent sous cadenas (ADR-009). ADR-011 révisé. Voir [[features/donnees-standard]].

## [2026-11-04] Feature | Suivi de culture : action « Détection d'une carence »

Demandé par Pik : troisième action de détection dans Mesures & Soins, avec choix de la carence dans une liste paramétrable.

**Frontend :**
- `actionTypes.ts` : nouvelle action `detection_carence` (🍂, après `detection_parasite`), champs `carences` (nouveau type `multi_liste` + `listeNom: 'carences'`) et `intensite`. `formatActionParams` gère les tableaux (jointure par virgule, tableau vide ignoré).
- `ActionModal.tsx` : composant `MultiListeField` (pastilles cliquables, sélection multiple) branché sur `useParametreListe`.
- `Parametrage.tsx` : nouvelle section « Suivi de culture » avec la liste `carences`.
- `local/seeds.ts` : défaut `carences` pour le mode standalone.

**Backend :** `routers/parametre.py` `LISTE_DEFAULTS["carences"]` (12 éléments, seedé au démarrage si la liste est vide) ; `routers/cultures.py` + `local/handlers/cultures-helpers.ts` : `detection_carence` ajouté aux actions informationnelles.

Aucune migration. Voir [[database/database-culture]]. Validé par Pik.

---

## [2026-11-03] Fix | SensorDayChart : échelle Y automatique selon les données du jour

Demandé par Pik : dans la modale jour du calendrier global et le panneau jour du calendrier de culture, les courbes température / humidité / VPD étaient plates (domaine fixe 10-40 °C, 0-100 %, 0-3 kPa).

**`components/SensorDayChart.tsx` :** `METRICS` porte `minSpan`, `step`, `bounds` au lieu de `domain`. Nouveau helper `computeDomain()` : min/max des moyennes horaires affichées (tous capteurs) + marge 10 %, écart minimum (2 °C / 5 % / 0,2 kPa), arrondi au pas (1 °C / 5 % / 0,1 kPa), bornes humidité 0-100 et VPD ≥ 0. Ticks arrondis à 2 décimales. Un seul composant, donc les deux calendriers restent identiques. Voir [[features/sensor-integration]].

Aucune migration. Validé par Pik.

---

## [2026-11-03] Feature | Calendrier global : compteurs par jour, libellés lampe, bloc capteurs jour / nuit

Demandé par Pik : sur `/calendrier`, 20 « events » et 8 « arrosages » affichés pour 5 actions et 1 arrosage (une action par plante).

**`CalendrierGlobal.tsx` :**
- Helper `compterDistincts()` : clé `jour|id_culture|type_action` (événements) ou `jour|id_culture` (arrosages, traitements). Appliqué aux stats du mois et à l'en-tête de la DayModal. Deux cultures arrosées le même jour = 2 (choix par culture).
- DayCell : suppression du `×N`, nombre de plantes en `title`. DayModal : « N plantes » par type.
- `actionMeta()` : repli sur `ACTION_MAP` (actionTypes.ts) avant le code brut.

**Bloc capteurs `components/SensorMonthChart.tsx` (nouveau), sous les stats :**
- Logs du mois via `capteursAPI.getLogs` (moyennes horaires backend > 48 h), une série par capteur.
- Nouveau `GET /api/calendrier/horaires-lampe?date_fin=` (backend `routers/calendrier.py` + miroir `local/handlers/transverses.ts`, `getHorairesLampe` dans `api/calendrier.ts`) : actions `horaires_lampe` (`heure_debut`/`heure_fin`) jusqu'à date_fin, dédoublonnées par (culture, jour), avec `id_espace` de la culture.
- `buildSegments()` : segments jour [allumage, extinction[ et nuit jusqu'au prochain allumage, horaire en vigueur chaque jour (dernier ≤ date, espace du capteur), extinction après minuit gérée, segment > 12 h coupé en 2 (1/2, 2/2). Sans horaire : 0h-12h / 12h-24h.
- Résumé par capteur moyenne jour / nuit ; courbes sur axe temps numérique, point plein = jour, creux = nuit, infobulle avec la période exacte.
- Mode autonome : pas de capteurs → « Aucune donnée capteur ce mois-ci ».

Aucune migration. Validé par Pik.

### Files modified
- `frontend/src/pages/CalendrierGlobal.tsx`, `frontend/src/components/SensorMonthChart.tsx` (nouveau), `frontend/src/api/calendrier.ts`
- `backend/app/routers/calendrier.py`, `frontend/src/local/handlers/transverses.ts`
- `CHANGELOG.md`, `wiki/log.md`, `wiki/frontend/pages.md`, `wiki/api/api-calendrier.md`

## [2026-11-03] Feature | Actions : cible multi-plantes, photos retirées de la modale, action 📷 automatique depuis la galerie

Demandé par Pik : pouvoir cibler un groupe de plantes dans les actions, comme pour les arrosages.

**ActionModal.tsx :**
- Cible en pills (même UX qu'ArrosageModal) : 🏠 Espace uniquement / 🌿 Toutes les plantes / plantes une par une. Tout décoché → retour à « Toutes les plantes ». `initialPlantId` → plante précochée.
- Plusieurs plantes → une action par plante, envoyées séquentiellement (effets de statut appliqués plante par plante).
- `requiredPlantStatut` : action visible seulement si toutes les plantes cochées ont le statut ; action désélectionnée si la sélection devient incompatible.
- Catégorie `photo` retirée de la modale (zone upload supprimée). Le type `photo` reste dans `actionTypes.ts` pour l'affichage des actions existantes.

**Action 📷 automatique :**
- Backend `routers/photos.py` : helper `_sync_photo_action(db, id_culture, id_plant, jour)` appelé à l'upload et à la suppression. Une action `photo` par (culture, plante ou NULL, jour), `parametres.nb_photos` = nb de photos du jour, `auto: true` à la création. Supprimée à 0 photo. Culture déduite de la plante si `id_culture` absent ; photo hors culture ignorée.
- Mode autonome : miroir `syncPhotoAction` dans `local/handlers/photos.ts`.
- `PhotoGallery.tsx` : invalidation de `['calendrier']` après upload/suppression.
- Les photos existantes n'ont pas d'action rétroactive (backfill non fait).

**Mode autonome stats :** `local/handlers/cultures.ts` aligné sur la correction arrosages de la 3.14.3 (regroupement par jour, litres, `preparation_tco` exclue, `volume_arrosage_total_l`). Oubli de la 3.14.3 : seul le backend serveur avait été corrigé.

Aucune migration. Validé par Pik.

### Files modified
- `frontend/src/components/culture/ActionModal.tsx`, `frontend/src/components/culture/PhotoGallery.tsx`
- `backend/app/routers/photos.py`, `frontend/src/local/handlers/photos.ts`, `frontend/src/local/handlers/cultures.ts`
- `CHANGELOG.md`, `wiki/log.md`, `wiki/frontend/pages.md`

## [2026-11-03] Fix | Stats culture : arrosages regroupés par jour et affichés en litres

Signalé par Pik : 106 « arrosages » affichés alors qu'il arrose plusieurs plantes en une fois, et graphique illisible (une barre par action, en mL, dates répétées).

**Cause :** `ArrosageModal` crée une action par plante sélectionnée (`volume_l` = volume par plante) ; `GET /cultures/{id}/stats` renvoyait une entrée par action, `preparation_tco` incluse.

**Corrections :**
- Backend (`get_stats`, `routers/cultures.py`) : `arrosages` = une entrée par jour `{date, volume_l, volume_eau_l, volume_engrais_l, volume_tco_l, nb_actions, nb_plantes}` (`nb_plantes` null si action globale). Somme des `volume_l` du jour (par plante pour les actions individuelles, total pour une action globale). `preparation_tco` exclue. Nouveau champ `volume_arrosage_total_l`.
- Frontend (`StatsTab.tsx`, type `Stats` dans `api/cultures.ts`) : case « Jours d'arrosage » + total en L ; graphique en L, barres empilées par type, axe JJ/MM, moyenne par arrosage, infobulle détaillée.

Aucune migration. Validé par Pik.

### Files modified
- `backend/app/routers/cultures.py`, `frontend/src/api/cultures.ts`, `frontend/src/components/culture/StatsTab.tsx`
- `CHANGELOG.md`, `wiki/log.md`, `wiki/frontend/pages.md`

## [2026-11-01] Fix | Calendrier de suivi de culture : légende, regroupement des icônes, récoltes prévues

Signalé par Pik : la légende (pastilles de couleur) ne correspondait à rien dans les cases (emojis seuls), et l'icône « Récolte prévue » n'apparaissait jamais sur les dates de récolte attendues.

**Causes :**
- Les cases n'affichaient aucune couleur de catégorie : la légende n'avait pas d'équivalent visuel.
- La fenêtre de récolte côté calendrier n'utilisait que `plant.date_debut_flo` (rempli uniquement par l'action « Début floraison » sur la plante), alors que le backend (`_compute_harvest_date`, bandeau culture) se rabat sur `culture.date_debut_floraison` puis `culture.date_passage_12_12`.
- Affichage prévu pour une seule plante : une ligne par plante dans chaque case.
- Cases vides en blanc en mode nuit (classe Tailwind invalide `dark:bg-gray-700/50/30`).

**Corrections (`CalendrierCulture.tsx`) :**
- Actions regroupées par type dans les cases : icône + `×N` + trait de couleur de la catégorie sous l'icône (même couleur que la légende). Max 6 types par case, infobulle avec libellé et plantes.
- Légende : ajout de la catégorie Photo.
- Helper `computeHarvestRange()` : même chaîne de repli que le backend (plante → floraison culture → 12/12 culture), plantes récoltées/séchage/curing/prête/abandonnées exclues. Nouvelles props `dateDebutFloraison` et `datePassage1212` passées par `Culture.tsx`.
- Fenêtre de récolte : une ligne ⏳ par variété avec `×N` plantes (max 3 par case). Les actions `recolte_prevue` stockées ne sont plus affichées en double les jours couverts par la fenêtre.
- Encadré « Récoltes prévues » regroupé par variété et trié par date, message explicite tant qu'aucune floraison n'est saisie, mention des plantes sans durée de floraison connue (clone, variété non renseignée), variantes mode nuit.

Aucune migration. Validé par Pik. Reste ouvert : l'action `passage_12_12` est gérée par le backend mais absente du catalogue d'actions (voir roadmap).

### Files modified
- `frontend/src/components/culture/CalendrierCulture.tsx`, `frontend/src/pages/Culture.tsx`
- `CHANGELOG.md`, `wiki/frontend/pages.md`, `wiki/roadmap.md`

## [2026-10-30] Fix | PPFD / DLI tient compte de l'intensité du dimmer

Signalé par Pik : lampe à 30 % mais PPFD calculé sur les 550 W bruts (955 µmol/m²/s au lieu d'environ 286). `StatsTab.tsx` utilise maintenant `puissance_w × dernier puissance_apres / 100` (action `intensite_lampe` la plus récente par date, bornée 0 à 100, 100 % par défaut). Formules inchangées : PPFD = W effectifs × 2,5 µmol/J ÷ surface ; DLI = PPFD × heures × 0,0036. Case Lampe : W effectifs + « X % de N W · surface ». Aucune migration. Validé par Pik.

### Files modified
- `frontend/src/components/culture/StatsTab.tsx`
- `CHANGELOG.md`, `wiki/roadmap.md`

## [2026-10-30] Décision | Données standard : décisions de Pik

Plan validé. Vérification par nom avant insertion (indispensable avec un bouton pressable plusieurs fois, environ une demi-journée d'effort en plus). Rien d'automatique à la mise à jour : standard complet à la première installation, puis bouton « Compléter avec les valeurs standard » qui réajoute tout ce qui manque. Pas de variétés. Fournisseurs des packs de graines sur la liste paramétrable (option A, find-or-create dans la table `Fournisseur`). ADR-011 validé. Voir [[features/donnees-standard]].

### Files modified
- `wiki/features/donnees-standard.md`, `wiki/roadmap.md`, `wiki/architecture/decisions.md`, `wiki/index.md`

## [2026-10-30] Plan | Données standard pré-remplies (listes, breeders, variétés)

Demande de Pik : faire de ses valeurs de Paramétrage le standard livré à tous (chantier 1), puis pré-remplir les breeders et éventuellement les variétés (chantier 2). Décision Pik : inséré en base pour tout le monde via les mises à jour Play et Docker, jamais d'écrasement des données existantes, doublons tolérés. Constat : le seed actuel ne touche que les listes vides et les valeurs par défaut sont dupliquées backend / autonome. Plan proposé : JSON unique partagé + seed versionné additif. Recommandation : breeders oui, variétés non en base (catalogue de suggestion possible). Rien n'est lancé. Voir [[features/donnees-standard]].

### Files modified
- `wiki/features/donnees-standard.md` (nouveau), `wiki/roadmap.md`, `wiki/architecture/decisions.md` (ADR-011 brouillon), `wiki/index.md`

## [2026-10-28] Feature | Catégorie d'actions « Training & Taille »

Demande de Pik : toutes les techniques de training (SOG, SCROG...) avec une intensité comme pour la défoliation, dans une catégorie dédiée plutôt que dans Mesures & Soins (trop chargée). Nouvelle catégorie `training` (« Training & Taille », `bg-emerald-600`) avec 11 nouvelles actions + Défoliation, Étêtage, Pinçage et Mise en place du filet déplacés (le filet reste une action distincte de la mise en place SCROG : on peut poser un filet sans palisser). Échelle commune `INTENSITE_OPTIONS` (`legere`/`normale`/`forte`/`intense`), `lourde` historique affichée « Forte ». Nouveau helper `formatActionParams()` pour afficher les paramètres avec leurs libellés. Aucune migration (type_action VARCHAR, détails dans `parametres`). Clés `palissage` et `lollipopping` reprises du rapport PDF backend où elles existaient déjà. Validé par Pik.

### Files modified
- `frontend/src/components/culture/actionTypes.ts`, `frontend/src/components/culture/CalendrierCulture.tsx`
- `frontend/src/pages/CalendrierGlobal.tsx`, `frontend/src/utils/calendarPdfExport.ts`
- `backend/app/routers/cultures.py` (libellés du rapport PDF)
- `wiki/database/database-culture.md`, `wiki/architecture/patterns.md`, `wiki/features/i18n.md`, `CHANGELOG.md`

## [2026-10-24] Décision | Google Play : déclarations Contenu de l'application et fiche Store

Remplissage dans Play Console (par Claude, validé par Pik) des 10 déclarations « Contenu de l'application », de la catégorie, des coordonnées et des textes de la fiche fr-FR. Politique de confidentialité publiée via GitHub Pages (`/docs`). Choix clés : Sécurité des données en déclaration prudente (collecte facultative, non chiffrée), cible 18+ uniquement, classification avec références au cannabis. Détail dans [[features/mobile-app]].

### Files modified
- `docs/privacy/index.html` (nouveau), `docs/play-store/icon-512.png`, `docs/play-store/feature-graphic-1024x500.png` (nouveaux)
- `wiki/features/mobile-app.md`, `CHANGELOG.md`

## [2026-10-23] Fix | Drawers Origine stock / bocal décalés de 24 px

Retour de Pik sur l'APK : le panneau Origine du stock laissait voir le header en haut et les nouveaux boutons du bas étaient coupés par la barre Android. Cause : marge `space-y-6` du parent appliquée au drawer `fixed`. Fix : `createPortal` vers `document.body` pour `StockOriginDrawer` et `BocalTimelineDrawer`. Validé par Pik. Voir [[bugs/drawer-decale-space-y]], règle dans [[frontend/conventions]].

### Files modified
- `frontend/src/components/StockOriginDrawer.tsx`, `frontend/src/components/BocalTimelineDrawer.tsx`
- `wiki/bugs/drawer-decale-space-y.md` (nouveau), `wiki/frontend/conventions.md`, `CHANGELOG.md`

## [2026-10-23] Feature | Stock : Modifier / Supprimer en bas de la fiche origine

Retour de Pik sur l'appli Android : sur la page Stock, les boutons d'action sont au bout de la ligne et il faut faire défiler le tableau vers la droite, donc on a tendance à toucher la ligne, ce qui ouvre la fiche origine sans moyen d'agir. Ajout d'un pied fixe dans `StockOriginDrawer` (sous les cultures) avec **Modifier** (prop `onEdit`, ouvre `NouveauStockModal`) et **Supprimer** (confirmation inline). Même code pour PC et APK. Validé par Pik.

### Files modified
- `frontend/src/components/StockOriginDrawer.tsx`
- `frontend/src/pages/Stock.tsx`
- `wiki/frontend/pages.md`, `wiki/roadmap.md`, `CHANGELOG.md`

## [2026-10-23] Décision | Multilingue : listes paramétrables créées dans la langue choisie

Remplace la décision précédente. Après comparaison de l'effort, Pik retient : valeurs libres des listes créées directement dans la langue choisie au premier lancement (surcoût négligeable : ~100 valeurs à traduire une fois + `seeds.ts`), puis jamais retraduites. Valeurs verrouillées ou testées par le code : code français en base, traduites à l'affichage. Traduire toutes les valeurs à l'affichage est écarté (trop de points de code). Mis à jour : [[features/i18n]], ADR-010 dans [[architecture/decisions]], [[roadmap]].

## [2026-10-23] Décision | Multilingue : listes paramétrables non traduites

Pik tranche : les valeurs des listes déroulantes gérées depuis Paramétrage ne sont pas traduites (y compris les valeurs par défaut), l'utilisateur crée les siennes. Seules les valeurs verrouillées (ADR-009) sont traduites, à l'affichage uniquement. Point ouvert : verrouiller ou non les valeurs testées par le code mais non verrouillées (Hash, Rosin, Hors service, Récolte/Hunt/Reproduction, Autre). Mis à jour : [[features/i18n]], ADR-010 dans [[architecture/decisions]], [[roadmap]].

## [2026-10-23] Étude | Multilingue FR / EN / DE / ES

Pik peine à recruter les testeurs du test fermé Play parce que l'app n'existe qu'en français. Étude complète faite sans rien lancer : inventaire du code (~2 500 à 3 500 chaînes front, ~280 dans le backend local, ~210 erreurs + PDF/CSV côté Python, 93 formats de date en dur), architecture proposée (i18next, langue par appareil, fallback EN, option A pour les listes paramétrables), impacts et plan en 5 sprints I0 à I4. Étude validée par Pik, décisions reportées. Voir [[features/i18n]], ADR-010 (brouillon) dans [[architecture/decisions]], section dédiée dans [[roadmap]].

### Files modified
- `wiki/features/i18n.md` (nouveau)
- `wiki/architecture/decisions.md` (ADR-010 brouillon)
- `wiki/roadmap.md`
- `wiki/index.md`

## [2026-10-23] Feature | Sauvegarde & restauration en mode autonome (sprint B7)

Reprise de la Phase B avec Pik. Inventaire automatique (routes FastAPI vs `route()` du backend local) : 321 routes serveur, 98 absentes en autonome, dont 34 capteurs exclus volontairement. Plan B7→B10 validé, voir [[roadmap]]. Pik confirme que les téléchargements et le PDF fiche culture marchent déjà sur l'APK en mode serveur → réutilisation du même mécanisme (blob + `<a download>`).

B7 validé (sur tests automatisés) : choix de Pik = copie de la base (pas de format universel vers le serveur). Sauvegarde `.zip` (base complète en JSON + photos), restauration atomique avec contrôle préalable du fichier, photos substituées seulement une fois toutes écrites. ZIP « stored » écrit maison (`zip.ts`) pour éviter une dépendance npm. Onglet Sauvegarde du Paramétrage réaffiché en autonome, textes adaptés, case « Inclure les photos ». Détail : [[features/mobile-standalone#sauvegarde--restauration]]. 11 tests Node sur le vrai schéma, `tsc` et `vite build` OK. Test APK réel à faire (B10).

### Files modified
- `frontend/src/local/zip.ts` (nouveau)
- `frontend/src/local/backup-core.ts` (nouveau)
- `frontend/src/local/handlers/backup.ts` (nouveau)
- `frontend/src/local/handlers/index.ts`, `frontend/src/local/router.ts`, `frontend/src/local/adapter.ts`
- `frontend/src/pages/Parametrage.tsx`

## [2026-10-23] Bugfix | Init de la base une seule fois avant les workers (race `create_all()`)

Revue de la roadmap avec Pik : le bug [[bugs/tapoconfig-migration-race]] (ouvert depuis le 2026-09-13) était toujours présent, le correctif du 2026-10-13 ([[bugs/parametres-doublons-seed-workers]]) ne couvrait que les seeds des listes. Bug reproduit sur MySQL réel avec 2 workers : `(1050, "Table ... already exists")` à chaque démarrage sur base vide. Correction validée : création des tables, migrations et seeds déplacés tels quels de `main.py` vers le nouveau module `app/db_init.py` (`init_database()`, lançable par `python -m app.db_init`). `Dockerfile.prod` lance l'init une fois puis `uvicorn --workers 2` avec `GM_SKIP_DB_INIT=1`. En dev, `main.py` fait l'init lui-même (comportement inchangé). Testé : base vide (3 essais), redémarrage, ajout d'une nouvelle table, mode dev, sans erreur ni doublon. Règle ajoutée dans [[architecture/patterns]] section 1 : migrations et seeds vont dans `db_init.py`.

### Files modified
- `backend/app/db_init.py` (nouveau)
- `backend/app/main.py`
- `backend/Dockerfile.prod`

## [2026-10-21] Fix + Feature | Page Matériel : vue groupée par nom de base + pagination

Constat de Pik : la vue « Groupé » ne groupait rien (un groupe par item) et la page devenait lente avec beaucoup de matériel. Cause : clé de groupement `categorie||nom||marque` avec le nom complet, donc incluant le `#N`. Correction validée : clé = `baseNom(nom)` (texte avant le `#`, espaces normalisés, insensible à la casse). Groupes triés alphabétiquement (`Intl.Collator` numérique), items en ordre naturel ; si un tri de colonne est actif, il prime. La vue groupée reprend les colonnes triables de la vue liste ; les lignes dépliées réutilisent `ItemRow` (prop `nested`), ce qui ajoute la confirmation de suppression. Ralentissement : le backend `GET /api/materiel` est une simple requête, le coût venait du rendu de toutes les lignes. Ajout d'une pagination côté client : 25 par défaut, sélecteur 25/50/100/Tout mémorisé en `localStorage` (`gm.materiel.pageSize.v2`, accès en try/catch ; bug corrigé avant livraison : `Number(null)` = 0 = « Tout » au premier chargement). Pagination par groupe en vue groupée, reset en page 1 sur changement de filtre/recherche/tri/vue. Le spinner ne bloque plus que sur la requête de l'onglet actif. L'onglet Vaporisateurs (cartes) n'est pas concerné. Voir [[frontend/pages]].

### Files modified
- `frontend/src/pages/Materiel.tsx`

## [2026-10-18] Feature | Bouton « Enracinement échoué » sur la carte bouture

Constat de Pik : sur un clone en attente, aucun bouton visible pour le déclarer mort (le « Raté ❌ » n'existait qu'à la création du clone, ou caché dans le panneau ouvert par « Valider l'enracinement »). Ajout validé : bouton rouge « Enracinement échoué » à côté de « Valider l'enracinement » dans `PlantCard`, avec confirmation inline « Déclarer morte ? Oui / Non ». Appelle l'endpoint existant `PATCH .../clone-rate` (`statut_clone = 'rate'`, `statut = 'abandonne'`) : la plante reste en base dans « Terminées », exploitable pour les stats de taux d'enracinement. Aucun changement serveur. Voir [[features/plant-lifecycle]].

### Files modified
- `frontend/src/components/culture/PlantesTab.tsx`

## [2026-10-18] Bugfix | Volumes d'arrosage saisissables au millilitre

Constat de Pik : impossible de saisir 0,2 L dans « Volume total à arroser » (arrosage engrais via recette), le navigateur imposait un multiple de 0,5 L. Cause : attribut `step={0.5}` sur les inputs `number` (validation HTML5). Correction validée : `step={0.001}` sur les 4 champs de volume d'`ArrosageModal` (eau pure, engrais via recette, volume utilisé, volume TCO à préparer). Aucune limite côté serveur. Le volume des pots reste au pas de 0,5 L.

### Files modified
- `frontend/src/components/culture/ArrosageModal.tsx`

## [2026-10-18] Feature | Tuile « En croissance » dans la barre d'info du détail culture

Demande de Pik, validée. Nouvelle tuile entre « Plantes actives » et « En floraison » : durée de croissance = de `date_debut_croissance` (action « Début croissance ») jusqu'au passage en floraison (`date_debut_floraison` sinon `date_passage_12_12`), ou aujourd'hui tant que la culture n'est pas en floraison. `date_debut_croissance` ajouté à la réponse du détail culture (serveur + local) et au type `Culture`. Grille passée à 7 colonnes en `xl`. Voir [[frontend/pages]].

**Correctif avant livraison** (constat de Pik : tuile vide) : `date_debut_croissance` manquait dans le schéma Pydantic `CultureRead`, donc filtré par `response_model` du `GET /api/cultures/{id}`. Ajouté au schéma. Fallback dans `_enrich_culture` / `enrichCulture` : si le champ culture est vide, date de la 1re action `debut_croissance` du calendrier.

### Files modified
- `backend/app/routers/cultures.py`, `backend/app/schemas/culture.py`, `frontend/src/local/handlers/cultures-helpers.ts`, `frontend/src/api/cultures.ts`, `frontend/src/pages/Culture.tsx`

## [2026-10-13] Feature | Tri alphabétique de toutes les listes paramétrables

Demande de Pik, validée telle quelle (y compris pour les listes à ordre logique : périodes de recette, états du matériel). Tri centralisé dans `parametresAPI.getList()` (`api/parametres.ts`) : `Intl.Collator('fr', { sensitivity: 'base', numeric: true })`, donc couvre le hook `useParametreListe`, Paramétrage et les appels directs (NouvellerCultureModal, PreparationSubstrat), en mode serveur comme en mode local. Helpers exportés `compareValeurs` / `trierValeurs`, utilisés aussi pour les unions de valeurs (filtres Matériel, pastilles compatibilités vapo, valeur hors liste dans `SelectWithAdd`). Le champ `ordre` n'est plus utilisé pour l'affichage.

### Files modified
- `frontend/src/api/parametres.ts`, `frontend/src/components/{SelectWithAdd,NouveauVapoModal}.tsx`, `frontend/src/pages/Materiel.tsx`

## [2026-10-13] Bugfix | Doublons dans les listes paramétrables (3.8.0)

Constat de Pik après déploiement : catégories et états du matériel en double. Cause : seed en parallèle des 2 workers uvicorn sur les nouvelles listes vides. Correction validée : dédoublonnage + index unique `uq_parametre_liste_valeur` dans `run_migrations()`, seed en `INSERT IGNORE`, 409 sur doublon en POST/PATCH. Détail : [[bugs/parametres-doublons-seed-workers]].

### Files modified
- `backend/app/main.py`, `backend/app/routers/parametre.py`

## [2026-10-13] Feature | Listes déroulantes Matériel + Vaporisateurs paramétrables

**Demande de Pik :** toutes les listes déroulantes du module Matériel (y compris vaporisateurs) doivent être paramétrables dans Paramétrage. Analyse : 14 listes déjà paramétrables, 9 codées en dur. Décisions de Pik : catégories paramétrables avec les 11 de base verrouillées ; compatibilités vapo paramétrables avec migration ; session vapo branchée sur `types_stock`.

### Réalisé (validé par Pik)
- 8 nouvelles listes `ParametreListeValeur` : `materiel_categories`, `etats_materiel`, `vapo_types_chauffe`, `vapo_types_batterie`, `vapo_types_charge`, `vapo_compatibilites`, `vapo_conso_types`, `vapo_conso_matieres` (défauts dans `LISTE_DEFAULTS` backend + `local/seeds.ts`).
- Valeurs verrouillées : `LISTES_VERROUILLEES` (backend `parametre.py` + `api/parametres.ts`) ; PATCH (renommage) / DELETE → 403 ; seed garantit leur présence. Cadenas dans `ListeEditor`. Voir [[architecture/decisions]] ADR-009.
- Composant partagé `components/SelectWithAdd.tsx` (remplace les 2 copies des modales Matériel / Vapo) ; garde affichable une valeur enregistrée retirée de la liste.
- Compatibilités vapo : stockées en libellés (CSV) ; migration idempotente des clés `fleurs_sechees` / `resines` / `concentres` dans `run_migrations()` et `seedDefaults()` local ; virgules retirées des libellés pour ne pas casser le CSV.
- `NouveauSessionVapoModal` : types depuis `types_stock`, style (icône/couleur) conservé pour les types connus, 📦 sinon.
- Page Matériel : filtres Catégorie / État depuis les listes (+ valeurs portées par des items).
- Bugfix : plafond `max="300"` retiré sur temp. min / max du vapo (aucune limite backend).

### Files modified
- `backend/app/routers/parametre.py`, `backend/app/main.py`
- `frontend/src/api/{parametres,materiel}.ts`, `frontend/src/components/{SelectWithAdd (nouveau),NouveauMaterielModal,NouveauVapoModal,NouveauSessionVapoModal}.tsx`, `frontend/src/pages/{Materiel,Parametrage}.tsx`, `frontend/src/local/{seeds.ts,handlers/parametres.ts}`

## [2026-10-11] Bugfix | Enracinement des boutures (clones et boutures externes)

**Constat de Pik après déploiement de la 3.7.0 :** une bouture ajoutée dans une culture s'affichait « Germination », sans moyen visible de valider l'enracinement (icône 14 px sans texte ; et sur la plante testée, `statut_clone` n'avait pas été enregistré, probablement backend prod pas encore à jour).

### Corrections (validées par Pik)
- `PlantesTab` : étiquette « Enracinement ✂️ » tant qu'une bouture (`origine` clone ou bouture) est en `germination` et en attente ; bouton texte « Valider l'enracinement » à côté du badge jaune (l'icône de la rangée d'actions est retirée). `statut_clone` absent sur une bouture en germination = considérée en attente.
- `PATCH /cultures/{id}/plants/{id}/enraciner` (backend + local) : passe le statut en `veg` si la plante était en `germination`.
- Carte de plante : durée de flo affichée en jours (« j ») au lieu de « sem ».
- Le statut en base reste `germination` pendant l'enracinement (pas de nouveau statut, pour ne pas toucher aux listes de statuts actifs) : les boutures en attente comptent donc dans les plantes en germination.

### Files modified
- `backend/app/routers/cultures.py`, `frontend/src/components/culture/PlantesTab.tsx`, `frontend/src/local/handlers/cultures.ts`

## [2026-10-11] Feature | Retours testeur Android : boutures externes, flo en semaines, doublons, stock

**Contexte :** premiers retours d'un testeur de l'app Android (mode autonome). Tri fait avec Pik :
- Taux THC / CBD / THC-V sur les graines : **refusé** (on ne connaît pas le taux avant d'avoir cultivé, à mettre en notes ; les taux labo existent déjà dans la notation des variétés).
- Numérotation « Variété #N » par rang dans le pack : **voulu**, pas un bug.
- Dates clés (12/12, début flo) sans effet sur le calendrier ni le statut floraison : **comportement conservé**, Pik explique au testeur d'utiliser l'action « Début floraison ».
- Création différée breeder / variété à l'enregistrement du pack : **refusé**, seul le contrôle des doublons est retenu.

### Réalisé (validé par Pik)
- **Boutures externes** : un lot de boutures = un `PackGraine` dont les `Graine` ont `types_graines = 'Bouture'` (aucune migration de schéma). Variété, breeder, durée de flo, prévision de récolte, stats et origine du stock fonctionnent donc comme pour une graine. Helpers `_is_bouture` / `_origine_fields` (backend `cultures.py`) et `isBouture` / `origineFields` (`local/handlers/cultures-helpers.ts`) : création de culture et `POST /cultures/{id}/plants` forcent `origine = 'bouture'`, `statut = 'germination'`, `statut_clone = 'en_attente'`. Endpoints `enraciner` / `clone-rate` acceptent `clone` et `bouture`. UI : type « Bouture (clone) » et libellés adaptés dans `NouveauPackModal`, badge ✂️ dans les sélecteurs, badge « Bouture externe » + bouton enracinement dans `PlantesTab`, page Graines renommée « Graines & boutures » avec filtre Bouture.
- **Floraison jours / semaines** dans `NouveauPackModal` (stockage en jours).
- **Doublons** : `POST /breeders` et `POST /varietes` renvoient l'existant si le nom existe (casse et espaces ignorés), backend + local.
- **Nouveau stock** : variétés triées, libellé « Variété (Breeder1, Breeder2) » déduit du catalogue.
- **Bugfix** : `POST /cultures/{id}/plants` avec `id_graine` marque maintenant la graine `utilisee` (backend + local).
- **Bugfix** : durée de flo affichée « sem » au lieu de « j » dans les sélecteurs de graines.

### Files modified
- `backend/app/routers/cultures.py`, `breeders.py`, `varietes.py`
- `frontend/src/components/NouveauPackModal.tsx`, `NouveauStockModal.tsx`, `culture/NouvellerCultureModal.tsx`, `culture/PlantesTab.tsx`, `pages/Graines.tsx`
- `frontend/src/local/handlers/cultures.ts`, `cultures-helpers.ts`, `referentiels.ts`

### À faire
- Les doublons déjà présents en base (ex. « Green gelato » / « Green Gelato ») ne sont pas fusionnés automatiquement.
- L'icône ✂️ « Prendre une bouture » est peu visible d'après le retour testeur.

## [2026-10-02] Feature | Refonte complète du Classement des variétés

**Demande de Pik :** un classement de toutes les variétés produites, avec remontée automatique des rendements de culture par pied selon la taille du pot (hydro compté à part), des rendements rosin et hash cumulés, du taux de germination des graines, plus 4 notes manuelles sur 5 étoiles (goût, odeur, texture, facilité d'extraction). Les anciennes notations /100 sont supprimées.

**Décisions (validées par Pik) :**
- Action « Graine morte » (`graine_morte`, déjà présente dans le calendrier) → plante `abandonne` + comptée graine morte dans la germination
- Rosin et hash : total extrait / total utilisé, séparés
- Hydro compté à part (NFT, billes d'argile, hydro…) ; anciennes cultures en terre de l'historique = pots de 15 L
- Anciens critères /100 supprimés ; les fiches existantes sont gardées (breeder, labo, notes générales) avec des étoiles vides
- Tri par défaut sur la moyenne des étoiles, toutes colonnes triables

**Double comptage évité :** une culture clôturée existe à la fois dans `Plant` et dans `HistoriquePlant`. Ajout de `HistoriqueCulture.id_culture` (renseigné à l'archivage, backfill à la migration par date de début + nombre de plantes). Sur les données réelles : archives 27 → culture 2 et 26 → culture 3 rattachées.

**Vérification :** calcul testé sur une copie SQLite des données du serveur (60 variétés), upsert/suppression/export CSV testés, `tsc` OK.

**Files modified:**
- `backend/app/models/all_models.py` (NotationVariete 4 notes, HistoriqueCulture.id_culture)
- `backend/app/main.py` (migrations : colonnes note_*, DROP anciens critères, id_culture + backfill)
- `backend/app/routers/notation_variete.py` (réécrit : `/utils/classement`, CRUD upsert, export CSV)
- `backend/app/schemas/notation_variete.py`
- `backend/app/routers/cultures.py`, `culture_helpers.py` (`graine_morte`, `id_culture` à l'archivage)
- `frontend/src/api/notationVariete.ts`, `frontend/src/pages/ClassementVarietes.tsx` (réécrits)
- `frontend/src/local/schema.ts`, `db.ts` (SCHEMA_VERSION 5), `handlers/notation.ts`, `handlers/cultures-helpers.ts` (mode autonome)

Validé par Pik.

---

## [2026-10-01] Fix | Plantes mortes encore proposées dans l'upload photo + compteurs Plantes

**Contexte :** Pik signale que l'ajout de photos propose les 12 plantes de la culture alors que 4 sont mortes (passées en décès via le calendrier, compteur « Plantes actives 8/12 » correct).

**Diagnostic :** le statut est bon en base. L'action `deces_plante` fait `set_statut(pid, "abandonne")` : il n'existe pas de statut « morte » distinct, `abandonne` en tient lieu. Le défaut était purement d'affichage : `PhotoGallery` triait toutes les plantes sans filtre, et le label de l'onglet / l'en-tête PlantesTab utilisaient `plants.length`.

**Fix :**
- `PhotoGallery.tsx` : le sélecteur « Associer à » exclut `abandonne` ; plantes actives en tête, plantes `sechage/recolte/curing/prete/wpff` dans un `<optgroup>` « Récoltées » (photos de têtes au séchage). Les filtres de la galerie gardent toutes les plantes ayant des photos (historique conservé).
- `Culture.tsx` : label d'onglet `Plantes (nb_plantes_actives/total)` quand les deux diffèrent.
- `PlantesTab.tsx` : en-tête « X actives · Y terminées » (mêmes listes `actives` / `terminees` que le reste de l'onglet).

**Files modified:**
- `frontend/src/components/culture/PhotoGallery.tsx`
- `frontend/src/pages/Culture.tsx`
- `frontend/src/components/culture/PlantesTab.tsx`

Validé par Pik.

---

## [2026-10-03] Fix | version-bump.ps1 corrompait des dépendances du package-lock.json (build Docker 3.6.1 KO)

**Contexte :** après le push v3.6.1, les 2 workflows Docker échouent sur `npm ci` (frontend).

**Cause / fix :** voir [[bugs/version-bump-lockfile-deps]] — remplacement global de l'ancienne version dans le lockfile → chokidar/readdirp passés en 3.6.1 (inexistant). Remplacement limité à 2 occurrences, lockfile restauré.

**Files modified:** `version-bump.ps1`, `frontend/package-lock.json`, `wiki/bugs/version-bump-lockfile-deps.md`, `CHANGELOG.md`

---

## [2026-10-03] CI | APK Android signé + versionCode automatique (mises à jour sans désinstaller)

**Contexte :** Pik devait désinstaller/réinstaller l'app à chaque nouvelle version.

**Cause :** APK debug construit sur un runner CI neuf → clé debug aléatoire à chaque build → signature différente → Android refuse la mise à jour. En plus `versionCode` restait à 1 (bloquant aussi pour un 2e upload AAB sur Play).

**Fix (`.github/workflows/android-apk.yml`, livré dans le commit v3.6.0) :**
- Étape « Set Android version from package.json » : `versionName` = version, `versionCode` = major×10000 + minor×100 + patch.
- Si secrets keystore présents : signature `signingConfigs.release` puis `assembleRelease bundleRelease` → APK et AAB signés avec la même upload key. Sinon repli `assembleDebug` + `::warning::`.
- Les scripts Python d'injection Gradle ont des `assert` → le build échoue franchement si le template Capacitor change.

**Reste à faire (Pik) :** créer le keystore + 4 secrets `GROWMANAGER_*` (aucun configuré au 2026-10-03), lancer le workflow, une dernière désinstallation (passage debug → signé).

**Correction doc :** le Test interne Play suffit pour les mises à jour automatiques via Play ; la Production n'est utile que pour une fiche publique. Ajout de l'avertissement « APK GitHub et version Play ont des signatures différentes ».

**Files modified:** `.github/workflows/android-apk.yml`, `wiki/features/mobile-app.md`, `wiki/roadmap.md`, `CHANGELOG.md`

---

## [2026-10-01] Fix | App Android : upload photo inopérant + en-tête culture superposé sur mobile

**Contexte :** Pik signale sur l'APK Android (mode serveur) deux problèmes sur la page d'une culture : (1) le titre et les boutons Dates / Changer d'espace / PDF se superposent ; (2) l'ajout de photo ne fait rien après sélection.

**Cause photos :** `photosAPI.upload` utilise l'axios global avec l'URL relative `/api/photos/upload`. Dans l'APK, cette URL est résolue contre l'origine de l'app (`http://localhost`) et non contre le serveur configuré (`gm_server_url`). Le `try/finally` de `PhotoGallery.handleFiles` n'avait pas de `catch` : l'échec était silencieux. Même défaut latent dans `appSettings.ts`, `historiqueCulture.ts`, `materiel.ts`, `parametres.ts`.

**Fix photos :**
- `client.ts` : intercepteur de requête sur l'axios global (hors mode standalone) qui préfixe les URLs `/api/...` et `/uploads/...` par `getServerUrl()` quand une URL serveur est configurée. Sans URL serveur (web classique), rien ne change.
- `PhotoGallery.tsx` : `catch` avec message d'erreur affiché sous la zone d'upload (detail serveur, 413, code HTTP, erreur réseau) ; reset de `input.value` pour pouvoir resélectionner la même photo.
- Note : on garde l'axios global pour l'upload (pas `client`), car `client` force `Content-Type: application/json` et axios 1.x convertirait alors le FormData en JSON.

**Cause en-tête :** le bloc de boutons était sur la même ligne flex que le titre avec `flex-shrink-0`, écrasant la colonne titre sur petit écran.

**Fix en-tête :** conteneur `flex-wrap lg:flex-nowrap`, bloc boutons `w-full lg:w-auto flex-wrap pl-10 lg:pl-0` : sous le titre sur mobile/tablette, inchangé sur desktop.

**Files modified:**
- `frontend/src/api/client.ts`
- `frontend/src/components/culture/PhotoGallery.tsx`
- `frontend/src/pages/Culture.tsx`

Nécessite un rebuild de l'APK (workflow GitHub Actions). Validé par Pik.

---

## [2026-09-16] Fix | Arrosages illisibles en mode nuit dans Suivi de culture (CalendrierCulture)

**Contexte :** Pik signale que dans le panneau du jour sélectionné de Suivi de culture, les arrosages groupés s'affichent en texte quasi invisible en mode nuit ("écriture blanche sur fond blanc").

**Cause :** dans `CalendrierCulture.tsx`, la carte des arrosages groupés (`bg-blue-50 border border-blue-100`) n'avait pas de variante `dark:` sur son fond ni sa bordure, alors que son texte interne (`dark:text-gray-100`, `dark:text-gray-300`) était bien prévu pour un fond sombre. En mode nuit, le fond restait clair pendant que le texte passait en teintes claires, rendant les lignes "pH cible", "Recette" et "Produits" illisibles.

**Fix :** ajout de `dark:bg-blue-900/20` et `dark:border-blue-800` sur la carte, ainsi que `dark:text-blue-300` sur la ligne "🪴 ... par plante" (qui n'avait pas non plus de variante nuit).

**Files modified:**
- `frontend/src/components/culture/CalendrierCulture.tsx`

Validé par Pik.

---

## [2026-09-16] Fix | Axe Y invisible sur les courbes "Constantes du jour" (SensorDayChart)

**Contexte :** Pik signale que le panneau "Constantes du jour" de Suivi de culture (`CalendrierCulture`) affiche des courbes plates sans valeurs d'axes, alors que la page Constantes (T°/VPD) (`SuiviConstantes.tsx`) fonctionne normalement pour les mêmes données.

**Cause :** dans `SensorDayChart.tsx`, l'axe Y utilisait une marge gauche négative (`margin.left: -12`) combinée à une largeur d'axe insuffisante (`width={30}`). Les libellés de tick (ex. "23.5°C") débordaient dans la zone négative du SVG, qui rogne tout contenu hors de son viewport — seuls les caractères d'unité en fin de libellé restaient visibles ("°C", "%", "Pa" au lieu de "kPa"). Les données elles-mêmes étaient correctes ; seul l'affichage de l'axe était cassé.

**Fix :** alignement sur les valeurs qui fonctionnent déjà dans `SuiviConstantes.tsx` — `margin.left: -12 → 0`, `width` de l'axe Y `30 → 38`.

**Files modified:**
- `frontend/src/components/SensorDayChart.tsx`

Validé par Pik.

---

## [2026-09-13] Feature | Intégration Tapo H100 — PR externe #5 mergée + déployée en prod

**Contexte :** PR #5 (`Devilouned/feat/tapo-h100-local`) — intégration de capteurs Tapo T310/T315 via hub H100 local, en parallèle de la PR #6 (historique des emplacements de culture, déjà mergée le 2026-09-12).

**Revue :** les 3 points de correction demandés (modèle `TapoConfig` + export, migration `GoveeDevice.source` idempotente, enregistrement du routeur) confirmés directement dans le code, ainsi que les 7 tests unitaires (`backend/test_tapo_service.py`).

**Conflit détecté avant merge :** PR #5 et PR #6 ont chacune bumpé `SCHEMA_VERSION` (schéma SQLite local du mode mobile standalone) en partant du même point (`1` → `2`), sans le savoir l'une de l'autre. PR #6 mergée en premier (bump réel vers `3`), créant un conflit direct sur `frontend/src/local/db.ts` et `schema.ts` avec PR #5. Résolu via l'éditeur de conflits GitHub : migration Tapo renumérotée en version `4`, les deux blocs de migration (`CultureEmplacement` v3, Tapo v4) conservés côte à côte.

**Incident lors de la résolution :** le bouton "Accept both changes" de l'éditeur GitHub a concaténé les deux blocs sans réinsérer l'accolade fermante commune aux deux côtés du conflit, cassant la syntaxe de `db.ts` (vérifié par comptage d'accolades). Corrigé par une seconde édition directe du fichier sur la branche de la PR avant le merge définitif.

**Déployé en prod** le 2026-09-13 via `./update.sh latest`, sans incident sur les données.

**Bug découvert au déploiement :** race condition entre les 2 workers Uvicorn du backend sur la création de la table `TapoConfig` (plantage bref d'un worker, auto-résolu, aucune perte de données). Détail complet et pistes de correction : [[bugs/tapoconfig-migration-race]].

**Fichiers modifiés :** `wiki/roadmap.md` (section Tapo H100), `wiki/bugs/tapoconfig-migration-race.md` (nouveau), `wiki/architecture/patterns.md` (note section 1), `CHANGELOG.md` (section Ajouté).

Validé 2026-09-13.

---

## [2026-09-12] Incident prod | Panne auth MySQL après `update.sh` — `.env.production` jamais lu

**Symptôme :** dashboard en échec de chargement juste après un `./update.sh latest` pourtant réussi côté script. Logs backend : `Access denied for user 'grow'@'172.18.0.2'`.

**Cause :** `update.sh` appelle `docker compose -f docker-compose.prod.yml` sans `--env-file .env.production` — Compose ne charge que `.env` par défaut, donc le backend recréé retombe sur les identifiants MySQL par défaut du compose file au lieu des vrais, alors que `db` (jamais redémarré par `update.sh`) garde le vrai mot de passe.

**Résolu :** vrai mot de passe root retrouvé via `docker inspect growmanager-db-1` (les env vars de création restent lisibles même si `.env.production` a changé depuis), compte `grow` réaligné sur `.env.production`, puis `ln -sf .env.production .env` sur le serveur pour que `docker compose` charge automatiquement les bonnes variables à l'avenir. Conteneur recréé (`up -d --force-recreate`, un simple `restart` ne suffit pas — variables figées à la création).

**Détail complet, y compris la commande exacte de récupération du mot de passe root :** [[architecture/infrastructure-prod]] section 6.

**Fichiers modifiés :** `wiki/architecture/infrastructure-prod.md` (nouveau piège documenté).

Validé 2026-09-12.

---

## [2026-09-12] Documentation | Infrastructure serveur de production (PC atelier)

**Contexte :** fiche technique du serveur de prod extraite du suivi du projet Home Assistant du Clapié (mise en place réalisée le 09/09/2026), intégrée au wiki GrowManager.

**Ajouté :** nouvelle page [[architecture/infrastructure-prod]] — specs serveur (PC atelier, Ubuntu 24.04.5 LTS, `192.168.1.156` en IP réservée DHCP, Docker 29.6.1 / Compose v5.3.1), accès SSH (`ssh clapie`, clé `id_ed25519`), table des ports (GrowManager + Home Assistant `8123` en `--network=host` colocalisé sans conflit, Pi-hole `53`/`8081`), étapes de migration dev→prod (dump SQL + `backend/uploads` via `scp`, vérification d'intégrité par comptage), config Pi-hole (DNS local abandonné au profit de l'accès par IP), et 4 pièges rencontrés documentés pour référence future : redirection `mysqldump` sous PowerShell (UTF-16), volume MySQL figeant `MYSQL_ROOT_PASSWORD`, réutilisation d'image Docker dev/prod (toujours `--build --remove-orphans`), et corruption d'encodage CP850 lors de l'export/import (détection par marqueurs hexadécimaux + requête `CONVERT` de correction).

**Files modified :** `wiki/architecture/infrastructure-prod.md` (nouveau), `wiki/overview.md` (section Production enrichie + lien), `wiki/index.md` (lien ajouté sous Architecture).

---

## [2026-09-12] Fix ci | Workflow Docker Publish ne taguait jamais `:latest`

**Contexte :** passage du serveur de prod sur une machine Linux dédiée (`192.168.1.156`, accès `ssh clapie`), dépôt cloné dans `~/growmanager`. Premier `./update.sh latest` en échec : `Error response from daemon: manifest unknown`.

**Cause :** `.github/workflows/docker-publish.yml` ne taguait les images `ghcr.io/mdf73/growmanager-{backend,frontend}` qu'avec `main` (branche) et `sha-xxxxx` (commit) à chaque push sur `main`. Le tag `latest` de `docker/metadata-action` n'est ajouté automatiquement que sur un tag Git semver (`vX.Y.Z`), jamais sur un simple push de branche — alors que `update.sh` et la doc supposaient `:latest` toujours disponible.

**Fix :** ajout de `flavor: | latest=true` dans les deux blocs "Docker meta" (Backend et Frontend) de `docker-publish.yml`. Chaque build sur `main` publie désormais aussi `:latest`, en plus de `:main` et `:sha-xxxxx`.

**Contournement utilisé le temps du fix :** `./update.sh main` (le tag `main` existait déjà et pointait sur le bon commit).

**Fichiers modifiés :** `.github/workflows/docker-publish.yml`, `wiki/overview.md` (section Production mise à jour : serveur dédié + déploiement pull-based).

Validé 2026-09-12.

---

## [2026-07-16] Fix | Page Stock — texte illisible sur carte de type sélectionnée en mode nuit

**Demande (Pik) :** en dark mode, les cartes de filtre par type (Fleur / Hash / Rosin...) sélectionnées passaient sur fond clair (`bg-grow-50` / `bg-cyan-50`) mais le texte gardait ses variantes dark (blanc) → illisible.

**Fait :** `frontend/src/pages/Stock.tsx` — les classes texte du poids et du compteur "x actifs" deviennent conditionnelles : si la carte est sélectionnée, texte foncé (`text-gray-800` / `text-gray-500`) sans variante dark ; sinon comportement inchangé. Appliqué aux deux grilles (onglet Stock et onglet Extractions). tsc OK.

Validé 2026-07-16.

---

## [2026-07-16] Amélioration | Page Stock — Âge / Durée en affichage calendaire précis

**Demande (Pik) :** la colonne Âge / Durée arrondissait grossièrement (46 jours → "1 mois", 365 jours → "1 an"). Afficher précisément : "1 mois et 3 jours", "1 an, 3 mois et 2 jours".

**Fait :** `frontend/src/pages/Stock.tsx` — nouvelle fonction `preciseDiffLabel(startMs, endMs)` : diff calendaire années/mois/jours avec emprunt en boucle sur les mois précédents (gère fins de mois : 31/01 → 01/03 = "29 jours", et années bissextiles). `ageLabel()` et `durationLabel()` réécrites dessus. Cas particuliers : "< 1 jour" si même jour, "—" si date invalide ou future. Testé (8 cas) + tsc OK.

**Note debug :** la modif ne s'affichait pas après `docker compose restart` — simple cache navigateur, résolu par Ctrl+F5 (Vite dev + volume mount fonctionnaient normalement).

Validé 2026-07-16.

---

## [2026-07-09] Fix critique | version-bump.ps1 corrompait les fichiers (mojibake + BOM + troncature)

Le premier run réel de `version-bump.ps1` (commit `c2f36eb`) a corrompu `frontend/package.json`, `frontend/package-lock.json`, `backend/app/main.py` et `CHANGELOG.md` — cassant `npm install`/`npm run build` en local et en CI (`docker-compose up --build` en échec chez Pik, run Docker Publish en échec sur GitHub).

**3 problèmes cumulés, causés par `Get-Content`/`Set-Content` sans encodage explicite (comportement par défaut de Windows PowerShell 5.1 = ANSI, pas UTF-8) :**
1. **Mojibake** : tous les caractères accentués de `main.py` et `CHANGELOG.md` corrompus (`é` → `Ã©` etc.)
2. **BOM UTF-8** ajouté en tête des 4 fichiers (`Set-Content -Encoding UTF8` ajoute un BOM sur PS 5.1) → `npm error EJSONPARSE` (JSON.parse rejette le BOM)
3. **Troncature** : `frontend/package.json` a perdu son accolade fermante finale après le passage du script (fichier invalide)

**Réparation :**
- Les 4 fichiers restaurés depuis le dernier commit propre (`9002496`, avant le premier run du script) + version 3.4.1 réappliquée proprement
- `version-bump.ps1` réécrit : n'utilise plus jamais `Get-Content`/`Set-Content`, uniquement `[System.IO.File]::ReadAllText/WriteAllText` avec un encodage UTF8 sans BOM explicite (`New-Object System.Text.UTF8Encoding($false)`) — stable sur PS 5.1 et 7+
- Garde-fou ajouté : si le fichier après remplacement est significativement plus court qu'avant (signe de troncature), le script annule et n'écrit rien
- Testé en local (PowerShell 7 sandbox) avec du contenu accentué réaliste + un vrai `package-lock.json` de 4484 lignes avant redéploiement

**Leçon :** un script qui touche des fichiers texte doit toujours spécifier l'encodage explicitement à la lecture ET à l'écriture — ne jamais faire confiance aux valeurs par défaut de la plateforme (PowerShell 5.1 vs 7 se comportent différemment, `Get-Content` par défaut n'est pas UTF-8 sur Windows). Voir aussi [[architecture/patterns]] section 10.

---

## [2026-07-09] Fix | Bump automatique — 2 bugs de mise en service corrigés

Les deux premiers push après la mise en place du bump auto (v3.4.0) n'ont pas bumpé la version — deux causes distinctes, corrigées le même jour :

1. **CI cassée** : le workflow `android-apk.yml` (ajout de l'AAB signé Play Store) utilisait `if: secrets.X != ''` sur 6 steps — GitHub Actions interdit le contexte `secrets` dans les conditions `if:` ("Unrecognized named-value: 'secrets'"), même au niveau step. Fix : variable d'env de job `HAS_PLAY_KEYSTORE` dérivée du secret, steps testent `env.HAS_PLAY_KEYSTORE == 'true'`.
2. **Bump silencieusement ignoré** : `version-bump.js` (Node.js) ne trouvait pas `node` dans le PATH de la fenêtre `cmd.exe` ouverte par double-clic sur `push.bat` — tout le build Node du projet se fait côté CI, jamais en local sur la machine de Pik. Le script affichait bien un avertissement ("Node.js introuvable — bump ignoré") mais restait invisible tant que Pik n'a pas partagé le contenu de la fenêtre. Fix : réécriture complète en PowerShell (`version-bump.ps1`), natif Windows, zéro dépendance externe. Testé en local (patch/minor/major + cas sans `_commit_msg.txt`) avant livraison.

**Leçon :** pour un script appelé depuis un `.bat` à double-clic, ne jamais supposer qu'un outil de dev (Node, Python...) est dans le PATH de cette fenêtre précise — vérifier ou rester en PowerShell/`.bat` pur.

---

## [2026-07-09] Feature | Distribution Google Play — Temps 1 (Test interne)

**Décision (Pik) :** objectif final = app installable/mise à jour depuis le Play Store (fini le DL manuel GitHub). Mais palier 1 = juste supprimer l'alerte "app inconnue" à l'install, via Test interne Play Console.

**Fait côté repo :**
- Keystore de release généré (`growmanager-upload.keystore`, RSA 2048, alias `growmanager-upload`, validité 10 000 j) — remis à Pik hors repo, jamais commité
- `.github/workflows/android-apk.yml` : nouvelles étapes conditionnelles (`if: secrets.GROWMANAGER_KEYSTORE_BASE64 != ''`) — décodage keystore, injection `signingConfigs.release` dans `android/app/build.gradle` (patch Python), `gradlew bundleRelease`, upload artifact `growmanager-aab` + attaché à la release GitHub si tag. Le build debug APK existant n'est pas touché.
- 4 secrets GitHub Actions à créer par Pik : `GROWMANAGER_KEYSTORE_BASE64`, `GROWMANAGER_KEYSTORE_PASSWORD`, `GROWMANAGER_KEY_ALIAS`, `GROWMANAGER_KEY_PASSWORD`
- Doc complète : [[features/mobile-app]] section "Distribution Google Play", plan Temps 1/2 dans [[roadmap]]

**Reste à faire (Pik, manuel, hors repo) :** compte développeur Play Console (25$, vérif identité) → créer l'app `com.growmanager.app` → onglet Tests → Test interne → premier upload manuel de l'AAB (déclenche Play App Signing) → ajouter les testeurs par email → partager le lien d'opt-in.

**Temps 2 (production publique)** noté dans [[roadmap]] mais pas démarré : nécessite un palier Test fermé (12 testeurs / 14 jours, distinct du Test interne) + fiche store complète.

---

## [2026-07-09] Fix process | Rattrapage version 3.3.0 → 3.4.0 + automatisation du bump

**Constat (Pik) :** énormément de modifs livrées depuis v3.3.0 (63 commits, 15/05 → 09/07/2026 : Phase mobile A+B complètes, capteurs ESPHome, VPD foliaire, multi-clones, croisement open field, fixes coûts/dark mode/CI...) sans que la version n'ait jamais été incrémentée, alors que c'était demandé.

**Cause :** le protocole "bumper la version à chaque validation" reposait sur un rappel manuel (moi, Claude) à chaque session — il a été oublié sur plusieurs sessions consécutives. Aucun mécanisme ne le garantissait.

**Rattrapage :**
- `frontend/package.json` + `package-lock.json` : 3.3.0 → 3.4.0
- `backend/app/main.py` : 3.1.0 → 3.4.0 (était encore plus en retard, jamais resynchronisé depuis mai)
- `CHANGELOG.md` : entrée `[3.4.0]` regroupant les 63 commits (voir fichier)
- `roadmap.md` : Phase B (sprints B0-B6) marquée terminée (le doc disait encore "non démarré")

**Automatisation (pour que ça ne se reproduise plus) :**
- Nouveau `version-bump.js` (racine du repo) + appel depuis `push.bat` avant chaque commit
- Détecte le type de bump depuis le préfixe conventional commit de `_commit_msg.txt` (`feat:`→minor, `fix:`/`chore:`/...→patch, `feat!:`/BREAKING→major)
- Bump `package.json`+lockfile+`main.py` et transforme `[Unreleased]` du CHANGELOG en version datée, automatiquement, à chaque push
- Détails : [[architecture/patterns]] section 10
- `bump-version.bat` conservé pour override manuel exceptionnel uniquement

---

## [2026-07-06] Feature | Sprint B6 — finitions mode standalone — validé — Phase B complète

- Photos en standalone : dep `@capacitor/filesystem` (lockfile régénéré, npm ci vérifié), `local/photos-fs.ts` (stockage Directory.Data/photos, localPhotoUrl via convertFileSrc, init au boot), `handlers/photos.ts` (upload FormData + liste filtrée + suppression fichier+DB). v1 : pas de compression ni thumbnail (thumbnail_path = filepath).
- Capteurs masqués en autonome : module Dashboard, nav "Constantes (T°/VPD)" (filterForStandalone dans Layout), onglets Paramétrage "Capteurs" et "Sauvegarde et restaurations".
- Doc : [[features/mobile-standalone]] créée (architecture src/local/, dual-mode, couverture, limites v1), liens dans mobile-app + index.
- Restent en 501 : exports PDF (fiche culture, étiquettes QR, calendrier), exports/imports CSV.
- **Phase B (B0→B6) terminée** — reste le test APK réel (Actions → Build Android APK).

---

## [2026-07-06] Feature | Sprint B5 — transverses en mode standalone — validé

Portage dashboard.py, calendrier.py, search.py, consommation.py, historique_culture.py + cultures/compare :
- `dashboard.ts` : stats complètes (6 modules), arrosage-boxes (+flush), burping-reminders (fréquences 1/3/7/14j), ipm-warnings (délai récolte, alerte rouge), legacy /dashboard. Capteurs Govee → null.
- `transverses.ts` : calendrier global (mois + export plage + cultures-actives), recherche globale (5 catégories), cultures/compare complet (durées, rendements, coûts, LSO vs marques engrais, détail coût/recette, hauteurs, arrosages cumulés), historique cultures CRUD + plants + prix-graine.
- `consommation.ts` : sessions CRUD + stats (périodes, par type/vapo, moyenne 7j, projection stock).
- Vérifs : tsc + build + 25 requêtes SQL sur schéma réel. import/export CSV → B6.

---

## [2026-07-06] Feature | Sprint B4 — recettes & sol vivant en mode standalone — validé

Portage des 6 routers recette_* + preparation_substrat, suivi_sol_vivant, croisement, open_field, notation_variete :
- `recettes.ts` : factory générique (engrais/TCO/LSO/réamendement/arrosage/fermentation) — CRUD + lignes produits enrichies, remplacement des lignes en update. Export/import CSV → 501.
- `sol-vivant.ts` : préparation substrat (JSON pots/résultat) + suivi pots avec coûts estimés (normalisation unités) et 5 collections d'événements ; déduction stock engrais sur ajout d'arrosage.
- `croisement.ts` : pollen (péremption auto, décrément stock, blocage si utilisé) + croisements + finalisation récolte (variété résultante, breeder, pack maison, graines).
- `open-field.ts` : projets/mères/pères + récolte mère (variété OF + pack + graines, statut projet auto).
- `notation.ts` : scores calculés + tri note finale + extraction-stats par variété.
- Vérifs : tsc + build + 27 requêtes SQL sur schéma réel.

---

## [2026-07-06] Feature | Sprint B3 — post-récolte en mode standalone — validé

Portage sechage.py, curing.py, stock.py, stock_alert_seuils.py, extractions.py, vaporisateur.py + routes cultures liées :
- `sechage-curing.ts` : sessions séchage/curing CRUD + plantes (statuts auto, lifecycle culture), WPFF complet (stock + action + archivage), cultures/sechage/plants enrichi, éligibles, plants-by-variete, stock-info, bocal-timeline.
- `stock.ts` : CRUD enrichi, bocaux-disponibles, sortie, auto-clôture, origine (traçabilité complète), StockAlertSeuil CRUD + check + seed Fleur.
- `extractions.ts` : rosin (multi-sources, déduction, stock Rosin lié id_stock_produit, synchro édition delta, ages_sources) + hash (Polinator/Ice-o-lator, stocks par maillage, stats).
- `vaporisateur.ts` : CRUD + consommables + session (déduction stock) + stocks-vapo + marques/modeles.
- Vérifs : tsc + build + 30 requêtes SQL sur schéma réel. Reste : B4 recettes, B5 transverses, B6 photos/PDF/CSV.

---

## [2026-07-05] Bugfix | CI — package-lock.json désynchronisé après ajout @capacitor-community/sqlite

Le commit B0-B2 ajoutait la dépendance dans package.json sans régénérer le lockfile (npm install échouait sur le montage sandbox) → `npm ci` en erreur dans docker-publish (Dockerfile.prod) et android-apk. Fix : lockfile régénéré (`npm install --package-lock-only`, +273 lignes), `npm ci` vérifié en local.

---

## [2026-07-05] Feature | Sprint B2 — cœur culture en mode standalone — validé

Portage de cultures.py (2910 lignes) + plan_culture.py en handlers TS locaux :
- `cultures-helpers.ts` : enrichissements (culture/plant/action), conversion d'unités, coûts complets (électricité 18h/12h + intensité dimmer par lampe + prix kWh AppSettings, engrais recette×volume, graines, €/g), date récolte estimée, clôture auto, archivage HistoriqueCulture/HistoriquePlant, effets d'actions (germination, croissance, floraison + prévisions recolte_prevue, 12/12, récolte, curing, fin_curing → création Stock enrichie avec traçabilité, déduction stock engrais/TCO, rempotage).
- `cultures.ts` : CRUD cultures (règles 1 culture active/espace + conflits pots 409), plants (CRUD, transfert, clonage multi, enraciner, clone-rate), actions (globale éclatée/ciblée/space_only), calendrier par mois, coûts, stats, utils (pots, transfer-targets, espaces-clone, recettes-sol, dernier-tco).
- `plan-culture.ts` : plans + variétés + catalogue filtré + calcul nb pots.
- `router.ts` : params :id* ne matchent que des chiffres (évite /cultures/pots avalé par /cultures/:id).
- Vérifs : tsc + build + 33 requêtes SQL testées sur schéma réel.
- Reportés : photos (Filesystem), exports PDF/CSV, compare (B5), sechage/curing/stock-info (B3).

---

## [2026-07-05] Feature | Sprint B1 — référentiels en mode standalone — validé

Portage des routers référentiels en handlers TS locaux (`src/local/handlers/`) :
- referentiels.ts (breeders, fournisseurs, variétés avec 409 + FK NULL), graines.ts (packs, packs/complet, ajustement graines, toggle, catalogue), materiel.ts (CRUD, filtre disponibles, age_jours, caracteristiques JSON), espaces.ts (CRUD + équipements + materiel-en-use), engrais.ts (CRUD + achats/recharger/vider-stock), parametres.ts (app-settings + listes).
- `seeds.ts` : AppSettings + ~35 listes déroulantes insérées à la création de la base (miroir backend).
- `helpers.ts` : one/count/insert/updateById/boolify/jsonify/ageJours.
- Fix important : materiel/appSettings/parametres/historiqueCulture/photos utilisent l'axios global → adapter local aussi sur `axios.defaults` en standalone, avec passthrough réseau pour URLs absolues (test connexion serveur OK).
- Vérifs : tsc + vite build + 15 requêtes SQL testées sur base SQLite créée du schéma.
- Reste en 501 : cultures, dashboard, post-récolte, recettes, transverses, CSV, bocal-timeline.

---

## [2026-07-05] Feature | Sprint B0 — fondations mode standalone — validé

Fondations du mode autonome (Phase B) :
- `ModeSetup.tsx` remplace `ServerSetup.tsx` : choix Autonome/Serveur au 1er lancement natif (rétro-compat : URL serveur existante → mode serveur).
- `client.ts` : clé `gm_mode`, `getAppMode`/`setAppMode`/`isStandalone`/`isNativeApp`, adapter local branché sur Axios en standalone.
- `src/local/` : `schema.ts` (78 tables générées depuis les modèles SQLAlchemy, dialecte SQLite), `db.ts` (@capacitor-community/sqlite, migrations PRAGMA user_version), `router.ts` (routes + LocalHttpError), `adapter.ts` (Axios → dispatch local, 501 si route non portée). `/health` local.
- Paramétrage → Général : section "Mode de fonctionnement" (boutons Autonome/Serveur, natif uniquement).
- Vérification : tsc + build Vite OK (via copie /tmp, sync sandbox en retard).

---

## [2026-07-05] Roadmap | Phase B mode standalone — plan dual-mode validé

Clarification et découpage de la Phase B dans [[roadmap]] :
- **Dual-mode** : la Phase B s'ajoute au mode serveur (2 choix au 1er lancement : Standalone SQLite local ou Serveur local/distant, modifiable dans Paramétrage).
- **Modes indépendants** : pas de sync, import/export JSON en passerelle manuelle.
- **Architecture** : backend local TypeScript derrière adapter Axios, contrat `src/api/*.ts` inchangé, backend Python non touché.
- Découpage en 7 sprints B0–B6 (fondations → référentiels → cœur culture → post-récolte → recettes/sol → transverses → limitations/polish).

---

## [2026-07-04] Maintenance | Wiki — harmonisation des préfixes de couche (database-/api-) — validé

Suite du fix graph view : certains fichiers de `database/` et `api/` portaient le préfixe de couche, d'autres non — nommage incohérent et graphe ambigu (`culture` vs `cultures` vs `metier-cultures`).

**Fix — 10 renommages pour que chaque note porte sa couche dans son nom** :
- `database/culture.md` → `database-culture.md`, `equipment.md` → `database-equipment.md`, `sensors.md` → `database-sensors.md`, `spaces.md` → `database-spaces.md`, `stock.md` → `database-stock.md`
- `database/schema-overview.md` → `database-overview.md` (symétrie avec `api-overview` / `frontend-overview`)
- `api/cultures.md` → `api-cultures.md`, `calendrier.md` → `api-calendrier.md`, `infrastructure.md` → `api-infrastructure.md`, `stock-extractions.md` → `api-stock-extractions.md`

Tous les `[[wikilinks]]` mis à jour, vérification : aucun lien cassé, chaque lien pointe vers un fichier existant. Convention désormais : `database-*`, `api-*`, `metier-*` ; les features restent sans préfixe (noms déjà uniques).

---

## [2026-07-04] Feature | Wiki — vue métier "Vue métier" (wiki/domains/) — validé

Ajout d'une navigation par domaine fonctionnel (cultures, graines, recettes/sol vivant, stock/extractions, équipement/espaces, capteurs, photos, mobile) en complément du wiki technique (api/database/frontend), pour une lecture plus "parlante" côté humain.

9 fichiers créés dans `wiki/domains/` : `metier-index.md` + 8 hubs (`metier-cultures.md`, `metier-graines.md`, `metier-recettes-sol-vivant.md`, `metier-stock-extractions.md`, `metier-equipement-espaces.md`, `metier-capteurs.md`, `metier-photos.md`, `metier-mobile-app.md`). Chaque hub liste les fonctionnalités en langage naturel puis renvoie vers le détail technique existant. Lien ajouté en tête de `wiki/index.md`.

**Correction appliquée en cours de route** : les fichiers avaient d'abord été créés sans préfixe (`domains/cultures.md`, `domains/photos.md`, `domains/mobile-app.md`, `domains/stock-extractions.md`, `domains/index.md`) — collision de basename avec des fichiers existants (`api/cultures.md`, `features/photos.md`, `features/mobile-app.md`, `api/stock-extractions.md`, `wiki/index.md`), rendant le graph view à nouveau illisible (même symptôme que le fix précédent). Renommés avec préfixe `metier-` pour garantir l'unicité, tous les wikilinks mis à jour.

---

## [2026-07-04] Maintenance | Wiki — renommage fichiers ambigus pour le graph view Obsidian (validé)

Le vault Obsidian ("2nd Brain" basé sur NicholasSpisak/second-brain) affichait un graph illisible : plusieurs dossiers (`api/`, `database/`, `frontend/`) réutilisaient les mêmes noms de fichiers génériques (`overview.md`, `recipes.md`, `planning.md`, `living-soil.md`, `graines.md`). Obsidian affiche le nom de fichier seul dans le graph view (pas le chemin), donc ces doublons apparaissaient comme des nœuds distincts mais indiscernables.

**Fix — renommage en noms uniques et auto-descriptifs**, liens internes mis à jour :
- `api/overview.md` → `api/api-overview.md`
- `frontend/overview.md` → `frontend/frontend-overview.md`
- `api/recipes.md` → `api/api-recipes.md`, `database/recipes.md` → `database/database-recipes.md`
- `api/planning.md` → `api/api-planning.md`, `database/planning.md` → `database/database-planning.md`
- `api/living-soil.md` → `api/api-living-soil.md`, `database/living-soil.md` → `database/database-living-soil.md`
- `api/graines.md` → `api/api-graines.md`, `database/graines.md` → `database/database-graines.md`

Tous les `[[wikilinks]]` (index.md + fichiers concernés) mis à jour en conséquence. Aucun lien cassé, plus aucun basename dupliqué dans `wiki/`.

**Note :** "Sans titre.base" / "Sans titre.canvas" visibles isolés dans le graph = fichiers Obsidian par défaut, sans rapport avec le wiki — à supprimer manuellement dans Obsidian si besoin.

---

## [2026-07-04] Bugfix | Mobile — /health non proxifié + contenu caché derrière la bottom nav (validés)

**Fix 1 — test de connexion "serveur injoignable"** alors que le navigateur marchait :
l'app teste `GET <url>/health`, mais la route n'était relayée vers le backend nulle part.
- `vite.config.ts` — proxy `/health` → backend (dev :5173)
- `nginx.conf` (dev :80) — location `/health`
- `frontend/Dockerfile.prod` — la config nginx prod ne proxifiait **rien** (ni /api, ni /uploads — contrairement au commentaire du compose ; la prod entière aurait été cassée) → ajout des 3 proxies + `client_max_body_size 20M`

**Fix 2 — dernières lignes cachées derrière la bottom nav** (toutes pages) : bug 100vh mobile — `h-screen` dépasse la zone visible (barre URL / barre gestes / webview).
- `index.css` — classe `.h-screen-safe` (100vh fallback + **100dvh**)
- `Layout.tsx` — racine `h-screen-safe` + padding bas `calc(6rem + env(safe-area-inset-bottom))`
- Desktop inchangé (100dvh = 100vh sur PC)

**Règle de mise à jour APK** (documentée dans [[features/mobile-app]]) : fix backend/serveur → rien côté téléphone · fix interface → rebuild APK (Actions ou tag).

---

## [2026-07-04] Feature | Sprint Mobile A4 — App Android Capacitor + APK CI (validé) — Phase A complète

- `frontend/capacitor.config.ts` — appId `com.growmanager.app`, webDir dist, androidScheme `http` + cleartext true (serveurs locaux/Tailscale sans mixed-content).
- `package.json` — @capacitor/core+cli+android ^7 en devDeps · retrait `vite-plugin-pwa` (config obsolète : icône inexistante + collision avec le manifest statique A3) · lockfile régénéré · `vite.config.ts` nettoyé.
- `ServerSetup.tsx` (nouveau) — écran premier lancement natif : saisie URL + test `/health` + reload. Gate dans `App.tsx` via `window.Capacitor.isNativePlatform()` + `getServerUrl()`.
- `photos.ts` (`photoUrl`) + `calendarPdfExport.ts` — URLs `/uploads` via `serverFileURL()`/`getServerUrl()` pour le mode distant.
- `frontend/assets/` — icon.png 1024 + splash.png 2732 générés depuis `IconSeul.png` (source pour `@capacitor/assets`).
- `.github/workflows/android-apk.yml` — build APK debug sur workflow_dispatch ou tag `vX.Y.Z` : npm ci → build → cap add android → assets generate → gradlew assembleDebug → artifact + release. Premier run : ✅ Success 2m30s. Node 20→22 (dépréciation runners).
- `.gitignore` — frontend/android/, frontend/icons/, *.apk.
- Wiki : [[features/mobile-app]] créé (architecture, build, procédure Tailscale détaillée) + index.
- **Phase A terminée** : app mobile Android connectée au serveur auto-hébergé. Phase B (autonome SQLite) au backlog.

---

## [2026-07-04] Feature | Sprint Mobile A3 — URL serveur configurable + PWA (validé)

**URL serveur configurable**
- `api/client.ts` — nouvelles fonctions exportées : `getServerUrl()` / `setServerUrl()` (clé localStorage `gm_server_url`), `apiBaseURL()` (vide → `/api` inchangé ; renseignée → `<url>/api`), `serverFileURL(path)` (pour `/uploads/...` en distant), `testServerConnection(url)` (GET `<url>/health`, timeout 5s).
- `Parametrage.tsx` — section "Serveur (app mobile)" dans l'onglet Général : input URL + bouton Tester + Enregistrer (reload auto pour recharger le client Axios).

**PWA**
- `frontend/public/manifest.webmanifest` — standalone, portrait, theme `#2d6a4f`.
- Icônes générées depuis `IconSeul.png` : `pwa-192.png`, `pwa-512.png`, `pwa-512-maskable.png` (fond brand, logo 62%).
- `index.html` — `<link rel="manifest">`, apple-touch-icon → pwa-192, viewport `viewport-fit=cover`.
- ⚠ Limite connue : install PWA "standalone" Chrome Android exige HTTPS ; en `http://IP` locale = raccourci simple. L'APK Capacitor (A4) n'a pas cette contrainte.

---

## [2026-07-04] Feature | Sprint Mobile A2 batch 2 — pages restantes responsive (validé)

Audit des 24 pages restantes : la plupart déjà conformes (headers `flex-col lg:flex-row` ou `flex-wrap`, tables `overflow-auto`, grilles avec breakpoints). Corrections :
- `Croisement.tsx` — header `flex-wrap gap-3` + table croisements `overflow-hidden` → `overflow-x-auto`
- `SuiviConstantes.tsx` — header `flex-wrap gap-3` (boutons Import CSV / Lire maintenant)
- `Consommation.tsx` — header `flex-wrap gap-3` (bouton Nouvelle session)
- Graines / Extractions (prioritaires Pik) : déjà conformes, aucun changement
- Cas limites laissés tels quels (tiennent sur 360px) : mini-grilles stats 3-4 col (Statistiques, Culture, Materiel, durées SechageCuring)
- `tsc --noEmit` OK · Sprint A2 complet validé

---

## [2026-07-04] Feature | Sprint Mobile A2 batch 1 — 4 pages principales responsive (validé)

- `CalendrierGlobal.tsx` — `DayCell` mode compact mobile (< `sm`) : pastilles colorées par type d'action (couleur culture si event unique, gris si groupe), cellules `min-h-[52px]`, tap jour → DayModal. Chips détaillées inchangées ≥ `sm`.
- `Culture.tsx` — modal Dates clés : `max-h-[90vh] overflow-y-auto`.
- `Parametrage.tsx` — modal confirmation import : idem.
- Dashboard et Stock audités : déjà responsive (grilles breakpoints, tables `overflow-auto`), aucun changement.
- Compilation `tsc --noEmit` OK. Zéro impact desktop.

---

## [2026-07-04] Feature | Sprint Mobile A1 — bottom nav + modals (validé)

Lancement de la **Phase Mobile** (plan "A puis B" validé — voir section dédiée dans [[roadmap]]).

**Sprint A1 livré :**
- `Layout.tsx` — bottom nav mobile refaite : 4 raccourcis (Dashboard, Culture, Calendrier, Stock) + bouton "Plus" ouvrant la sidebar mobile. Remplace l'aplatissement des 28 items. Safe-area `env(safe-area-inset-bottom)`.
- `NouveauSessionVapoModal.tsx` — ajout `max-h-[90vh] overflow-y-auto` (seule modal sur 39 sans le pattern standard).
- Zéro impact desktop (breakpoints `lg:` inchangés). Compilation `tsc --noEmit` OK.

**Wiki :** section Phase Mobile dans [[roadmap]] + section bottom nav dans [[frontend/frontend-overview]].

---

## [2026-07-04] Bugfix | Coquille "bocalx" → "bocaux" (pluriel)

**Bug corrigé :** Le badge d'alerte stock du Dashboard et le bouton de confirmation d'ouverture bocaux dans SechageCuring affichaient "2 bocalx" au lieu de "2 bocaux".

**Cause :** Pluralisation naïve `bocal${n > 1 ? 'x' : ''}` — ajoute un "x" à "bocal" au lieu du vrai pluriel français "bocaux" (pluriel irrégulier).

**Fix :** Remplacé par un ternaire complet sur le mot entier : `${n > 1 ? 'bocaux' : 'bocal'}`.

**Fichiers modifiés :**
- `frontend/src/pages/Dashboard.tsx` (l.270) — badge alerte stock
- `frontend/src/pages/SechageCuring.tsx` (l.888) — bouton "Ouvrir X bocaux"

---

## [2026-06-24] Feature | Âge de la plante lors de l'extraction Rosin

### Besoin
Dans la fiche d'une extraction Rosin (Extractions → clic sur une extraction), afficher l'âge **figé** de la plante au moment de l'extraction = `date d'extraction − date de fin de curing`. Valeur qui ne bouge jamais (ne dépend pas de la date du jour). Affichage juste avant les Notes.

### Modifications
- **Backend** (`extractions.py`) : helpers `_age_source_for_stock()` + `_build_ages_sources()` ; remonte `id_stock_source`/`sources[]` → `Stock.id_plant` → `Plant` → dernière `PlantCuring` clôturée. Une entrée par source (ids dédoublonnés).
- **Schéma** (`schemas/extraction.py`) : nouveau `AgeSource` + champ `RosinExtractionRead.ages_sources`.
- **Frontend** : section « Âge lors de l'extraction » dans `ExtractionDetailModal.tsx` (avant Notes) ; format `21 jours` / `84 jours (~3 mois)` au-delà de 45 j ; `AgeSource` + champ dans `api/stock.ts` (exclu des payloads create/update).
- **Fallbacks** : « Plante source non liée » (pas de `Stock.id_plant`) / « Fin de curing non renseignée » (curing non clôturé).
- Aucune migration DB.

### Wiki
- `api/stock-extractions.md` — section « Âge lors de l'extraction (2026-06-24) »
- `database/stock.md` — note enrichissement `ages_sources` sous RosinExtraction

---

## [2026-06-17] Feature | Édition d'extraction Rosin + maillage obligatoire

### Besoin
Une extraction Rosin a pu être validée sans maillage. Deux demandes : (1) pouvoir modifier une extraction depuis la liste (notamment maillage et poids sortie), (2) rendre le maillage obligatoire.

### Modifications
- **Maillage obligatoire** : `RosinExtractionCreate`/`RosinExtractionUpdate` → `maillage: str` ; garde backend (400 si vide) dans `create`+`update` ; `<select required>` + validation JS dans les deux modals.
- **Endpoint `PUT /api/rosin/{id}`** (`update_rosin_extraction`) : édite tous les paramètres, **ne re-déduit pas** les stocks sources, **synchronise le stock Rosin produit** (quantité par delta + maillage).
- **Lien extraction ↔ stock produit** : nouvelle colonne `RosinExtraction.id_stock_produit` (posée à la création après `flush`). Rétrocompat : best-effort par date+maillage+quantité pour les anciennes extractions.
- **Frontend** : nouveau `EditExtractionModal.tsx` (édition complète préremplie) ; bouton crayon ✏️ sur chaque ligne `Extractions.tsx` ; `rosinAPI.update()` dans `api/stock.ts`.
- **Migration auto** : `("RosinExtraction", "id_stock_produit", "ALTER TABLE RosinExtraction ADD COLUMN id_stock_produit INT")` ajoutée à `run_migrations()` dans `main.py` → créée au prochain démarrage backend, aucun SQL manuel.

### Wiki
- `api/stock-extractions.md` — endpoint PUT + section édition/maillage
- `database/stock.md` — colonnes `id_stock_produit` et `maillage` obligatoire

---

## [2026-06-04] Bugfix | Migration manquante : Stock.substrat_type

### Problème
Les nouvelles installations depuis GitHub crashaient au démarrage du backend avec :
```
sqlalchemy.exc.OperationalError: (1054, "Unknown column 'Stock.substrat_type' in 'field list'")
```
Le Dashboard était inaccessible.

### Cause
La colonne `substrat_type VARCHAR(200)` était présente dans le modèle SQLAlchemy (`Stock`) mais absente de la liste `run_migrations()` dans `main.py`. La migration automatique au démarrage ne créait donc jamais cette colonne sur les nouvelles installations.

### Fix
- **`backend/app/main.py`** — ajout de l'entrée `("Stock", "substrat_type", "ALTER TABLE Stock ADD COLUMN substrat_type VARCHAR(200) NULL")` dans `run_migrations()`

### Fix ponctuel pour les installations existantes affectées
```powershell
docker compose exec db mysql -u growuser -pgrowpassword growmanager -e "ALTER TABLE Stock ADD COLUMN substrat_type VARCHAR(200) NULL;"
docker compose restart backend
```

Operations: `bootstrap`, `ingest`, `query`, `lint`, `update`

---

## [2026-05-25] update | Tri alphabétique plantes actives dans PlantesTab

Plantes actives triées A→Z par `nom_affichage` (`.localeCompare 'fr'`). Groupes de variétés également triés alphabétiquement. Fichier modifié : `frontend/src/components/culture/PlantesTab.tsx`.

---

## [2026-05-25] update | Chantier TypeScript — 5 fichiers tronqués réparés + 7 erreurs tsc corrigées

**Contexte :**
`tsc --noEmit` retournait des erreurs JSX sur plusieurs fichiers. Diagnostic : fichiers écrits partiellement lors de sessions précédentes (tronqués en cours d'écriture), plus des erreurs de type pré-existantes.

**Fichiers tronqués réparés (JSX reconstitué) :**
- `frontend/src/components/NouveauPackModal.tsx` — bouton submit avec ternaire `isPending`/`Save`/`Plus`
- `frontend/src/components/SuiviSolVivantModal.tsx` — contenu dupliqué retiré (footer déjà complet)
- `frontend/src/pages/Culture.tsx` — fermeture `{showNewModal && ...}` + `</div>` + return + doublon supprimé
- `frontend/src/pages/Croisement.tsx` — fermeture table pollen (`</td></tr></tbody></table>`) + `setRecolteCroisement(null)` tronqué
- `frontend/src/components/culture/PhotoGallery.tsx` — bouton suppression, badge plante, fermeture grid, lightbox

**Erreurs TypeScript corrigées :**
- `api/stock.ts` : ajout champ `maillage_polinator?: string` dans l'interface `HashExtraction` (utilisé par `NouvelleHashModal` mais absent du type)
- `SensorDayChart.tsx` : formatters recharts (`Tooltip` + `Legend`) typés `any` pour `props`/`entry` (recharts `DataKey` est `string | number | function`, pas juste `string`)
- `StockOriginDrawer.tsx` : import `FlaskConical` inutilisé supprimé
- `StatsTab.tsx` : constante `PHASES_VEG` inutilisée supprimée
- `Croisement.tsx` : `EditCroisementModal` câblé dans la section modals (feature déjà codée mais jamais rendue — `editCroisement` state + composant désormais reliés)

**Résultat :** `tsc --noEmit` → 0 erreur, build Vite propre.

---

## [2026-06-02] update | Bug fix — onglet "En curing" affichait les plantes déjà en stock

**Symptôme :** Les plantes dont le curing était terminé (bouton "Terminer" dans SechageCuring) continuaient d'apparaître dans l'onglet "En curing" de la page Stock.

**Cause :** Dans `Stock.tsx`, le `useMemo` `curingPlants` itérait sur toutes les plantes de toutes les sessions `active`, sans filtrer celles dont `date_fin_curing` est renseigné. Une session curing reste `statut='active'` tant qu'elle n'est pas explicitement fermée, donc les plantes terminées restaient visibles.

**Fix :** Ajout de `.filter(p => !p.date_fin_curing)` dans le `useMemo` `curingPlants` de `frontend/src/pages/Stock.tsx`.

---

## [2026-05-25] update | Plant — numéro de graine dans le paquet (rang) au lieu de l'id_graine global

**Bug corrigé :**
Le `nom_affichage` d'une plante affichait `Bleu Roi (True F1) #1758` (id_graine global DB) au lieu du rang dans le paquet (`#5`, `#6`…).

**Fix backend (`cultures.py`) :**
- `_build_plant_name(graine, numero, db=None)` : si `db` est fourni et que la graine a un `id_packgraine`, calcule le rang 1-based de la graine dans son paquet (toutes les graines du pack triées par `id_graine`, `index + 1`). Fallback sur `numero` si db absent.
- Création bulk (NouvellerCultureModal) : passage de `db` à `_build_plant_name`
- `add_plant` (ajout unitaire depuis PlantesTab) : si `id_graine` fourni, recalcule le nom via `_build_plant_name` avant création — remplace le `nom_affichage` envoyé par le frontend (qui était juste `variete_nom` sans numéro)

**Migration one-shot :** `backend/migrate_plant_names.py`
- Recalcule et met à jour `nom_affichage` pour toutes les plantes existantes liées à une graine
- Commande : `docker compose exec backend python migrate_plant_names.py`

**Fichiers modifiés :**
- `backend/app/routers/cultures.py` — `_build_plant_name`, `add_plant`
- `backend/migrate_plant_names.py` — script migration (nouveau)

---

## [2026-05-25] update | PlantesTab — groupement des plantes actives par variété

**Feature validée :**
Dans l'onglet "Plantes" d'une culture, la section "Plantes actives" regroupe désormais les plantes par variété quand plusieurs variétés coexistent.

**Comportement :**
- Si ≥ 2 variétés différentes parmi les plantes actives → affichage en accordéons (un par variété)
- Chaque accordéon : header cliquable (icône ▶/▼ + Leaf + nom variété + breeder + badge "N plantes")
- Clic sur le header → déplier/replier la liste des PlantCards
- Groupes ouverts par défaut
- Si 1 seule variété → affichage à plat inchangé (rétro-compatibilité)

**Composant ajouté :** `VarieteGroup` dans `PlantesTab.tsx`
**Import ajouté :** `ChevronDown`, `ChevronRight` (lucide-react)

**Fichier modifié :** `frontend/src/components/culture/PlantesTab.tsx`

---

## [2026-05-18] update | Bugfix — Restauration SQL échoue (TLS self-signed certificate)

**Bug corrigé :**
La restauration de base de données via `/api/backup/restore` échouait avec `ERROR 2026 (HY000): TLS/SSL error: self-signed certificate in certificate chain` quand le serveur MySQL cible utilise un certificat auto-signé.

**Cause :** La commande `mysqldump` (export) avait déjà `--skip-ssl` mais la commande `mysql` (restore) ne l'avait pas.

**Fix :** Ajout de `--skip-ssl` dans la liste d'arguments de `subprocess.run(["mysql", ...])` dans `backup_restore()`.

**Fichier modifié :** `backend/app/routers/import_export.py`

---

## [2026-05-18] update | Bugfix — CalendrierGlobal heure 02:00 (timezone UTC)

**Bug corrigé :**
Dans `EventDrawer` (CalendrierGlobal.tsx), toutes les actions affichaient "À 02:00".

**Cause :** `new Date(event.date_action)` sur une chaîne `"YYYY-MM-DD"` sans heure est interprétée en UTC midnight. La France étant UTC+2, minuit UTC → 02:00 locale.

**Fix :** Parsing via `.slice(0, 10) + 'T12:00:00'` (même pattern que `DayModal` ligne 414). L'heure est supprimée de l'affichage (non significative pour les actions de culture).

**Fichier modifié :** `frontend/src/pages/CalendrierGlobal.tsx`

---

## [2026-05-18] update | Stock — fix engrais_type par plante (pas par culture entière)

**Bug corrigé :**
Dans une culture multi-substrat (ex: un pied Coco/Aptus + un pied LSO/Terralba dans la même tente), le calcul des marques engrais prenait tous les arrosages de la culture → contamination croisée entre pieds.

**Fix :** filtre `id_plant = cette_plante OR id_plant IS NULL OR global_culture = 1` dans :
- `fin_curing` handler (cultures.py)
- endpoint `GET /plant/{id}/stock-info`

Logique : seuls les arrosages spécifiques à cette plante + les arrosages globaux (appliqués à toute la culture) sont pris en compte.

**DB corrigée :** stocks 48/49/50 → `engrais_type = 'Aptus'` (au lieu de 'Aptus, Terralba')

**Fichier modifié :** `backend/app/routers/cultures.py`

---

## [2026-05-18] update | Stock Fleur — bug casse, substrat_type, engrais marques, bocal, auto-remplissage

**Bugs corrigés :**
- `type_stock="fleur"` (minuscule) au lieu de `"Fleur"` lors du passage `fin_curing` → `cultures.py` l.698 corrigé + 2 entrées DB mises à jour
- `substrat_type` écrasé à null par le modal lors d'une modification → corrigé via auto-remplissage

**Nouvelles colonnes Stock :**
- `substrat_type VARCHAR(200)` : substrat de la plante (Coco, Sol Vivant — Recette X…)
- `engrais_type` élargi à VARCHAR(200) : marques uniques des produits engrais utilisés en arrosage (ex: "Aptus, Terralba")
- `id_plant` : traçabilité plante source (maintenant rempli au fin_curing)
- `id_materiel_bocal` : bocal de la session de curing (maintenant rempli au fin_curing)

**Nouvel endpoint :** `GET /api/cultures/plant/{id_plant}/stock-info`
Retourne `{ sous_type_stock, lampe_type, substrat_type, engrais_type }` dérivés de la culture.
Logique : type_culture → sous_type, dernière action lampe → lampe_type, plant.substrat → substrat_type, recettes arrosage_engrais → ProduitEngrais.marque uniques.

**Modal NouveauStockModal :**
- `useEffect` sur `form.id_plant` → appel `getPlantStockInfo()` → auto-remplit sous_type, lampe, substrat, engrais
- Badge vert "✓ rempli depuis la culture" affiché après auto-remplissage
- Substrat et Engrais : champs `<select>` alimentés par listes paramétrage (`substrats` et `engrais`)
- `substrat_type` ajouté au form state, payload, et reset on type change

**Affichage Stock.tsx :**
- Colonne renommée "Substrat / Engrais"
- Substrat en ligne principale, engrais en ligne secondaire (gris plus petit) — indépendants

**Fichiers modifiés :**
- `backend/app/routers/cultures.py` — fix `type_stock="Fleur"`, endpoint `/plant/{id}/stock-info`, fin_curing remonte bocal + substrat + engrais + id_plant
- `backend/app/models/all_models.py` — `substrat_type` + `engrais_type` VARCHAR(200)
- `backend/app/schemas/stock.py` — `substrat_type` ajouté
- `backend/app/routers/stock.py` — `substrat_type` dans create/update/read
- `frontend/src/api/stock.ts` — `substrat_type` dans interface Stock
- `frontend/src/api/cultures.ts` — `PlantStockInfo` interface + `getPlantStockInfo()`
- `frontend/src/components/NouveauStockModal.tsx` — auto-remplissage + selects substrat/engrais
- `frontend/src/pages/Stock.tsx` — affichage substrat + engrais séparés

---

## [2026-05-17] update | Détail arrosage engrais dans CalendrierGlobal — 3 encarts + fix [object Object]

**Bug corrigé :**
- `EventDrawer` dans `CalendrierGlobal.tsx` appelait `String(v)` sur les champs array (`produits`, `produits_calcules`, `calculs`) → affichage `[object Object],[object Object],...`
- Fix : ces clés sont exclues du rendu générique, la détection utilise `!Array.isArray(v) && typeof v !== 'object'`

**Feature — 3 encarts pour `arrosage_engrais` :**
1. Encart gris : Recette, pH cible, Volume/plante (`volume_par_plante_l` ou fallback `volume_l`)
2. Encart vert : 🧪 Produits utilisés (depuis `params.produits_calcules`)
3. Encart doré : 💰 Coût par produit + total €

**Nouveau endpoint backend :** `GET /api/cultures/{id}/actions/{id}/cout`  
Calcul : `dosage × volume_total_l × (prix_achat / volume_conditionnement)` par ligne de recette.  
Retourne `ActionCout { cout_total, par_produit: [{nom, cout}] }`. Fonctionne sur anciens events (lit `id_recette` + `volume_total_l` des params).

**Nouveau type frontend :** `ActionCout` + `getActionCout()` dans `api/calendrier.ts`

**Fichiers modifiés :**
- `backend/app/routers/cultures.py` — endpoint `/{culture_id}/actions/{action_id}/cout`
- `frontend/src/api/calendrier.ts` — `ActionCout` interface + `getActionCout()`
- `frontend/src/pages/CalendrierGlobal.tsx` — `EventDrawer` 3 encarts + fix rendu générique

---

## [2026-05-15] update | Bugfix coût engrais culture — x1000 trop cher

**Bug corrigé :**
- Fichier : `backend/app/routers/culture_helpers.py`, fonction `_compute_culture_cost`
- Symptôme : coût engrais affiché sur la culture était 1000× trop élevé (ex : 70€ au lieu de 0.07€ pour 5 mL de mélasse noire)
- Cause : `prix_par_unite = prix_achat / volume_conditionnement` ne convertissait pas les unités (1 L → 1 au lieu de 1000 mL)
- Fix : ajout de `_to_small_unit(val, unite)` qui normalise L→mL et Kg→g avant le calcul
- Le frontend (modal recette) était déjà correct via sa fonction `norm()`

---

## [2026-05-15] update | Export PDF Calendrier Global — v3.3.0

**Feature validée :**
- Nouveau endpoint `GET /api/calendrier/export?date_debut=&date_fin=` (calendrier.py)
- Modal `ExportPDFModal` + bouton "Export PDF" dans header CalendrierGlobal
- Génération HTML jour par jour : cover page + 1 page/jour, events groupés par type avec params/notes
- `window.print()` → PDF natif navigateur · zéro dépendance
- v3.2.0 → v3.3.0

---

## [2026-05-15] update | Review specs V4 — bilan complet + clôture High Priority TODOs

**Bilan review 2026-05-15 :**
- Toutes les features V4 (A–M) : ✅ DONE (confirmé sur code réel)
- HP-1 Launch Culture depuis PlanCulture : ✅ DONE (NouvellerCultureModal + initialData)
- HP-2 Multi-goal but_culture badges : ✅ DONE (split(',') Culture.tsx)
- HP-3 ActionModal global harvest : ✅ VÉRIFIÉ (backend expand par plante actives)
- HP-4 Export CSV PlanCulture : ✅ DONE (endpoint + bouton frontend)
- Croisements (audit marqué 🚧) : ✅ DONE — 1294 lignes frontend + router complet

**Gaps restants après V4 :**
- Stock bulk entry : ❌ non implémenté
- Govee LAN polling : ⚠️ besoin test hardware H5179
- Pas de specs V5 dans Documentation/ — projet en attente d'un nouveau backlog

---

## [2026-05-14] update | Sprint L — Export PDF fiche culture

**Feature :** Export PDF complet d'une fiche culture, généré côté backend avec fpdf2 (déjà présent dans requirements.txt).

**Backend :** `GET /api/cultures/{id}/export/pdf` dans `cultures.py`
- Fiche A4 portrait avec header vert brand, footer paginé
- Sections : Informations générales (2 colonnes dates + infos) · Tableau des plantes (variété, statut, substrat, pot, récolte) · Résumé des actions (comptage par type, grille 3 colonnes) · Coûts (électricité, engrais, graines, total, €/g) · Notes si présentes
- Réutilise `_compute_culture_cost()` et `_enrich_plant()` existants
- Streaming PDF via `StreamingResponse` + header `Content-Disposition`

**Frontend :** Bouton `📄 PDF` dans `CultureDetail` (Culture.tsx)
- Bouton toujours visible (tous statuts) · import `FileDown` depuis lucide-react
- `handleExportPdf` : fetch → blob → `URL.createObjectURL` → download nommé `fiche_{nom}.pdf`
- Spinner `Loader2` pendant la génération

**Fichiers modifiés :**
- `backend/app/routers/cultures.py` — endpoint `/{culture_id}/export/pdf`
- `frontend/src/pages/Culture.tsx` — bouton PDF + handler

---

## [2026-05-13] update | Tri alphabétique par défaut dans le catalogue graines

**Feature :** Le tableau `/graines` est désormais trié par défaut par breeder A→Z, puis variété A→Z à l'intérieur de chaque breeder.

**Changement :** Dans `Graines.tsx`, le `useMemo` `filtered` retournait `base` sans tri quand `sortCol === null`. Remplacé par un `.sort()` avec `localeCompare('fr', { sensitivity: 'base' })` sur breeder puis variété. Les colonnes cliquables ne sont pas affectées.

**Fichier modifié :** `frontend/src/pages/Graines.tsx`

---

## [2026-05-13] update | Bugfix — race condition création variété dans NouveauPackModal

**Bug corrigé :** Dans `NouveauPackModal.tsx`, l'ajout d'une nouvelle variété via le bouton `+` semblait ne pas fonctionner.

**Cause racine :** Race condition entre `queryClient.invalidateQueries` (async) et le rendu du `<select>`. Après création de la variété, `setShowNewVariete(false)` basculait immédiatement sur le select, mais le cache n'était pas encore mis à jour. Le select affichait "— Sélectionner —" car aucune option ne correspondait à l'ID retourné, donnant l'impression que la création avait échoué (alors que la variété était bien créée en DB).

**Fix appliqué :**
- `addVariete.onSuccess` : `invalidateQueries` → `setQueryData` pour mise à jour immédiate du cache
- Même fix appliqué sur `addBreeder` et `addFournisseur` (même pattern, même risque)
- Ajout d'un message d'erreur `addVariete.isError` sous le champ variété

**Fichier modifié :** `frontend/src/components/NouveauPackModal.tsx`

---

## [2026-04-29] update | Setup Git + workflow CI

Mise en place du versioning Git et du workflow de commit.

**Actions réalisées :**
- `git init` + premier commit sur `https://github.com/mdf73/growmanager` (repo privé)
- `.gitignore` créé — exclut `node_modules/`, `__pycache__/`, `.env`, `mysql_data/`
- `.env.example` créé — template des variables d'environnement sans secrets
- `push.bat` créé — script Windows pour committer et pusher en un double-clic

**Workflow de commit :**
1. Claude fait les modifications code + wiki + écrit `_commit_msg.txt`
2. L'utilisateur double-clique sur `push.bat` → git add + commit + push automatique

---

## [2026-05-10] update | Sprint 1 V4 — PPFD/DLI, timer flush, launch culture, déduction engrais

**Features validées :**

- **M — PPFD / DLI** : widget dans `StatsTab.tsx` — calcul PPFD (µmol/m²/s) et DLI (mol/m²/j) depuis puissance lampe + surface espace. Photopériode auto (18h veg / 12h floraison). Indicateurs colorés vs cibles. Fallback si données manquantes. Props `idEspace` + `phase` passés depuis `Culture.tsx`.

- **C — Timer de flush** : colonne `date_debut_flush DATE NULL` sur `Culture` (migration auto `main.py`). Exposée dans `CultureUpdate`, `CultureRead`, serializer `cultures.py`. Bouton toggle dans `Culture.tsx` (visible en phase floraison). Badge 🚿 J+X dans `Dashboard.tsx` via `BoxArrosageStats` enrichi.

- **Launch Culture** : `PlanCulture.tsx` appelle `planCultureAPI.update({ statut: 'lance' })` après création. Badge "Lancé" visible dans le sélecteur de plans.

- **J — Déduction stock engrais** : déjà implémentée dans `cultures.py` (arrosage_engrais via recette RecetteEngrais ou liste manuelle, `max(0, ...)`). Roadmap mise à jour (fausse ❌ → ✅).

**Fix** : `espaceAPI` → `espacesAPI` dans `StatsTab.tsx` (nom correct de l'export).

**Pages wiki mises à jour :** `roadmap.md` — Sprint 1 marqué complété, statuts M/C/J mis à jour.

---

## [2026-04-28] update | Bugfix — nommage des plantes

**Bug corrigé :** `_build_plant_name()` dans `routers/cultures.py` utilisait `plant_counter` (compteur incrémental de la boucle de création) au lieu de `graine.id_graine`.

**Comportement corrigé :** Le nom d'une plante est désormais `<variété> #<id_graine>`, reflétant le numéro réel de la graine utilisée.

**Page mise à jour :** `features/plant-lifecycle.md` — section "Naming Convention" ajoutée.

---

## [2026-04-25] update | Feature — simulateur de récolte sur PlanCulture

Ajout du simulateur de dates de récolte sur la page `/plan-culture` (UI-only, pas de backend).
- `frontend/pages.md` — section PlanCulture mise à jour avec description du simulateur
- `roadmap.md` — feature ajoutée dans Completed (2026-04-25)

---

## [2026-04-24] update | Wiki sync — 5 new routers, 2 new pages, 8 new DB models

Compared wiki state (2026-04-09) against actual codebase. Gaps identified and patched.

**New routers (not documented):**
- `sechage.py` `/api/sechage` + `curing.py` `/api/curing` — séchage/curing refactorisés en sessions indépendantes
- `notation_variete.py` `/api/notations` — système de notation variétés /100
- `vaporisateur.py` `/api/vaporisateurs` — inventaire vaporisateurs + consommables
- `croisement.py` `/api/croisements` — génétique : pollen + croisements (était placeholder)

**New pages (not documented):**
- `ClassementVarietes` `/classement-varietes` — ranking variétés avec scores Culture/Conso
- `Croisement` `/croisement` — génétique complètement implémentée (était "coming soon")
- `RecettesSchemas` `/recettes/schemas-engrais` — schémas engrais par période (était placeholder)

**New DB models:**
- `SessionSechage`, `PlantSechage`, `SessionCuring`, `PlantCuring` — refacto séchage/curing
- `NotationVariete` — scoring variétés
- `Vaporisateur`, `VapoConsommable` — inventaire vaporisateurs
- `Pollen`, `Croisement` — génétique

**Files updated:** `api/overview.md`, `frontend/pages.md`, `database/schema-overview.md`, `roadmap.md`, `overview.md`

---

## [2026-04-09] bootstrap | Initial wiki creation from full codebase exploration

Explored entire GrowManager codebase (backend + frontend + docs) and bootstrapped the wiki from scratch.

**Coverage:**
- 24+ SQLAlchemy models across 10 domain groups
- 23 FastAPI routers with all endpoints documented
- 24 frontend pages + routing table
- 4 cross-cutting feature flows
- Architecture patterns and dev rules
- Consolidated roadmap from existing docs

**Pages created:** 28 pages across 6 sections + index + log + overview

---

## [2026-05-14] Feature E — Comparaison inter-cultures (Sprint 4)

### Nouvelles fonctionnalités
- **`GET /api/cultures/compare?ids=1,2,3`** : endpoint multi-culture retournant données complètes (durées, rendement, coûts, espace, lampes, LSO/TCO, marques engrais, hauteurs, arrosages)
- **`ComparaisonCultures.tsx`** (`/comparaison-cultures`) : page complète de comparaison
  - Sélecteur dropdown 2-3 cultures (actives + terminées + séchage/curing)
  - Tableau comparatif côte-à-côte avec highlight meilleure valeur
  - Détail TCO par type (Croissance/Floraison/Stretch/Correctif) pour cultures LSO
  - Graphique hauteurs superposées (moyenne par culture, axe X continu J0→J_max)
  - Graphique arrosages cumulés (AreaChart, axe continu)
  - Section "Détail coût engrais par recette" : volume, coût, coût/L (rouge si > 1€/L)

### Bugfixes
- **Double-comptage volume arrosage** : en mode "arrosage global", le backend crée N actions per-plante avec `volume_l = volume_total`. Fix : utiliser `volume_par_plante_l` (si disponible et `global_culture=False`) pour le calcul des coûts (`_compute_culture_cost`) et du volume affiché dans le compare
- **Séparation volume total / volume engrais** : `volume_arrosage_total_l` (tous types) et `volume_arrosage_engrais_l` (recette engrais uniquement) exposés dans l'API compare
- **Axe X graphiques** : ticks réguliers de J0 à J_max (tous les 5/10/20/30j selon durée) — plus de sauts bizarres liés aux jours sans données

### Files modified
- `backend/app/routers/cultures.py` — ajout endpoint `/compare`, fix `_compute_culture_cost` (volume_par_plante_l), fix compare arrosage
- `frontend/src/api/comparaison.ts` — interfaces + fonctions API
- `frontend/src/pages/ComparaisonCultures.tsx` — page complète (~600 lignes)
- `frontend/src/App.tsx` — route `/comparaison-cultures`
- `frontend/src/components/Layout.tsx` — nav sous-menu Culture

## [2026-09-12] Historique des emplacements de culture

Merge de la **PR #6** (contributeur externe Devilouned) : `git pull` avant lecture, revue et merge de deux PR indépendantes du même contributeur (voir aussi PR #5, corrections demandées, non mergée en l'état).

### Nouvelles fonctionnalités
- **`CultureEmplacement`** (nouvelle table) : historique des affectations culture ↔ espace, en intervalles `[date_debut, date_fin)`. Voir [[database/database-spaces]].
- **`POST /api/cultures/{id}/deplacer`**, **`PUT /api/cultures/{id}/emplacements/{id}`**, **`GET /api/cultures/{id}/emplacements`**, **`GET /api/cultures/{id}/espace-at`** : nouveaux endpoints de gestion/consultation de l'historique.
- **`DeplacerCultureModal`** et **`ModifierDateEmplacementModal`** (page Culture) : UI de déplacement entre espaces et de correction de date, avec blocage si l'espace cible est déjà occupé par une culture active.
- **Calendrier / export PDF** : les courbes capteurs (`SensorDayChart`) et l'export PDF résolvent désormais l'espace réellement occupé à chaque date via l'historique, au lieu de l'espace actuel de la culture — utile pour les cultures qui changent de box entre croissance et floraison.
- **Suppression d'espace bloquée (409)** si l'espace est encore utilisé par une culture ou apparaît dans l'historique d'une culture.
- **Backfill automatique** : `seed_culture_emplacements()` (backend) et migration SQLite `SCHEMA_VERSION` 1→3 (app standalone) créent rétroactivement l'affectation initiale des cultures existantes à partir de leur espace courant.

### Files modified
- `backend/app/models/all_models.py`, `backend/app/models/__init__.py` — modèle `CultureEmplacement`
- `backend/app/main.py` — `seed_culture_emplacements()` au démarrage
- `backend/app/routers/culture_helpers.py` — logique d'intervalles (`ensure_initial_emplacement`, `deplacer_culture`, `corriger_date_emplacement`, `espace_id_at`)
- `backend/app/routers/cultures.py`, `backend/app/routers/espaces.py`, `backend/app/schemas/culture.py` — nouveaux endpoints, garde de suppression, schémas
- `frontend/src/pages/Culture.tsx`, `frontend/src/components/culture/DeplacerCultureModal.tsx`, `frontend/src/components/culture/ModifierDateEmplacementModal.tsx`, `frontend/src/components/culture/CalendrierCulture.tsx`, `frontend/src/utils/cultureEmplacement.ts`, `frontend/src/api/cultures.ts` — UI et résolution d'espace par date
- `frontend/src/local/db.ts`, `frontend/src/local/schema.ts`, `frontend/src/local/handlers/cultures.ts`, `frontend/src/local/handlers/cultures-helpers.ts`, `frontend/src/local/handlers/espaces.ts` — miroir complet côté app standalone (mode hors-ligne)

### À faire
- Pas de tests backend automatisés sur `culture_helpers.py` pour cette logique d'intervalles (chevauchements, dates aux bornes) — à ajouter si on retouche cette zone.

## [2026-06-11] Normalisation des unités — coûts & déductions de stock

### Contexte
Merge de la **PR #4** (contributeur externe Boblespam) : fix du calcul des coûts LSO, réamendements et arrosages dans `suivi_sol_vivant.py` — normalisation des unités (mL/L/g/Kg) avant le ratio `prix_achat / volume_conditionnement`, et prise en compte de `volume_eau_l` pour les arrosages. Audit complet ensuite : le même bug existait ailleurs.

### Bugfixes (suite de l'audit)
- **`cultures.py` — 3 calculs de coût engrais** (`_compute_culture_cost` ~l.480, détail coût par recette dans `/compare` ~l.1053, coût d'un arrosage individuel ~l.2422) : le prix était divisé par `volume