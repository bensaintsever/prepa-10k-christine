# Préparation 10 km · Christine · Octobre Rose 2026

Objectif : **10 km en moins d'une heure** le dimanche 4 octobre 2026 (cible 59'30, repli 1 h 02).
**Résultat : 58'30, objectif atteint** (5'51/km, une minute sous la cible).
Plan sur 11 semaines, construit à partir de l'analyse de foulée (zebris) et des données Pixel Watch 4.

## Contenu

| Fichier | Rôle |
|---|---|
| `Christine_10K_Tracker.html` | Le **tracker** : 11 semaines à cocher (cases mémorisées dans le navigateur). |
| `Christine_10K_Carnet.html` | Le **carnet** : le pourquoi du plan, allures, renfo, foulée, sécurité. |
| `Christine_Hyrox_Fevrier.html` | Le **plan Hyrox Doubles Mixte** (refait le 1er octobre 2026) : 18 semaines vers le jeudi 4 février 2027. |
| `Christine_Hyrox_Tracker.html` | Le **tracker Hyrox** : même moteur que le tracker 10 km, plan Supabase `christine-hyrox`. |
| `Christine_10K_Tracker.pdf` | Tracker imprimable — **périmé depuis le recalage du 20 août**, à regénérer. |
| `Christine_10K_Carnet.pdf` | Carnet imprimable — **périmé depuis le recalage du 20 août**, à regénérer. |
| `index.html` | Page d'accueil (liens vers tracker + carnet), sert de landing GitHub Pages. |
| `sync.js` | Synchronisation Supabase du tracker (hors-ligne d'abord). |
| `sw.js` | Service worker : c'est lui qui rend la PWA réellement utilisable hors ligne. |
| `supabase/migrations/0001_sessions.sql` | Schéma de la table `sessions` + policies RLS (placeholders). |
| `supabase/policies.local.sql` | Policies avec les vraies adresses — **hors dépôt** (`.gitignore`). |
| `supabase/migrations/0005_sessions_annotations.sql` | Note, distance réalisée, date de report. |
| `tests/sync.test.js` | Tests de la réconciliation local/distant (`node tests/sync.test.js`). |
| `tests/dates.test.js` | Tests de la dérivation des dates de séance. |
| `tests/state.test.js` | Tests de la migration d'état et de la saisie (distance, report). |
| `tests/plans.test.js` | Tests de l'isolation entre plans (clés locales, plan_id, filtres realtime). |
| `data/2026-07-23_5k.tcx` | Trace du test 5 km du 23 juillet. |
| `data/zebris_bilan_2025-08-20.pdf` | Bilan podologique (analyse de pression, Posturosports). |
| `data/Google Health …/` | Export Google Health complet du 20 août 2026 (2,2 Go, hors dépôt). |

## Consulter

- En local : ouvre `index.html` dans un navigateur.
- En ligne : active **GitHub Pages** (Settings → Pages → branche `main`, dossier `/root`).
  L'URL affichera automatiquement `index.html`.

## Synchronisation entre appareils (Supabase)

Le tracker mémorise la progression dans le navigateur (`localStorage`) et la synchronise
via Supabase, pour que les cases cochées sur le téléphone de Christine remontent sur les
autres appareils. Le compte Claude et le compte Supabase sont partagés entre Benjamin et
Christine — c'est ce qui rend une base commune pertinente.

### État au 2 août 2026

| Étape | Statut |
|---|---|
| Schéma `sessions` + index + trigger + RLS écrits | fait (`0001_sessions.sql`) |
| Couche de synchro hors-ligne d'abord | fait (`sync.js`) |
| Câblage dans le tracker (pastille, panneau de connexion) | fait |
| Tests de réconciliation (5 scénarios, 10 assertions) | fait, verts |
| Migration appliquée dans Supabase | fait (table, index, trigger, RLS) |
| Policies appliquées (variante B, adresses réelles) | fait |
| Table publiée dans `supabase_realtime` (synchro en direct) | fait |
| Site URL + Redirect URL déclarées dans le dashboard | fait |
| `CONFIG` rempli dans `sync.js` | fait (URL + clé publique) |
| RLS vérifiée par appel REST réel | fait — voir ci-dessous |
| Rendu vérifié dans un vrai navigateur | fait (Chrome, panneau + pastille) |
| **Comptes créés dans Authentication → Users** | **à faire** |
| **Aller-retour authentifié entre deux appareils** | **jamais fait** |

Vérification RLS du 2 août 2026, avec la clé publique et sans authentification :
`GET /rest/v1/sessions` renvoie `[]` en HTTP 200, et `POST` est rejeté en HTTP 401
avec le code `42501` (« new row violates row-level security policy »). Autrement dit,
quelqu'un qui trouve le dépôt et récupère la clé ne peut ni lire ni écrire.
C'est bien l'authentification qui ouvre l'accès, pas la clé.

Ce qui reste non vérifié est le comportement en conditions réelles : le rendu de la
pastille et du panneau de connexion dans un navigateur, et surtout le canal Realtime —
que les événements arrivent vraiment d'un appareil à l'autre ne se constatera qu'avec
deux sessions authentifiées ouvertes en parallèle.

### Ce qu'il reste à faire

1. ~~**SQL Editor** → exécuter `supabase/migrations/0001_sessions.sql`, puis
   `supabase/policies.local.sql`~~ — fait le 2 août 2026 via le serveur MCP,
   en quatre migrations : `0001_sessions`, `0002_sessions_policies`,
   `0003_touch_updated_at_search_path`, `0004_sessions_realtime`.
   La variante A reste commentée.
2. ~~**Authentication → URL Configuration**~~ — Site URL et Redirect URL déclarées
   le 2 août 2026. Devenues sans objet depuis le passage au mot de passe :
   `signInWithPassword` ne redirige pas. Laissées en place, elles ne gênent rien.
3. ~~**Settings → API** → remplir `CONFIG` en tête de `sync.js`~~ — fait le 2 août 2026.
   Clé retenue : la `sb_publishable_…` plutôt que l'ancien JWT `anon`, toujours valide
   mais en voie de remplacement. Ces deux valeurs sont publiques par conception : elles
   sont livrées au navigateur de quiconque ouvre la page, et rendre le dépôt privé n'y
   changerait rien. Ce qui protège la table, c'est la RLS.

4. **Authentication → Users → Add user** → créer les deux comptes avec
   **« Auto Confirm User » coché**, sinon `signInWithPassword` renvoie
   « Email not confirmed ». Les adresses doivent correspondre exactement à celles
   des policies, l'allowlist compare la chaîne du JWT.

**Il ne reste ensuite que la vérification en conditions réelles** : ouvrir le tracker
dans deux navigateurs authentifiés et confirmer qu'une case cochée d'un côté apparaît
de l'autre. Tant que ce n'est pas fait, ne pas donner le lien à Christine.

### Annotations de séance

Depuis le 2 août 2026, une séance n'est plus un booléen. Christine peut y attacher
une **note**, corriger la **distance réalisée** (le prévu et le réalisé diffèrent
souvent) et **reporter la séance** à un autre jour.

- Côté base : `note`, `distance_km`, `scheduled_on`, toutes nullables
  (`0005_sessions_annotations.sql`). `null` signifie « conforme au plan ».
- Côté client : l'état est passé de `{ "3_2": 1 }` à
  `{ "3_2": { done, note, km, date } }`. Le `localStorage` existant est migré au
  chargement — sans ça une progression déjà saisie serait relue comme vide.
- **Les dates sont déduites, pas saisies.** Le plan n'écrit qu'un jour de semaine
  (`"Mar."`, `"Jeu. 23"`) : `plannedDate()` en dérive une date réelle à partir de
  `WEEK_STARTS`. Les 17 étiquettes qui portent déjà un quantième servent d'oracle
  dans `tests/dates.test.js`.
- **Une séance reportée reste dans sa carte de semaine**, avec sa nouvelle date en
  rose et le prévu rappelé en infobulle. Le tracker suit un plan ; le faire migrer
  entre semaines rendrait les totaux hebdomadaires mouvants. En revanche les lignes
  sont **triées par date effective** à l'intérieur de la carte : sans ça une séance
  décalée du mardi au samedi resterait affichée avant le jeudi.
- **L'en-tête de semaine affiche le réalisé quand il diffère du prévu** (« 10,4 / 22 km »).
  Une séance faite compte sa distance corrigée si elle en a une, sinon celle du plan ;
  une séance non faite ne compte pas. C'est l'écart au plan qui est parlant.
- **Une note écrasée par l'autre appareil est signalée.** La réconciliation reste
  « dernier écrivain gagne », mais perdre un texte rédigé sans le dire n'est pas la
  même chose que perdre une case cochée. L'avertissement ne se déclenche que sur le
  cas réellement perdant : une note locale encore en attente d'envoi que le serveur
  remplace — pas une mise à jour distante ordinaire.
- **Décocher n'efface pas les annotations**, et « Réinitialiser » non plus : ce sont
  les seuls contenus écrits à la main, les perdre via un bouton intitulé « décocher »
  serait une destruction que rien n'annonce.

Deux pièges rencontrés, à ne pas réintroduire :

- Le champ distance est un `type="text"` avec `inputmode="decimal"`, **jamais un
  `type="number"`** : un input number rejette « 7,2 » et vide le champ en silence,
  alors que c'est ce que produit un clavier français. La virgule est convertie à
  l'enregistrement, et une saisie invalide est signalée au lieu d'être escamotée.
- L'ouverture de la feuille force un reflow au lieu d'utiliser
  `requestAnimationFrame`, que le navigateur bride quand l'onglet n'est pas rendu —
  la feuille resterait alors invisible.

### Hors-ligne : le service worker

Le manifeste rendait la PWA installable, mais **rien ne la rendait utilisable sans
réseau** : sans service worker, Christine obtenait la page d'erreur du navigateur.
Le stockage local de `sync.js` ne sert à rien si la page elle-même ne se charge pas.
Corrigé le 2 août 2026 (`sw.js`).

- **Les fichiers du site passent par le réseau d'abord**, le cache ne servant que de
  filet. Un « cache d'abord » servirait une logique périmée avec un chargement de
  retard et obligerait à bumper `CACHE` à chaque correction — inacceptable pour du
  code de synchronisation. Bumper `CACHE` ne sert plus qu'à évincer d'anciennes
  entrées.
- **Le client Supabase du CDN est mis en cache** en réponse opaque, sinon le tracker
  se chargerait hors ligne sans sa couche de synchronisation.
- **L'API Supabase n'est jamais mise en cache** : rejouer une réponse ferait croire à
  une synchronisation qui n'a pas eu lieu.
- Cycle vérifié de bout en bout : hors ligne la page se charge, une séance cochée
  part en file d'attente, et elle est poussée au retour du réseau.

Le `background_color` du manifeste est passé de `#F4F1F6` à `#0F0814` : l'écran de
démarrage flashait en blanc à chaque lancement depuis l'écran d'accueil.

### Navigation mobile

Le plan complet représentait **5,2 écrans de défilement** sur un téléphone.

- **Une semaine passée et terminée se replie d'office** sur son en-tête, qui porte
  déjà le code, le focus et le cumul — un résumé suffisant. Une semaine passée mais
  incomplète reste ouverte : c'est justement ce qu'il y a à voir. La semaine en cours
  n'est jamais repliée d'office. En fin de plan, dix semaines repliées ramènent la
  page de 5,2 à **2,6 écrans**.
- L'en-tête reste cliquable pour plier ou déplier à la main, et la dérogation est
  mémorisée dans `…_ui` — **volontairement hors de Supabase** : plier une semaine est
  un choix propre à l'appareil qu'on a en main, pas une donnée d'entraînement.
- Le défilement automatique vers la semaine en cours existait déjà et fonctionne
  (`scrollIntoView` au chargement) ; c'est la hauteur du contenu qui posait problème,
  pas le positionnement.

Deux défauts d'en-tête corrigés au passage, tous deux préexistants :

- `--shell-h` déclarait 56 px quand l'en-tête en mesurait 61 — et 83 px sous 400 px,
  où « 10K CHRISTINE » passait sur deux lignes. La barre de progression collante,
  calée sur cette variable, était donc **masquée sur 27 px** : le compteur de Christine
  était amputé. La hauteur est désormais contrainte à `--shell-h` plutôt que déduite
  du contenu, pour que la variable ne puisse plus mentir.
- Les onglets sont resserrés sous 720 px : marque et navigation réclamaient 396 px
  pour 390 disponibles, « Carnet » sortait de l'écran. La cible tactile reste à 36 px.

### Volume et jalons

- **La jauge compare le réalisé au prévu *à ce stade du plan***, pas au total des
  11 semaines — sinon l'écart serait toujours énorme en début de préparation et
  n'apprendrait rien. Une séance faite compte sa distance corrigée si elle en a une.
- Un ratio unique contre une cible est **une jauge, pas un graphique**. La figure
  héro de la page reste « OBJECTIF 59'30 » : la jauge est délibérément secondaire,
  et son chiffre porte l'encre de texte, pas la couleur de marque.
- **Le prochain jalon** est la prochaine séance clé non faite : test S4, 4 × 1000 m
  de la S7, verdict de la S9, puis la course.

### Décisions prises, et pourquoi

- **Une ligne par séance**, pas un blob JSON unique. Si Christine coche une case sur son
  téléphone pendant que Benjamin en coche une autre, un blob ferait perdre l'une des deux.
  Clé composite `(plan_id, session_id)`, `session_id` au format `"3_2"` = semaine S3,
  3ᵉ séance — exactement les identifiants déjà générés par le tracker.
- **Hors-ligne d'abord.** `localStorage` reste la source d'affichage, Supabase est une
  couche par-dessus. Sans ça, une séance cochée dans un parc sans réseau serait perdue —
  et la PWA installée sur l'écran d'accueil perdrait son intérêt.
- **Réconciliation : dernier écrivain gagne, séance par séance.** Chaque mutation locale
  est horodatée (`…_meta` dans `localStorage`) et comparée à `updated_at` côté serveur.
  Une séance en file d'attente dont la mutation locale est plus récente n'est jamais
  écrasée par une valeur serveur périmée.
- **Auth obligatoire** plutôt qu'accès anonyme. Le dépôt est public, donc la clé publique
  est visible : sans auth, la table serait ouverte en écriture à qui trouve le dépôt.
- **Mot de passe plutôt que magic link.** Le magic link avait été retenu d'abord, puis
  abandonné le 2 août 2026 : le SMTP partagé de Supabase plafonne à **2 mails par heure**,
  et ce plafond n'est déverrouillable qu'en configurant un SMTP personnalisé. Dépendre
  d'un service tiers à maintenir, pour deux utilisateurs qui se connectent une fois
  chacun, coûtait plus que ça ne rapportait. `signInWithPassword` n'envoie aucun mail :
  ni quota, ni SMTP, ni lien à cliquer. Les policies n'ont pas bougé — le JWT porte
  toujours `email`, donc l'allowlist des deux adresses fonctionne à l'identique.

### Pièges à connaître

- **Le dépôt est public.** Aucune adresse mail, clé secrète ou token ne doit y entrer.
  Les policies avec les vraies adresses vivent dans `supabase/policies.local.sql`,
  exclu par `.gitignore` (`*.local.sql`). Le fichier de migration committé ne contient
  que des placeholders.
- **Ne jamais lancer `supabase db pull` ici.** Les policies appliquées contiennent
  les vraies adresses : un `db pull` les réécrirait dans `supabase/migrations/`,
  suivi par git, donc publiées. La base est la référence pour les policies ;
  `policies.local.sql` sert à les rejouer.
- **La clé `service_role` / `secret key` ne doit jamais toucher ce projet** : elle
  contourne la RLS, et tout ce qui est dans `sync.js` finit dans un dépôt public.
- **Plan gratuit : projet mis en pause après 1 semaine sans activité.** Sans effet
  pendant la prépa (3-4 séances/semaine), mais le projet s'endormira après le 4 octobre.
  Réactivation en un clic, sans perte de données.
- **Realtime tient à deux réglages qui doivent rester d'accord** : `CONFIG.realtime`
  côté client, et l'appartenance de la table à la publication `supabase_realtime`
  côté base (dernière ligne de `0001_sessions.sql`, appliquée le 2 août 2026).
  Si l'un des deux saute, le canal se souscrit sans jamais rien recevoir, en
  silence — la synchro continue de marcher, mais seulement au chargement de la
  page. Pour couper le temps réel, couper les deux :
  `alter publication supabase_realtime drop table public.sessions;`

### Outillage

Serveur MCP Supabase configuré en scope `user` dans `~/.claude.json` :
`npx -y @supabase/mcp-server-supabase@latest --project-ref=hdrjoyrpczutjihnbbui`,
avec le token personnel en variable d'environnement. Il permet d'appliquer les migrations
et d'inspecter la base directement, sans passer par le dashboard.

Tests de la logique de réconciliation — la seule partie capable de corrompre
silencieusement la progression :

```bash
node tests/sync.test.js
```

## Journal des tests

| Date | Séance | Résultat | Cadence | Notes |
|---|---|---|---|---|
| 2026-07-03 | 10 km | 65'00 (6'32/km) | 160 | Allure très régulière. FC moy. 167, dérive 162→171. |
| 2026-07-23 | 5 km (test S0) | 30'40 (6'08/km), fin à 5'48/km | 167 | FC 164. Contact 314 ms, oscillation 9,9 cm, foulée 99 cm. Déjà plus rapide que l'allure objectif. |
| 2026-08-14 | Seuil 3 × 6' (S3) | **5'42/km**, dérive −3 % | 170–172 | FC 152→163, foulée 104 cm. Le meilleur relevé du bloc — sans métronome. |
| 2026-08-16 | Sortie longue 8 km | 7'25/km | 157 | FC 138, dérive 4,3 % (contre 9,3 % le 21 juil.). |
| 2026-08-23 | 5 km (test S4) | 29'32 (5'54/km) au GPS, départ 5'25 → fin 6'07 | 170→164 | FC 161→167, quasi plafond dès le km2. Partie trop vite, n'a pas tenu l'allure. Montre : 32'45 (+3'13 non arrêtée après l'arrivée, non compté). Voir verdict ci-dessous. |
| 2026-08-27 | Seuil 2 × 10' à 6'00 (S5, faite jeudi au lieu de mardi) | 2 blocs à **5'57/km**, FC 156 sur les deux, sans dérive | 168 (identique sur les 2 blocs) | Foulée 97→95 cm. Même allure, même FC, même cadence d'un bloc à l'autre — récup « marche » à 8'52/km entre les deux. Contraste net avec le test S4 : là où le départ trop rapide avait fait dériver l'allure, ici l'effort est tenu sans à-coup sur 2 × 10 min. Plutôt rassurant pour la question 59'30 vs 1h02. |
| 2026-09-08 | 4 × 1000 m à 6'00 (S7) | … | … | Métriques à l'allure de course, jambes fraîches. |
| 2026-09-24 | 5 × 1000 m à 6'00 (S9) | … | … | Séance verdict : 5/5 = sous-1h validé. |

