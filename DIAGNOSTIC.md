# DIAGNOSTIC — Radar BTHome : « L'écoute n'a pas pu démarrer, nouvel essai automatique… »

Travail fait sans accès au téléphone ni à un capteur. Le comportement de Chrome a été reproduit par une API Web
Bluetooth simulée (`tests/harness.js`), écrite d'après le code source de Chromium. C'est une simplification :
l'activation n'y est pas consommée, et le sélecteur d'appareils y est toujours fermé sans choix. Ce qui ne pouvait être vérifié
qu'avec le téléphone est listé à la fin.

## Cause retenue

La panne a deux niveaux.

**1. Côté page : cause certaine, corrigée.** L'ancienne page traitait tout refus de `navigator.bluetooth.requestLEScan()`
comme un incident passager :

- l'erreur du navigateur n'apparaissait que dans la console (`console.warn("requestLEScan", e)`) ;
- `scanning = true` était posé **avant** la réponse de Chrome. La page affichait donc « écoute · 0 appareil », le bouton
  **Arrêter** et le balayage du radar, comme sur la capture, alors qu'aucun scan ne tournait ;
- le « nouvel essai automatique » partait d'un `setInterval` toutes les 3 s. Or Chrome n'accepte `requestLEScan()` que
  pendant un geste de l'utilisateur (activation transitoire, vérifiée une fois dans le moteur de rendu et une fois dans le
  navigateur). Hors geste, l'appel échoue toujours avec `SecurityError: Must be handling a user gesture to show a
  permission request.` Le nouvel essai ne pouvait donc **jamais** réussir, et il remplaçait l'erreur d'origine par
  celle-ci ;
- pour la même raison, le renouvellement des 20 min et la relance au retour sur la page coupaient un scan qui marchait,
  puis échouaient à le rouvrir.
- quand la page est masquée, Chromium retire les clients de scan de la page
  (`WebBluetoothServiceImpl::OnVisibilityChanged`), sans que `BluetoothLEScan.active` ne passe à `false`. La page
  doit donc considérer l'écoute comme perdue au retour : l'ancien code le faisait, mais ne pouvait pas la relancer.

**2. Côté téléphone : cause d'origine la plus probable, externe à la page.** Le premier `requestLEScan()`, appelé
pendant le toucher sur **Écouter**, est refusé par Chrome. L'hypothèse retenue : depuis la mise à jour, **Chrome n'a
plus, auprès d'Android, l'autorisation « Appareils à proximité »** (`BLUETOOTH_SCAN`, Android 12 et plus), ou la
localisation est coupée. La recherche Bluetooth d'Android échoue, et Chrome la signale par
**`NotFoundError: Bluetooth adapter not available.`**, alors même que le Bluetooth est allumé.

La page ne peut pas accorder elle-même cette autorisation. Elle peut en revanche :

- afficher l'erreur exacte et les réglages à changer ;
- proposer un bouton qui ouvre le sélecteur d'appareils de Chrome (`requestDevice`). Ce sélecteur, lui, déclenche la
  demande d'autorisation Android.

Les autres causes possibles sont classées plus bas. Toutes sont désormais affichées en clair avec l'erreur exacte.

## Éléments qui l'étayent

1. **La capture exclut deux causes.** Elle montre « L'écoute n'a pas pu démarrer, nouvel essai automatique… ».
   - Dans l'ancien code, ce message ne s'affichait que si `requestLEScan` **existait** : l'option expérimentale
     `#enable-experimental-web-platform-features` était donc encore active. Sinon, la page aurait affiché « Écoute
     Bluetooth indisponible… » et ses consignes.
   - Il ne s'affichait aussi que si `getAvailability()` n'avait **pas** répondu `false`. Sinon, la page aurait affiché
     « Bluetooth désactivé ».

   Le refus vient donc de `requestLEScan()` lui-même.
