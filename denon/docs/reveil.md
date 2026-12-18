# Le réveil Denon — conception

Deuxième partie du plugin `denon` (unisson#343). Le premier lot, le
multiplexeur, tient la connexion telnet unique (`backend/lien.py`). Le réveil
s'appuie sur ce lien et sur le cœur 0.5 (spec 023, US1) : `ctx.flux_lecteur`,
`ctx.tirer_pistes`, `ctx.pistes_playlist`, `ctx.marquer_jouee`,
`ctx.adresse_reseau`. Contrat : `specs/023-flux-lecteurs-reseau/contracts/facade-plugin.md`
dans le dépôt du cœur.

## Décisions de l'opérateur (2026-11-01)

- **Volume** : une montée douce, d'un volume de départ vers un volume cible,
  sur une durée. Les trois se règlent par alarme.
- **Fin** : un mode par alarme. Après une durée (puis veille de l'ampli),
  après un nombre de pistes (puis veille), ou sans limite (le tirage se
  relance jusqu'à ce que quelqu'un arrête).
- **Ampli occupé** (allumé sur la TV, un jeu) : l'alarme **prend la main**.
- **Ce qui se joue** : une playlist (dans l'ordre ou mélangée), ou un tirage
  dans les contextes de l'aléatoire du player (bibliothèque avec filtres
  genre, format, favoris ; un artiste ; un album). Décidé dans la spec 023.

## Une alarme

Table `plugin_denon.alarmes` (migration du plugin, dans son schéma) :

| Colonne | Type | Rôle |
|---|---|---|
| `id` | int | |
| `nom` | str | « Semaine », « Week-end » |
| `active` | bool | |
| `heure` | str `HH:MM` | heure locale (réglage `fuseau`) |
| `jours` | int | masque : lundi = 1, mardi = 2, … dimanche = 64 ; 0 = une seule fois |
| `contexte` | str | `playlist`, `bibliotheque`, `artiste`, `album` |
| `contexte_id` | int ou null | playlist : un id ≥ 1, ou -1 « Albums favoris » / -2 « Pistes favorites » (dynamiques, cœur 0.7, 0.4.1) |
| `melange` | bool | playlist seulement : ordre ou mélange |
| `genre_id`, `format`, `favoris` | | filtres, contexte `bibliotheque` seulement |
| `volume_depart_db`, `volume_cible_db` | float (`DOUBLE PRECISION`) | -80 à 18 |
| `montee_s` | int | 0 à 3600 (1 h au plus) ; 0 = volume cible d'emblée |
| `fin_mode` | str | `duree`, `pistes`, `sans_limite` |
| `fin_valeur` | int ou null | minutes, ou nombre de pistes |
| `derniere_echeance` | str ISO | l'occurrence traitée en dernier (partie ou manquée) : empêche un double déclenchement (ajout du lot 3) |
| `derniere_execution` | str ISO | le départ réel ; moins l'échéance, le retard |
| `dernier_resultat` | str | code (`joue`, `ampli_injoignable`, `adresse_reseau_non_reglee`…) |
| `test` | bool | alarme du testeur de fuseau, supprimée après son passage (ajout du lot 3) |
| `cree_le`, `modifie_le` | str ISO | |
| `arme_le` | str ISO | créée, ou modifiée dans son heure, ses jours ou son activation : seule compte une occurrence qui le suit (ajout du lot 3) |

Une alarme à `jours = 0` se désactive après son passage.

Réglages ajoutés au plugin : `fuseau` (défaut `Europe/Paris`),
`hote_upnp` (vide : l'hôte telnet, port 8080) et `delai_reveil_s` (vide :
celui du pilote).

## Le déclenchement

Une tâche de fond calcule la prochaine occurrence de toutes les alarmes
actives, dans le fuseau réglé, et **dort jusqu'à elle** (30 s au plus, et
réveillée tout de suite par toute écriture d'alarme). Une alarme part si son
occurrence est passée et que `derniere_execution` est antérieure. La
précision visée est d'environ une seconde, pour que le testeur de 5 s ait un
sens. L'heure `HH:MM:SS` est acceptée (secondes à 0 par défaut).
**Rattrapage** : si unisson redémarre jusqu'à 10 minutes après l'heure,
l'alarme part en retard ; au-delà, elle est notée `manquee`, et elle ne part
pas.

## La séance

Une seule séance à la fois. Une alarme qui part pendant une séance la
remplace.

1. **Allumer** : `ZMON` par le lien (la zone principale seule, 0.4.2 :
   `PWON` réveillait aussi les zones 2 et 3, et `PWSTANDBY` coupait une
   zone 2 qui jouait), puis le volume de départ (`MV`), puis la
   source réseau du pilote (`SINET` sur l'AVR-X4000). On prend la main
   quelle que soit la source. Après le délai de sortie de veille, la source
   n'est renvoyée que si l'ampli ne l'a pas confirmée, suivie de
   `attente_source_s` (5 s) : un `SINET` collé à `Play` coupe la lecture.
2. **Attendre que l'ampli soit prêt** : `GetTransportInfo` répond déjà en
   veille, il ne prouve donc rien. On attend le délai de sortie de veille
   mesuré en R0 (pilote : `delai_reveil_s`), puis on réessaie `Play` jusqu'à
   `PLAYING`, 3 essais au plus.
3. **Les pistes** : `pistes_playlist` (mélangée si demandé) ou
   `tirer_pistes(n=…)`. En mode `pistes`, on en prend `fin_valeur` ; sinon un
   lot de 50, relancé quand il s'épuise en `sans_limite`.
4. **Les formats** : `GetProtocolInfo` du lecteur, une fois par séance, et le
   plafond du pilote (`Plafond`, mesuré en R0).
5. **Jouer** : `flux_lecteur(piste)` → `SetAVTransportURI` avec le DIDL-Lite
   (titre, artiste, album, pochette, `protocol_info`) → `Play` →
   `marquer_jouee`. La suivante est mise en attente par
   `SetNextAVTransportURI`.
6. **Suivre** (toutes les 2 s, `GetPositionInfo` et `GetTransportInfo`) :
   quand `TrackURI` passe à la suivante, `marquer_jouee` puis on met en
   attente celle d'après. Une piste dont le flux est impossible
   (`FluxImpossible`) est sautée et journalisée.
7. **Monter le volume** : de `volume_depart_db` à `volume_cible_db` sur
   `montee_s`, par pas de 0,5 dB envoyés par le lien. **La montée s'arrête
   si quelqu'un touche au volume** : l'état poussé par l'ampli diffère alors
   du dernier pas envoyé.
8. **Finir** :
   - `duree` : à l'échéance, `Stop` puis `ZMOFF` ;
   - `pistes` : après la dernière, `ZMOFF` ;
   - `sans_limite` : jamais tout seul.

   **Quelqu'un reprend la main** pendant la séance (autre source, `Pause`
   venue d'ailleurs, mise en veille, zone principale éteinte, sourdine) :
   la séance s'arrête, sans mise en veille. Un `Stop` en milieu de piste que rien d'autre n'explique est
   **relancé** (voir plus bas) avant d'être pris pour un geste.

Chaque étape est journalisée (`unisson.plugin.denon`), et le résultat va
dans `dernier_resultat`. Pendant la séance, le journal porte aussi l'état
UPnP lu à chaque suivi (toutes les `suivi_s`), quand il change
(`lecteur : (début) → PLAYING`, `lecteur : PLAYING → STOPPED (RelTime …)` ;
un aller-retour plus court qu'un suivi n'y laisse pas de trace), les
trames d'alimentation, de zone, de source et de sourdine que l'ampli
annonce (`ampli : SINET`), et le détail de chaque `STOPPED` jugé (temps
joué, durée, `RelTime` le plus haut, `CurrentTransportStatus`, état du
lien telnet, source, alimentation, zone, sourdine, volume).

### L'ampli qui lâche seul (0.4.4, 2026-11-04)

Réveil de 8 h 45 : `PLAYING`, `RelTime` qui avance, ampli sur `NET`, puis
l'ampli ferme lui-même le flux (6,7 Mo lus sur 15) à 38 s d'une piste de
2 min 18 et passe `STOPPED`. Aucune commande partie d'unisson, aucun autre
client. La séance l'avait pris pour un `Stop` d'ailleurs et s'était
retirée : l'ampli allumé, sans musique. L'essai lancé dix minutes après a
joué normalement.

Un réveil ne doit pas tomber sur un hoquet de l'ampli. Un `STOPPED` en
milieu de piste, notre URI en place, sans pause, sans autre source, sans
veille, sans zone éteinte et sans sourdine, lance donc la suivante
(`SetAVTransportURI` + `Play`, sans passer en repli) — la même si c'était
la dernière —, `relances_max` (2) fois de suite ; au troisième, c'est
quelqu'un qui insiste, et la séance se retire. Une piste allée au bout
remet le compte à zéro : trois hoquets espacés d'une longue séance sont
trois relances. Le nombre de relances est dans la vue de la séance.

Les règles qui bornent la relance (revue de la 0.4.4) :

- **Un geste par telnet est retenu**, pas lu dans un instantané : une
  `PWSTANDBY`, un `ZMOFF`, une autre source ou un `MUON` vus pendant la
  lecture arrêtent la séance, même si une autre trame les a recouverts. Le
  geste est relu après la seconde d'attente (`attente_relance_s`) et après
  le lancement : vu juste après une relance, la séance envoie `Stop` avant
  de se retirer.
- **Lien telnet coupé** : pas de relance, un geste serait invisible.
- **Un `STOPPED` juste après une relance** est un `Stop` de plus, jamais
  une lecture refusée : sinon un `Stop` rapide relancerait encore.
- **Une relance qui ne démarre rien** finit en `lecture_impossible`
  (`Stop` puis `ZMOFF`), pas en reprise de la main.
- **Au repli comme à la relance**, `refus_max` (3) pistes refusées de suite
  donnent `lecture_impossible` : un lecteur qui refuse tout faisait
  recharger des lots sans fin. Avant chaque essai, un geste ou l'heure de
  fin (`duree`) arrêtent tout.
- En `pistes`, la piste coupée compte dans `fin_valeur`.

**Un `Stop` à la télécommande ou depuis une appli est donc relancé deux
fois** : rien ne le distingue, aujourd'hui, de l'ampli qui lâche. Pour
couper un réveil : « Arrêter » dans unisson, la veille, une autre source,
la sourdine ou la pause à la télécommande, qui restent des reprises
immédiates. Le jour où le journal aura montré ce que l'ampli renvoie en
lâchant (`CurrentTransportStatus`), on pourra ne relancer que sur
`ERROR_OCCURRED`.

### L'ampli qui annonce Media Server (0.6.1, 2026-12-18, #29)

Depuis le 30 novembre, tous les réveils se retiraient au bout de deux
secondes : `SINET` à l'allumage, puis, au moment où la piste est poussée en
DLNA, l'ampli annonce `SISERVER` de lui-même. L'ampli téléchargeait bien le
flux, mais la séance lisait `SERVER` comme « autre source » et se retirait
avant la montée du volume : la piste jouait à −54,5 dB, inaudible, puis
l'ampli restait sur Media Server vide (« empty »). Jusqu'au 24 novembre, il
restait sur `NET` pendant la lecture. Le 25, il annonce `SISERVER` pour la
première fois, en pleine séance, juste après un `SetAVTransportURI` de
repli.

`SERVER` est la sous-source réseau où joue le lecteur DLNA de l'AVR-X4000 :
le pilote la compte comme source réseau (`alias_source_reseau`). La radio
(`IRADIO`), les favoris et les autres entrées restent des reprises de la
main.

Limite assumée : choisir Media Server à la télécommande pendant un réveil
n'est plus vu comme une reprise, rien ne le distingue de l'annonce que
l'ampli fait seul. Si le lecteur passe alors `STOPPED`, la séance relance
(`relances_max`) avant de se retirer.

### Ce que le lot 4 a tranché là où la conception était muette

- **Préparer avant d'allumer** : l'adresse réseau, le lien telnet, les
  formats, les pistes et le flux de la première se vérifient avant `ZMON`.
  Une alarme qui ne peut pas jouer ne réveille pas l'ampli (ni la maison).
- **Volume et source renvoyés** après `delai_reveil_s` : un `MV` ou un `SI`
  envoyé pendant la sortie de veille a pu se perdre (à vérifier en R0).
- **Une alarme qui ne peut pas partir ne remplace pas** la séance en cours :
  la musique qui joue continue.
- **`duree` recharge aussi** des lots de 50 : une heure de musique dépasse
  souvent 50 pistes courtes, pas seulement en `sans_limite`.
- **Fin de piste ou `Stop` d'ailleurs** : on compare le temps joué (recalé
  sur chaque `RelTime`) à la durée, avec une marge de 1,5 × le suivi + 1 s
  (4 s). Un `Stop` dans les 4 dernières secondes passe pour une fin de
  piste ; une durée inconnue aussi.
- **Reprise de la main** élargie : un autre média dans `TrackURI`, et une
  mise en veille (`PWSTANDBY` poussé), arrêtent aussi la séance.
- **`arreter`** envoie `Stop` (la musique s'arrête), jamais `ZMOFF`.
- **Le résultat** : la séance l'écrit elle-même à la fin ; l'accroche de
  l'ordonnanceur rend None pour ne pas écraser un résultat déjà écrit, et
  le résumé d'une alarme de test le reprend (`resultat_tardif`).
- **Réglage `delai_reveil_s`** (vide : le pilote) : la mesure de R0 se pose
  sans nouvelle version.

### Après relecture (PR #11)

- **Fin anormale après `ZMON`** (`lecture_impossible`, `erreur:*`) : `Stop`
  si une piste a été posée, puis `ZMOFF`. Une reprise de la main, elle,
  ne met jamais en veille.
- **`duree` sans UPnP** : la séance sonde encore ; à l'échéance, `ZMOFF`
  part par telnet si le lien répond (résultat `ampli_injoignable`). En
  `pistes`, UPnP perdu finit comme une fin normale : `ZMOFF` par telnet
  si le lien répond (résultat `ampli_injoignable`). En `sans_limite`, UPnP
  perdu finit la séance **sans** veille : ce mode ne met jamais l'ampli en
  veille de lui-même.
- **Après un changement d'URI**, un `STOPPED` est ignoré pendant
  `attente_play_s` (4 s) : l'ampli passe par là en changeant de piste. Au
  repli, une piste qui ne démarre pas (3 essais de `Play`) est sautée
  (`lecture_refusee`).
- **Durée inconnue** : un `STOPPED` alors que `RelTime` avançait encore au
  suivi précédent est un `Stop` venu d'ailleurs ; sinon, une fin de piste.
- **`arreter`** envoie `Stop` dès qu'un `SetAVTransportURI` est parti, même
  pendant l'attente de `PLAYING`.
- **Désactivation ou arrêt d'unisson en pleine séance** (décision de
  l'opérateur, 2026-11-01) : `Stop` UPnP, puis `ZMOFF` par le lien s'il
  est encore connecté, avant de fermer le lecteur et le lien. Pour que la
  séance s'arrête avant que le lien ne meure, le lien tourne en tâche fille
  de la séance (`Seances.tourner(lien.tourner)`). Au **redémarrage**
  d'unisson aussi : depuis le correctif #1068 (présent dans le cœur 0.6 que
  le plugin demande), `arreter_tout` attend les tâches des plugins
  **10 s en tout**. Le pire cas de l'arrêt de la séance tient donc sous
  8 s (lot 5) : `Stop` 1,5 s au plus, veille 2 s au plus, dans un budget de
  6 s qui couvre aussi les écritures en vol, puis 0,5 s pour le lien et
  0,5 s pour le client HTTP, soit 7 s. Ce qui dépasse est abandonné et
  journalisé ; un test borne la durée avec un lecteur muet et un lien
  bouché.
- **Le lien qui meurt** (une panne, pas une désactivation) coupe la séance
  avec le motif `lien_mort` : `Stop` seul, puis le plugin passe en panne.
- **Le ménage de fin** (montée, `Stop`, veille) tourne sous bouclier : une
  seconde annulation (« Arrêter » puis désactiver) ne l'interrompt pas, et
  l'état et le résultat de la séance sont posés quand même.
- **La montée** s'arrête sur une règle de monotonie : les échos de nos pas
  arrivent dans l'ordre ; un volume qui n'est pas l'un de nos pas, ou qui
  redescend sous le plus haut écho vu, est un geste étranger (une baisse
  d'un cran compte, un écho manquant ne gêne pas). Les volumes poussés sont
  relevés un par un par un écouteur du lien, pas lus en instantané.
- **Le résultat** s'écrit sous `asyncio.shield` : une annulation tardive ne
  l'empêche pas. Une désactivation pendant un remplacement ne lance pas la
  séance suivante.

### Suites

- ~~Le cœur doit attendre les tâches des plugins à l'arrêt~~ : fait par
  #1068 (10 s en tout), et la séance tient dans ce délai (lot 5).
- **La suite des `MV` reçus** est relevée par un écouteur du lien
  (`Lien.ecouter`) pendant la montée, plutôt qu'un instantané de
  `etat["volume"]` : une baisse d'un cran recouverte par l'écho du pas
  suivant se voyait mal. Reste à faire : un relevé partagé des trames (pour
  le diagnostic, et pour toute la séance), si un autre besoin s'en sert.

## Le testeur de fuseau (demande de l'opérateur)

« Tester dans 5 s » et « Tester dans 10 s » : le serveur prend l'heure
actuelle **dans le fuseau réglé**, y ajoute 5 ou 10 s, et crée une alarme
unique (`jours = 0`, nom « Test 07:42:15 ») avec les réglages de son choix
(par défaut : la première alarme, sinon un tirage de la bibliothèque, volume
bas, fin après 1 piste). Elle passe par le **vrai ordonnanceur**, pas par
`essayer`. Si elle part à l'heure, le fuseau et l'horloge sont bons. La
réponse et le diagnostic montrent côte à côte :

- l'heure du serveur dans le fuseau réglé, avec son décalage (`+01:00`) ;
- l'heure UTC du serveur ;
- l'heure du navigateur, et l'écart avec celle du serveur. Au-delà de 1 min,
  un avertissement : « l'horloge ou le fuseau du serveur ne correspond pas ».

Le résultat (parti à l'heure prévue, avec quel retard) s'affiche sur la
ligne de l'alarme de test, qui se supprime toute seule après son passage.

## Les routes (sous `/api/plugins/denon/`, protégées par la garde « même origine »)

Depuis le lot 5 (cœur 0.6, unisson#1070, décision de l'opérateur) : la
garde `meme_origine` du cœur, posée sur le routeur du réveil, et non plus
le jeton. L'admin, qui sert la page, n'envoie pas d'`Authorization` : un
jeton réglé pour Hublot lui fermait ces routes (401). Une écriture venue
d'une page d'un autre site, ou d'un hôte qu'unisson ne sert pas, reçoit
403. Le jeton reste celui de l'API de denon-api (`/healthz`, `/api/*`), y
compris sur l'écoute à part.

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/reveil/alarmes` | liste, avec la prochaine occurrence |
| POST | `/reveil/alarmes` | créer (validation : heure, jours, volumes, fin, contexte existant) |
| PUT | `/reveil/alarmes/{id}` | modifier |
| DELETE | `/reveil/alarmes/{id}` | supprimer |
| POST | `/reveil/alarmes/{id}/essayer` | lancer la séance maintenant |
| POST | `/reveil/tester` | `{dans_s: 5 \| 10, alarme_id?}` : crée l'alarme de test, rend les heures serveur, UTC et l'échéance |
| GET | `/reveil/tester/{id}` | le résultat d'une alarme de test (`en_attente`, `partie` avec son retard, `manquee`), même supprimée (ajout du lot 3) |
| GET | `/reveil/horloge` | heure du serveur dans le fuseau, décalage, UTC |
| GET | `/reveil/seance` | séance en cours : alarme, piste, volume, fin prévue |
| POST | `/reveil/seance/arreter` | arrêter (sans mise en veille) |
| GET | `/reveil/diagnostic` | telnet connecté, UPnP joignable, adresse réseau réglée, formats annoncés, conseils (contrôle réseau en veille, IP fixe) |

## Les écrans (admin, page « Réveil » dans Extensions)

La liste des alarmes (prochaine occurrence, dernier résultat), le formulaire
d'une alarme, la séance en cours avec « Arrêter », le diagnostic.

**Prototype validé par l'opérateur le 2026-11-01** (`proto-reveil.html`, à côté), avec ces choix :
http://192.168.1.116:8101/unisson-plugins/denon-reveil/index.html

- le formulaire s'ouvre sur une page à part (« ‹ Réveil » pour revenir) ;
- la durée de montée se règle par un curseur, avec des presets de 2, 5, 10
  et 15 min, jusqu'à 1 h ; une petite courbe dessine la montée ;
- un avertissement s'affiche quand le volume cible dépasse -15 dB (« fort
  pour un réveil ») ;
- le résultat du testeur apparaît à deux endroits : la ligne « Test
  HH:MM:SS » reste 60 s dans la liste, et le dernier résultat reste dans la
  carte « L'heure » du diagnostic jusqu'au test suivant ;
- l'écart d'horloge précise « comparé à l'heure de ce navigateur
  (<fuseau>) » ;
- une pastille rouge sur l'onglet Diagnostic quand quelque chose ne va pas.

Le lien vers le réglage de l'adresse réseau (`AdresseReseauNonReglee.reglage`
vaut `/settings#reseau`) se préfixe de `/admin`, où l'admin est servie.

## Les lots

| Lot | Contenu | Dépend de |
|---|---|---|
| 2 | `backend/dlna.py` : client UPnP (description, `GetProtocolInfo`, AVTransport, DIDL-Lite) | — |
| 3 | alarmes : migration, modèle, validation, routes CRUD, calcul de la prochaine occurrence, ordonnanceur (sans séance), testeur de fuseau et horloge | — |
| 4 | la séance (déroulé ci-dessus), `essayer`, `seance`, `arreter`, `diagnostic` | 2, 3, cœur 0.5 |
| 5 | les écrans (0.4.0) : `front/admin-src/` | prototype validé, 3, 4 |
| R0 | recette sur l'ampli : délai de réveil, plafond FLAC, source réseau | l'opérateur |

## À vérifier pendant la recette (relevé des lots 2 et US1)

- ~~la source réseau (`SINET`)~~ **tranché (R0 du 2026-11-01)** : `SINET`
  ouvre le menu réseau de l'ampli (« Favorites / Internet Radio ») et coupe
  le lecteur DLNA (flux lu à 2 Mo, puis `STOPPED` 2 s après `Play`). En UPnP
  pur, sans commande de source, la même piste joue (`PLAYING` en 3,2 s) :
  l'ampli bascule seul. Le pilote `avrx4000` n'envoie plus de source
  (0.4.1). **Faux, corrigé le 2026-11-02 (0.4.3)** : l'ampli était déjà
  sur le réseau pendant ce R0. Réveillé depuis l'entrée BD, il y reste et
  le lecteur DLNA joue sans son. Sélectionner le réseau, attendre ~10 s,
  puis lancer la séance : le son sort et tient. La séance envoie donc
  `SINET` à l'allumage, loin de `Play`. Un `STOPPED` juste après le début d'une piste, notre URI en
  place, est une lecture refusée : piste suivante (`lecture_refusee`), et
  `lecture_impossible` après 3 refus de suite ;

- l'ampli accepte-t-il notre DIDL sans `dlna:profileID` sur la pochette
  (Jellyfin met `JPEG_SM`) ;
- `SetNextAVTransportURI` enchaîne-t-il les pistes, et `TrackURI` change-t-il
  au passage ;
- les codes de faute d'un format refusé (714 ?) et d'un `Play` envoyé en
  veille ;
- les états au réveil (`TRANSITIONING` puis `PLAYING`) et le format de
  `TrackDuration` pendant la lecture ;
- `OP=01` sur un flux `CI=1`, le suffixe d'extension dans l'URL, la forme du
  `Range`, la reprise après pause, une sonde en `HEAD`, HTTP/1.0 ou 1.1 ;
- le plafond FLAC réel et le délai de sortie de veille.