## Idée directrice

La cadence est le fil rouge, mais **en endurance** : au test du 23/07 elle est déjà à ~167 pas/min
à l'allure de course, donc la mécanique est presque en place à vitesse. Le levier qui reste est la
cadence en EF (160 le 3 juillet), le temps de contact au sol et la base aérobie (dérive de FC à
5,5 %) — le tout en gardant la longueur de foulée, ce qui vise 6'00/km (59'59 sur 10 km) et protège
au passage l'aponévrose plantaire et la bandelette (TFL, depuis mai 2026). Détails dans le carnet.

## Ajustements coaching (3 août 2026)

Revue du plan sous l'angle coaching. Six ajustements, appliqués au tracker (`W`), au carnet et à
l'accueil. Le fond du plan (cadence-levier, sorties longues lentes, repli 1h02, points de contrôle)
n'a pas bougé — ce sont des corrections de dosage et de séquençage.

- **Renfo rendu visible.** Le carnet listait les trois piliers anti-blessure (abducteurs de hanche
  3×/sem, excentrique de mollet Rathleff 1j/2, contrôle rotationnel de hanche 2–3×/sem), mais l'outil
  suivi au quotidien — le tracker — n'en montrait rien. Ajout d'un **panneau renfo persistant** en tête
  du tracker (`<details class="renfo">`, ouvert par défaut) et d'une **carte « Le renfo »** sur l'accueil,
  toutes deux reliées au carnet §Muscu. Choix assumé du rappel permanent plutôt que de 11 cases datées :
  le renfo est une habitude 3×/sem, pas une séance à date ; le glisser dans `W` casserait le modèle de
  dates (`dates.test.js` exige une date valide et un ordre chronologique par séance).