2. **Code de Chromium, côté navigateur** (`web_bluetooth_service_impl.cc`) :
   - `RequestScanningStart` vérifie l'autorisation de principe (`GetBluetoothAllowed`), le blocage par l'utilisateur
     (`IsBluetoothScanningBlocked`, qui donne `SCANNING_BLOCKED`), l'activation (`USER_ACTIVATION_REQUIRED`) et
     l'adaptateur ;
   - il lance ensuite **directement** une session de découverte (`StartDiscoverySession`), **avant** d'afficher
     l'invite d'autorisation du site ;
   - tout échec de cette session (`OnDiscoverySessionErrorForScanning`) est renvoyé comme `NO_BLUETOOTH_ADAPTER`.

   Ce chemin ne demande pas les autorisations Android : d'après notre lecture, seul le sélecteur de `requestDevice` le
   fait. Une autorisation « Appareils à proximité » absente ou retirée se traduit donc par un échec immédiat, sans
   invite.
3. **Code de Chromium, côté moteur de rendu** :
   - `bluetooth_error.cc` associe ainsi les codes d'erreur aux messages :

     | Code | Erreur levée |
     |---|---|
     | `NO_BLUETOOTH_ADAPTER` | `NotFoundError: Bluetooth adapter not available.` |
     | `SCANNING_BLOCKED` | `NotAllowedError: requestLEScan() call is blocked by user.` |
     | `PROMPT_CANCELED` | `InvalidStateError: User canceled the permission prompt.` |
     | `USER_ACTIVATION_REQUIRED` | `SecurityError: Must be handling a user gesture…` |
   - `bluetooth.cc` (`requestLEScan`) lève un `SecurityError` si la page n'a pas d'activation transitoire
     (`LocalFrame::HasTransientUserActivation`).
4. **Android 12 et plus** : scanner le Bluetooth demande l'autorisation d'exécution `BLUETOOTH_SCAN`, présentée à
   l'utilisateur comme « Appareils à proximité ». Jusqu'à Android 11, il fallait la localisation. Chrome déclare ne pas
   utiliser ces scans pour localiser (`neverForLocation`). Une mise à jour d'Android, une réinitialisation automatique
   des autorisations ou un retrait manuel peuvent supprimer cette autorisation sans que l'utilisateur le remarque.
5. **Spécification et retours du groupe Web Bluetooth.**
   - La spécification du scan prévoit que les navigateurs exigent une activation transitoire.
   - Un rapport (#666, Chrome 141) décrit un `requestLEScan` qui marche depuis la console mais pas depuis l'application.
     Ce symptôme correspond à un appel fait hors geste.
6. **Reproduction simulée.**
   - Avec l'API simulée fidèle à Chromium, l'ancienne logique reproduit exactement la capture : « écoute · 0 appareil »,
     **Arrêter**, et des essais toutes les 3 s rejetés par `SecurityError`.
   - Rejoués sur l'ancienne page (`git show 28ef797:index.html > ancien.html`, puis
     `INDEX_HTML=ancien.html node --test tests/t2_etat.test.js tests/t4_chien_de_garde.test.js`), 11 des 13 tests
     d'état et de chien de garde échouent. Les tests de non-régression (T1) passent sur l'ancienne page comme sur
     la nouvelle.

### Autres causes possibles (moins probables), toutes expliquées par la page désormais

| Erreur affichée | Cause | Ce que la page dit de faire |
|---|---|---|
| `NotAllowedError: requestLEScan() call is blocked by user.` | réponse « Bloquer » donnée un jour à l'invite, ou réglage du site | réglages du site → Autorisations → Réinitialiser, puis Réessayer |
| `InvalidStateError: User canceled the permission prompt.` | invite fermée sans réponse | Réessayer, puis Autoriser |
| `NotFoundError: Web Bluetooth API globally disabled.` / `NotSupportedError…` | fonction désactivée ou retirée de cette version de Chrome | option `chrome://flags`, Chrome à jour ou Chrome Beta |
| `NotFoundError: User or their enterprise policy has disabled Web Bluetooth.` | règle d'administration ou réglage | réglages du site, administrateur |
| `SecurityError: … permissions policy.` | page intégrée dans une autre | ouvrir l'adresse directe |
| `requestLEScan` absent | option expérimentale remise à zéro | consignes `chrome://flags` |
| Bluetooth éteint (`getAvailability()` faux) | Bluetooth ou localisation coupés | activer Bluetooth et Localisation |