- **S7, semaine à risque, désamorcée.** C'était le pic running (27 km) empilé sur un Hyrox le jeudi,
  pendant la montée de cadence — le scénario n°1 de rallumage du TFL. Hyrox passé en « allégé » et
  sortie longue ramenée 13 → 11 km (semaine 27 → 25 km). La séance-clé 4×1000 est conservée.
- **Intro du seuil avancée (S2–S3).** Un 10 km sous 1 h est un effort de seuil, pas de VMA. Le
  8×400 m de la S3 (haute charge d'impact) devient **Seuil 3×6' à 6'10**, et la VMA de la S2 est
  allégée (10 → 8 × 30/30). Le seuil apparaît deux semaines plus tôt qu'avant.
- **Affûtage S9 allégé.** La sortie longue du dimanche 27 (8 km, à 7 jours de la course) descend à
  **6 km EF relâché** (semaine 26 → 24 km). Le verdict 5×1000 du jeudi est conservé.
- **Message cadence recalé** (carnet + cue du tracker) : à l'allure elle est déjà à ~167 ; le levier
  affiché est désormais la cadence en EF + le contact au sol + la base aérobie.

Ce qui n'a **pas** été touché, volontairement : le volume de pic (25 km) reste bas pour un sous-1h,
mais c'est une concession assumée au risque de blessure et au Hyrox en cross-training.

### Renfo : schémas SVG + démos vidéo

Le panneau renfo du tracker montre désormais, pour chacun des trois exercices, un **schéma SVG**
et une **démo vidéo** repliée.

- **Deux médias, deux rôles.** Le schéma est en SVG inline : il ne dépend d'aucun réseau ni fichier
  externe, donc il reste visible hors-ligne — cohérent avec l'objectif de la PWA. La vidéo, elle,
  a besoin du réseau par nature ; elle est donc dans un `<details>` **replié par défaut** et son
  `<iframe loading="lazy">` ne se charge qu'au dépli. Coût réseau au chargement de l'appli : nul.
- **Vie privée.** Les vidéos passent par `youtube-nocookie.com`, et chaque bloc porte un lien
  « Ouvrir sur YouTube ↗ » de secours si un jour l'intégration était bloquée.
- **Le service worker ne met plus en cache le tiers non-CDN.** La branche « ressources tierces »
  de `sw.js` s'appliquait à *tout* hôte externe en cache-first, réponses opaques comprises. Laissée
  telle quelle, elle aurait tenté de mettre en cache le lecteur YouTube et les segments vidéo
  (multiples hôtes, requêtes Range) — stockage gonflé, et une réponse opaque rejouée casse le
  lecteur. Elle est désormais **limitée à `cdn.jsdelivr.net`** (le client Supabase, seule ressource
  tierce figée) ; tout autre tiers est laissé au navigateur, sans cache. `CACHE` passé à `v4`.
- **Sources des démos** (choisies pour coller à l'exercice, à valider avec sa kiné) :
  abducteurs → *Elite Performance Institute* ; mollet Rathleff → *Bay Podiatry* ;
  contrôle rotationnel → *Dr. Beau Beard*.

## Recalage sur données réelles (4 août 2026)

Les ajustements du 3 août avaient été posés à l'aveugle. Lecture de la table `sessions` : la S1
n'a pas été réalisée comme prévu, et **pour une raison qui change le dosage**.

| Séance | Prévu | Réalisé | Note saisie |
|---|---|---|---|
| S1 · Jeu. EF 6 + métronome | 6 km | **4 km** | « Douleur TFL » |
| S1 · Dim. Sortie longue 8 | 8 km | **4,5 km** | « Suite douleur TFL, test » |

Soit **S1 ≈ 14,5 / 20 km** — mais le sujet n'est pas le volume manquant, c'est le **TFL rallumé
sur deux séances d'affilée**, avec une sortie longue coupée de moitié. C'est le risque flagué sur la
rampe de début (+33 % en S1), confirmé par les faits. Et ça déclenche le protocole du carnet :
« 1re fois → deux séances suivantes en EF courte et plate » — ces deux séances sont Mar. et Jeu.
de la S2.

Or la S2 faisait l'inverse (22 km, 4ᵉ séance, VMA le mardi). Recalage, TFL déclaré « calmé depuis
dimanche » :

- **S2 → semaine douce, 18 km, tout EF plat.** Mardi VMA → EF plat ; jeudi sans les accélérations ;
  dimanche « longue » → EF 5 km plat. Le vrai ajustement de volume est **à l'avant**, pas au pic.
- **S3 plafonnée à 24 km** (sortie longue 9 → 8) et seuil du mardi conditionné à l'absence de
  douleur — application de la règle « plafond ~24 km tant que le TFL n'est pas éteint ~10 jours ».
- **Abducteurs passés en quotidien** en période de TFL actif (note ajoutée au panneau renfo).
- Cap 59'30 **maintenu sous surveillance** ; réévaluation au **test S4 du 22 août**. Si récidive,
  bascule vers l'objectif repli 1h02, déjà prévu comme protocole dans le carnet.

### Retour de séance : fin du métronome en footing (5 août 2026)

La séance de cadence du mardi 4 août (S2) s'est très mal passée : cadence bloquée à 160 malgré le
métronome, allure 8'00/km, cardio sorti de la zone 2, vécu comme pénible et démoralisant.

C'est un résultat **attendu, pas un échec** — et le problème vient de la consigne, pas de Christine.
La cadence est couplée à la vitesse : à 8'00/km, 160 pas/min est normal ; viser 170 impose des pas
de ~73 cm, une foulée hachée, et la sur-concentration sur le rythme crispe et fait monter le cardio.
Ses données le disaient déjà — 167 à l'allure de course au 23 juillet.

Décision : **plus de métronome en footing.** La cadence se travaille désormais là où elle est
naturelle — lignes droites (6–8 × 20 s) et allure spécifique/seuil — et l'EF se court à la sensation
et au cardio (zone 2, quitte à ralentir ou marcher), pour construire la base aérobie, qui est le vrai
frein. Recadrage passé dans le carnet (lead, §01, §03, §05, les « 3 choses ») et le tracker (cue
cadence, libellés S2).

## Analyse de l'export montre et recalage complet (20 août 2026)

Export Google Health complet déposé dans `data/` — 3 380 fichiers, 21 courses GPS depuis le
21 juillet. C'est le premier recalage fait sur des données de séance réelles plutôt que sur
la saisie du tracker. Trois constats ont changé le plan.

**La thèse du 5 août est validée par les faits.** Le 14 août, séance de seuil de la S3 faite
le vendredi : trois blocs de six minutes à **5'42/km**, cadence **170-172 spontanée**, foulée
104 cm, FC de 152 à 163, dérive **négative**. Plus rapide que l'allure objectif, sans
métronome. La cadence n'est plus un chantier : elle vient avec la vitesse, comme annoncé.

**Mais la base aérobie ne progresse pas.** L'allure EF à FC constante est plate du 21 juillet
au 18 août (7'20 à 7'35/km pour FC 132-138), la FC de repos est passée de 53 à 58, le VO2max
n'a gagné que 0,6. Le plan avait identifié le bon facteur limitant et construit un dosage qui
ne le traitait pas — 58 minutes de seuil sur onze semaines, soit cinq par semaine, et aucune
surcharge progressive après la mi-août.

**Deux indicateurs sont retirés.** Le contact au sol et l'oscillation verticale ne varient pas :
sur la séance du 14 août, qui va de 7'40 à 5'20/km, la montre renvoie 311-315 ms (σ = 9,6 ms)
et 9,8-10,0 cm (σ = 0,3 cm). Un vrai temps de contact varierait de 40 à 50 ms entre ces
allures. Le capteur ne discrimine pas — les suivre, c'était suivre du bruit. Cadence
(σ = 12,9) et longueur de foulée (σ = 14,4) restent exploitables.

Correction de comptage au passage : la S1 vaut **10,0 km réels** au GPS, pas 14,5. Le mardi
coché sans distance ne valait pas 6 km mais 1,5. Le trou était deux fois plus profond
qu'estimé le 4 août.

### Le plan S4→S10, recalé

| | Avant | Après |
|---|---|---|
| Volume S4→S10 | 137 km | 160 km |
| Vrai seuil | 40 min | 64 min |
| Rampes > +20 % | 3 (dont +67 %) | 1 |
| Jours de course / sem. | 3,3 | 4,0 |

- **La S6 est la correction structurelle.** Elle passe de 15 à 25 km : un déplacement ne
  justifie pas de décrocher, trois sorties de 35 à 60 min se font partout. C'est ce qui fait
  tomber la rampe S6→S7 de **+67 % à +12 %** — la rampe qui reproduisait à l'identique le
  scénario ayant rallumé le TFL fin juillet (+33 %).
- **Prescrire en minutes, plus en kilomètres.** À 7'40/km, « EF 4 km » vaut 31 minutes, sous
  la dose utile. Quatre séances du plan étaient dans ce cas.
- **La longue finit à l'allure** — 15 min à 6'00 en S7, 20 min en S9. C'était la séance
  absente : la seule qui pose la vraie question du 10 km, tenir l'allure sur des jambes
  fatiguées.
- **Le « verdict » 5 × 1000 disparaît en tant que test**, remplacé par 4 × 1200 à 5'57. La
  charge reste, l'enjeu part : un test all-out à dix jours de la course coûte trois à cinq
  jours et ne change rien à ce qu'on ferait ensuite.
- **Le Hyrox Doubles du 19 septembre est conservé** et devient la séance d'allure de la S8.
  Il ne représente que 4 km de course (8 × 500 m) avec les stations partagées, Benjamin
  prenant le début et la fin de chacune — pas une compétition à cinq jours de récupération.

Règle de décision posée pour le test du 22 août (Riegel, exposant 1,06) : **5 km ≤ 28'30**
→ cap 59'30 maintenu ; **28'30–29'45** → viser 1h00, repli assumé ; **> 30'00** → bascule
1h02 et allures spécifiques recalées à 6'12.

### Le renfo entre dans le plan

Elle fait trois séances par semaine — **jambes**, **renfo running**, **bras** — et le plan
n'en voyait aucune. Le contenu était bon ; ce qui manquait, c'est que rien ne garantissait
qu'elles tombent au bon endroit.

**Revirement assumé sur une décision du 3 août.** Il avait été écrit que le renfo n'entrerait
pas dans `W` parce que « c'est une habitude 3×/sem, pas une séance à date ». C'est faux depuis
qu'on sait qu'il s'agit de trois séances distinctes à jour fixe. Elles sont donc dans `W`,
avec une distance vide — le modèle le supportait déjà, les entrées Hyrox fonctionnent ainsi.

- **Jambes le mardi après-midi.** Elle court vers 5 h et soulève vers 15 h : dix heures
  d'écart, la fenêtre qui annule l'interférence force/endurance. Empiler le dur au même jour
  laisse les autres réellement faciles. Jambes le lundi et seuil le mardi ferait l'inverse.
- **Renfo running le mercredi.** Faible charge — c'est la prévention (abducteurs, Rathleff,
  contrôle rotationnel), elle sert de récupération active le lendemain des jambes.
- **Bras le samedi**, avancée au lundi en S8 et S10 (week-end pris par le Doubles puis par la
  course). Ne charge pas les jambes, donc ne coûte rien à la longue du dimanche, et tombe
  48 h après le WOD Hyrox du jeudi qui charge déjà le haut du corps. **Jamais supprimée** :
  c'est la séance la moins chère du plan. Elle figure dans les sept semaines.
- Séance jambes à garder **lourde et courte** (3 à 6 répétitions) : c'est ce format qui
  achète l'économie de course, seul levier de performance quand le kilométrage est plafonné.
  Dernière séance lourde le 22 septembre (J−12), puis activation légère.

### Contraintes techniques rencontrées

- **Les totaux de semaine doivent être des entiers.** `card.dataset.planned` est relu par
  `Number()` : « 24,5 » donne `NaN`, et la jauge tombe à zéro sans rien signaler. Les
  distances de séance acceptent les décimales (`fmtKm` les rend « 7,5 km »), pas l'en-tête.
- **Les index de séance ne doivent pas bouger rétroactivement.** `session_id` vaut
  `"semaine_index"` : réordonner une semaine déjà cochée ferait pointer les enregistrements
  Supabase sur d'autres séances. La S4 garde donc ses trois lignes dans le même ordre, seuls
  les libellés changent, et le renfo n'entre qu'à partir de la S5.
- Conséquence à connaître : **`4_1` est coché alors que c'est `4_0` qui a été fait**
  (les 5 km du mardi 18). Une case à décocher, une à cocher.
- `CACHE` passé à `v5` pour la nouvelle page.

## L'objectif d'après : Hyrox Doubles, 7 février 2027

> **Remplacé le 1er octobre 2026** par le plan décrit dans « Bloc Hyrox Doubles Mixte » plus bas. Section conservée pour l'historique.

Nouveau document, `Christine_Hyrox_Fevrier.html` — **18 semaines** entre le 10 km et
l'épreuve (fenêtre annoncée 3–7 février, calage sur le dimanche 7).

**Le bloc ne traite que la course, et c'est une conséquence de la répartition.** En Doubles
les 8 km se courent ensemble : l'allure de l'équipe est celle de Christine, et Benjamin ne
peut pas la compenser — il attend. Il convertit donc sa marge en charge de station, en
prenant le début et la fin de chacune. Résultat : sur les stations une partie est absorbable,
sur les kilomètres rien ne l'est. Le run est le seul poste où chaque seconde gagnée est une
seconde d'équipe, multipliée par huit.

- **La VMA devient le levier**, ce qu'elle n'était pas pour le 10 km : un effort d'une heure
  à intensité constante se joue au seuil, huit relances au-dessus du seuil se jouent au
  plafond. VO2max à 37,5, c'est bas.
- **Deux chantiers séparés jusqu'en janvier.** VMA à jambes fraîches d'un côté, course sous
  fatigue de l'autre. Les fusionner trop tôt donne des séances où l'on ne fait ni l'un ni
  l'autre : arrivée cramée à l'intervalle, elle court à 90 % en croyant faire de la VMA.
- **Volume de pointe à 36 km**, contre 28 au pic du 10 km. Les trois rebonds au-dessus de
  +20 % sortent tous d'une décharge et restent sous le pic précédent — l'inverse du +67 %
  critiqué ci-dessus.
- **Le kilomètre haché est la séance reine** : 8 × 1 km avec récupération courte. C'est la
  demande exacte de l'épreuve, et elle ne demande aucun matériel — utile, puisque le matos
  Hyrox n'est disponible qu'aux séances du coach.
- **Indicateur de référence : l'écart entre le run 1 et le run 8**, cible ≤ 30 s/km. Le
  Doubles du 19 septembre en donne la ligne de base.
- Deux dépendances externes à traiter en octobre : le **demi-Cooper** de mi-octobre pour
  mesurer la VMA (sans lui les allures ne sont que des ordres de grandeur), et la
  **réservation de la simulation complète du 17 janvier**, qui exige les huit stations.

## Test S4 : un verdict à la limite, et faussé par le départ (23 août 2026)

Le test 5 km prévu le 22 août a été fait le 23, avec les données Pixel Watch du jour
(GPS, allure en direct, FC, cadence, foulée).

**Deux chronos, pas un seul.** La montre affiche 32'45, mais le GPS montre l'arrivée au
5ᵉ km à 29'32 : les 3'13 restantes sont immobiles (0 m parcouru), la montre n'a pas été
arrêtée tout de suite après la ligne. Le chrono qui compte est **29'32 (5'54/km)**.