## Ce qui a été changé dans `index.html`

- La page distingue l'**intention** (`scanWanted` : de **Écouter** à **Arrêter**) de l'**état réel** (`scanState` :
  `starting`, `active`, `paused`, `failed`, `idle`). Le statut affiche « écoute » et le bouton clignote seulement quand
  un scan tourne vraiment. Sinon, le statut affiche « démarrage… », « non démarrée » ou « interrompue ». Le balayage du
  radar suit le même état.
- Un bandeau persistant (`#scanErr`, `role="alert"`) affiche :
  - un titre et une explication en français ;
  - les étapes à suivre ;
  - **l'erreur exacte du navigateur** (`Nom: message`) ;
  - un bouton **Réessayer**.
- Chien de garde :
  - il vérifie toutes les 3 s, au retour sur la page et au retour du focus ;
  - l'écoute est considérée comme perdue dans trois cas, que le bandeau indique sans inventer d'erreur du
    navigateur :
    - après un passage en arrière-plan ;
    - après une perte du focus (volet de notifications, autre fenêtre) suivie de 60 s sans aucun paquet ;
    - après une coupure du Bluetooth (événement `availabilitychanged`) ;
  - l'écran n'est maintenu allumé que si l'écoute tourne ou attend un toucher, pas après un échec ;
  - après une erreur qui demande de changer un réglage, seul **Réessayer** relance : toucher la page ne rouvre pas
    l'invite à chaque fois ;
  - il ne lance jamais `requestLEScan` hors geste ;
  - un scan arrêté est relancé **au prochain toucher n'importe où sur la page**, ou tout de suite si l'utilisateur
    vient de toucher l'écran ;
  - le renouvellement des 20 min arrête l'ancien scan **puis** ouvre le nouveau, dans le même geste. Tant qu'il reste
    un client, Chromium réutilise la session de découverte ouverte : ouvrir le nouveau d'abord ne relancerait pas le
    scan Android. Si le renouvellement est refusé, la page affiche l'échec avec l'erreur exacte et le bouton
    **Réessayer** ;
  - une seule requête est en cours à la fois.

  Seul **Arrêter** arrête l'écoute. L'écran reste allumé (Wake Lock) pendant l'écoute.
- Sur Android, après `NotFoundError: Bluetooth adapter not available.` avec le Bluetooth allumé, la page propose
  un bouton **Autoriser Chrome à chercher les appareils**. Il ouvre le sélecteur de Chrome, qui demande l'autorisation
  Android ; on peut le fermer sans rien choisir, puis toucher **Réessayer**.
- Inchangés : décodage, cartes, bulles, fiches, filtres, vue liste. Les tests de non-régression les couvrent.

## Écarts assumés par rapport au CDC

- **« Toutes les 20 min »** : Chrome refuse `requestLEScan()` hors geste, donc aucune page ne peut relancer seule une
  écoute. Le renouvellement est préparé toutes les 20 min et a lieu au premier toucher qui suit. Sans toucher, l'écoute
  en cours continue ; si elle s'arrête, la page le dit (« interrompue ») au lieu de prétendre écouter. Il en va de même
  pour la relance au retour sur la page et après un scan inactif. Cette limite vient de Chrome et non de la page ;
  l'utilisateur doit la connaître.
- **Polices** : l'ancienne page chargeait deux polices chez `fonts.googleapis.com`, une dépendance externe que le CDC
  exclut. Ce lien a été retiré : la page utilise désormais les polices du système déjà prévues en repli
  (`system-ui`, `ui-monospace`). L'apparence change légèrement ; aucune fonction n'est touchée.