**Le vrai problème n'est pas le chrono, c'est le pacing.** Les splits :

| km | Temps | Allure | FC moy. | Cadence |
|---|---|---|---|---|
| 1 | 5'25 | 5'25/km | 161 | 170 |
| 2 | 5'53 | 5'53/km | 166 | 166 |
| 3 | 5'55 | 5'55/km | 167 | 165 |
| 4 | 6'12 | 6'12/km | 166 | 163 |
| 5 | 6'07 | 6'07/km | 164 | 164 |

Départ à 5'25 — 35 s/km sous l'allure visée (6'00) — puis dérive continue jusqu'à 6'12
au 4ᵉ km. La FC, elle, grimpe dès le premier kilomètre et plafonne autour de 165-167
(zone Max.) du 2ᵉ km à la fin : l'effort est quasi maximal sur quatre kilomètres, pas
un effort maîtrisé à allure cible. C'est un test 5 km lancé comme un 800 m.

**Verdict Riegel, avec la réserve qui va avec.** 29'32 → 10 km projeté ≈ **61'34**,
pile à la charnière des deux brackets de la règle du 20 août (28'30–29'45 → viser
1h00 ; > 29'45 → bascule 1h02) — à 11 secondes de la limite haute. Sur un effort aussi
mal réparti, Riegel est optimiste : une allure tenue du 1er au dernier km, à FC
équivalente, aurait probablement rendu un chrono plus rapide que 29'32. Le nombre brut
sous-estime donc plutôt sa forme réelle, mais l'exécution ne permet pas de trancher
59'30 avec confiance.

**Proposition : repli 1h02 assumé pour l'instant, sans black-out de 59'30.** Les allures
spécifiques basculent à 6'12/km comme prévu par la règle du 20 août, mais le sujet
n'est pas clos — un retest à allure maîtrisée (montre chronométrée dès le 1er mètre,
consigne stricte de ne pas descendre sous 5'55 au 1er km) donnerait un chiffre fiable.
Décision à confirmer avant de répercuter le repli dans le tracker et le carnet.

## À faire ensuite

- [x] Reformuler la cible « cadence » — fait, puis **corrigé le 5 août** : fin du métronome en
      footing après une séance ratée (voir « Retour de séance » ci-dessus).
- [x] Analyser l'export montre et recaler le plan — fait le 20 août (voir ci-dessus).
- [x] Rebâtir le volume maintenant que le TFL est calme depuis 15 jours — fait, S4→S10 recalé.
- [ ] **Décocher `4_1`, cocher `4_0`** dans le tracker : le renumérotage de la S4 a décalé
      la case de la séance du mardi 18.
- [x] Test S4 → fait le 23 août, journal mis à jour (voir « Test S4 » ci-dessus). Verdict à
      la limite (10 km projeté ≈ 61'34), faussé par un départ trop rapide.
- [ ] **Décider du repli** : valider le passage à 1h02/6'12 proposé ci-dessus, ou attendre un
      retest à allure maîtrisée avant de le répercuter dans le tracker et le carnet.
- [ ] Doubles du 19 septembre → relever les **splits de course** et le ressenti station par
      station. C'est la ligne de base du bloc Février, plus utile que le chrono final.
- [ ] Octobre : caler le **demi-Cooper** et **réserver la simulation du 17 janvier**.
- [ ] Finir la mise en route Supabase : migration + policies + `CONFIG` + Redirect URL
      (voir « Synchronisation entre appareils »), puis vérifier un aller-retour réel
      entre deux appareils avant de donner le lien à Christine.

## Bloc Hyrox Doubles Mixte (1er octobre 2026)

Le plan du 20 août est remplacé. Épreuve : **Doubles Mixte, Lucis Hyrox Toulouse, MEETT**,
calée sur le **jeudi 4 février 2027** (date confirmée le 13 novembre 2026 ; le plan visait
d'abord le samedi 6, l'affûtage a été avancé de deux jours).

**Ce qui change par rapport au 20 août**
- **Maroc du 2 au 15 novembre** : deux semaines en pointillé (options sans date), reprise à
  environ 65 % du volume d'avant le départ.
- **Règle des journées doubles** : un jour avec muscu et course, la course est un EF court.
  La qualité passe donc le mercredi, seule ; muscu jambes le lundi, Hyrox le jeudi.
- **Volume de pointe 27,5 km** (au lieu de 36), jamais plus de +20 % d'une semaine à l'autre.
- **Doubles Mixte = charges hommes** à toutes les stations, wall ball 6 kg à 3 m compris.
  Benjamin prend l'essentiel des sleds, du farmers et des fentes ; wall balls 6 kg ajoutés
  à la séance jambes à partir de décembre (la salle de Christine en a une).
- Repères : test VMA demi-Cooper mer. 14 oct. et mar. 5 janv. (reporté après la chute à vélo du 7 déc.), simulation complète jeu. 14 janv.

**Semaine type à partir du 4 janvier 2027** (décidée le 29 décembre) : bras lundi, qualité mardi,
repos mercredi, Hyrox jeudi, jambes vendredi, EF samedi, longue dimanche. Plus de journée double.

**Ajouts du 4 octobre 2026**
- **Séance bras spécifique Hyrox le mardi** (jour sans course) : base 3 × 10-12 en octobre,
  force 4 × 6-8 en novembre-décembre, circuit SkiErg / rowing / pompes / farmer en janvier,
  dernière séance le mardi 26 janvier.
- **Retour du Maroc le mercredi 11 novembre** : reprise dès le jeudi 12 (Hyrox léger, EF samedi,
  longue 45′ dimanche), S6 à 10 km.
- Le tracker passe à 118 séances. Les index de séance ont bougé (lignes bras ajoutées le mardi)
  avant le début du plan, donc sans enregistrement à corriger.

**Multi-plan dans `sync.js`**
- Une page déclare son plan avant `sync.js` :
  `window.TRACKER_PLAN = { planId: 'christine-hyrox', storagePrefix: 'trackerHyrox_christine' };`
- Sans déclaration (tracker 10 km), plan `christine-10k` et clés historiques
  `tracker10k_christine_meta` / `_outbox` : rien ne bouge pour le 10 km.
- Déclaration invalide : repli complet sur le plan 10 km avec un `console.warn`, jamais un
  plan neuf sur les clés du 10 km (les files d'attente se mélangeraient).
- Lecture initiale et canal realtime filtrés par `plan_id` ; un événement d'un autre plan est
  ignoré. **Aucune migration SQL** : la table et les policies gèrent déjà plusieurs plan_id.
- Même origine, donc une seule connexion Supabase pour les deux trackers.

**Navigation** : 5 onglets (Accueil · Hyrox · Plan Hyrox · 10 km · Carnet), libellé court
« Plan » sous 720 px, marque masquée sous 600 px. Les règles de l'en-tête sont **recopiées**
dans `Christine_Hyrox_Fevrier.html` (qui ne charge pas `style.css` pour éviter les collisions) :
toute modification de la nav se fait aux deux endroits. `CACHE` passé à `v6`.

**À faire**
- [ ] Vérifier un aller-retour réel sur `christine-hyrox` (cocher sur un appareil, voir sur l'autre).
- [ ] Recaler le seuil sur le résultat du 10 km, puis les allures VMA après le test du 14 octobre.
- [ ] Caler l'affûtage dès que le créneau du Doubles Mixte est connu.
- [ ] Réserver la simulation complète du jeudi 14 janvier (huit stations).