## Pistes examinées et écartées

- **Scan filtré** (`filters: [{ services: [0xFCD2] }]`) au lieu de `acceptAllAdvertisements` : cela ne change rien à
  l'autorisation Android, qui est la cause retenue. Les capteurs BTHome annoncent surtout des *service data*, et un
  filtre `services` pourrait les manquer. Un filtre `serviceData` (prévu par la spécification) pourrait les capter,
  et Android bride moins les scans filtrés. Mais on ne sait pas si Chrome Android le gère, et le changement de
  l'invite d'autorisation n'est pas vérifiable ici. Piste non retenue ; elle est à essayer sur le téléphone si les
  coupures à 30 min gênent.
- **Reconnaître les erreurs par leur texte** : la page reconnaît les messages de Chromium (`bluetooth_error.cc`). Si
  Chrome change un libellé, la page retombe sur l'explication générique du même nom d'erreur, mais affiche toujours
  l'erreur exacte. Le risque est limité.

## Sources consultées

- Chromium, moteur de rendu, `requestLEScan` et contrôle de l'activation :
  https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/modules/bluetooth/bluetooth.cc
- Chromium, codes d'erreur et messages exacts :
  https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/modules/bluetooth/bluetooth_error.cc
- Chromium, navigateur, `RequestScanningStart`, session de découverte, invite :
  https://github.com/chromium/chromium/blob/main/content/browser/bluetooth/web_bluetooth_service_impl.cc
- Spécification Web Bluetooth Scanning (activation transitoire, erreurs). Elle a été consultée via un extrait de
  recherche, car la page renvoyait 404 au moment de la consultation : https://webbluetoothcg.github.io/web-bluetooth/scanning
- Android, autorisations Bluetooth (`BLUETOOTH_SCAN`, « Appareils à proximité », `neverForLocation`) :
  https://developer.android.com/develop/connectivity/bluetooth/bt-permissions et
  https://developer.android.com/about/versions/12/features/bluetooth-permissions
- Web Bluetooth CG, #669 « Blocklisting and the Bluetooth Scanning Specification » (avril 2026, `neverForLocation`) :
  https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2026Apr/0000.html
- Web Bluetooth CG, #666 « requestLEScan fails to detect devices when executed from application » (octobre 2025) :
  https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2025Oct/0004.html
- Web Bluetooth CG, Chrome sur Android et filtrage lié à la localisation (2022, extrait de recherche) :
  https://lists.w3.org/Archives/Public/public-web-bluetooth-log/2022Jul/0002.html
- Documentation Chrome Web Bluetooth : https://developer.chrome.com/docs/capabilities/bluetooth

Aucune source trouvée ne date ni ne décrit une mise à jour précise de Chrome ou d'Android qui aurait cassé
`requestLEScan` fin 2026.

## Ce qui reste incertain

- **L'erreur exacte sur le téléphone de l'utilisateur.** Elle n'était pas visible avant la correction. La cause externe
  retenue (autorisation « Appareils à proximité » ou localisation) est la plus probable d'après le code de Chromium et
  le symptôme. Elle n'est pas prouvée : la page affichera désormais l'erreur réelle, et c'est elle qui tranchera.
- **Le lien avec la mise à jour.** On ne sait pas quelle mise à jour (Chrome ou Android) a déclenché la panne, ni si
  Chrome a modifié son traitement du scan expérimental.
- **Le chemin d'autorisation.** Nous lisons le code ainsi : `requestLEScan` ne demande jamais l'autorisation Android,
  alors que le sélecteur de `requestDevice` la demande. Cette lecture vaut pour la version `main` de Chromium ; la
  version installée sur le téléphone peut différer.
- **Les libellés des réglages.** Les intitulés français cités (« Appareils à proximité », « Paramètres des sites »,
  « Réinitialiser les autorisations ») varient selon la version et le fabricant.
- **L'activation transitoire.** Un toucher (`click`) donne l'activation transitoire dans Chrome Android ; c'est le
  comportement standard, mais il n'a pas été vérifié sur l'appareil.
- **La durée du scan.** On ne sait pas si Android coupe encore les scans non filtrés après 30 min. Le renouvellement
  reste prévu toutes les 20 min, mais il ne peut avoir lieu qu'au prochain toucher de l'écran. Si personne ne touche
  l'écran, l'ancien scan continue tant qu'Android le laisse tourner. S'il s'arrête, la page affiche « interrompue » et
  invite à toucher l'écran : aucune page web ne peut relancer un scan sans geste.
- **Le renouvellement.** On ne sait pas s'il relance réellement la recherche Android. L'arrêt de l'ancien scan et
  l'ouverture du nouveau transitent par des canaux Mojo distincts, et leur ordre d'arrivée dans le navigateur n'est
  pas garanti. Si le nouveau scan arrive en premier, la session existante est réutilisée.
- **Les pertes d'écoute.** Ce que Chromium fait d'un onglet qui perd le focus sur Android
  (`OnWebContentsLostFocus`) n'a pas été vérifié. La page laisse 60 s de grâce et considère l'écoute comme vivante
  tant que des paquets arrivent. Si aucun capteur n'émet pendant ce délai, elle peut annoncer à tort une
  interruption ; un toucher suffit alors.

## Marche à suivre sur le téléphone

Avant la mise en ligne, on peut vérifier la page localement avec `npm test`, qui teste la page dans une simulation.
Ensuite, une fois la page publiée sur GitHub Pages, sur le téléphone de l'utilisateur :

1. Ouvrir https://yerpj.github.io/bthome_quick_scanner/ dans Chrome. Recharger la page pour éviter l'ancienne version
   en cache : menu ⋮ → ⟳.
2. Toucher **Écouter**.
   - **Si une demande d'autorisation apparaît**, choisir **Autoriser**. Le statut doit passer à « écoute ·
     N appareils » et les capteurs proches doivent apparaître en quelques secondes. Fin du test principal.
   - **Si un bandeau rouge apparaît**, noter l'**erreur exacte** affichée en bas du bandeau, puis suivre ses étapes.
     Le statut ne dit **pas** « écoute » et le radar ne balaie pas.
3. Si l'erreur est `NotFoundError: Bluetooth adapter not available.` (cas attendu) :
   1. Toucher **Autoriser Chrome à chercher les appareils**, accepter la demande d'Android « Appareils à proximité »
      (ou Localisation), puis fermer la liste d'appareils.
   2. Toucher **Réessayer**.
   3. Si l'erreur revient, aller dans Paramètres Android → Applications → Chrome → Autorisations, et vérifier
      **Appareils à proximité = Autorisé** et **Localisation**. Activer aussi la Localisation du téléphone. Revenir
      sur la page et toucher **Réessayer**.
4. Vérifier le chien de garde :
   1. Pendant l'écoute, passer sur une autre application puis revenir. Si Android a coupé le scan, le bandeau
      « Écoute interrompue : touche l'écran pour la relancer » apparaît. Toucher l'écran : l'écoute reprend.
   2. Après plus de 20 min, toucher l'écran : l'écoute continue sans interruption visible.
   3. L'écran ne doit pas s'éteindre pendant l'écoute.
5. Toucher **Arrêter** : le statut passe à « à l'arrêt » et le bandeau disparaît.
6. Vérifier le reste : déplacer une carte, la réduire en bulle, ouvrir sa fiche, filtrer, passer en vue liste.
7. Si un doute persiste, raccorder le téléphone en USB à un ordinateur et ouvrir `chrome://inspect` dans Chrome
   (débogage USB activé). La console de la page affiche chaque refus (`requestLEScan …`).
