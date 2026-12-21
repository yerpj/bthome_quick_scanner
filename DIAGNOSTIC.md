# DIAGNOSTIC — Radar BTHome : panne d'origine et relance au toucher

Travail fait sans le téléphone ni capteur. Le comportement de Chrome est reproduit par une API Web Bluetooth simulée
(`tests/harness.js`), écrite d'après le code source de Chromium (liens en fin de document). Ce qui ne peut être vérifié
qu'avec le téléphone est listé à la fin.

## Résumé

- **Panne d'origine** : Chrome avait enregistré un **blocage de la recherche Bluetooth pour ce site**. L'erreur exacte,
  enfin visible, l'a montré : `NotAllowedError: requestLEScan() call is blocked by user.` La réinitialisation des
  autorisations du site a réglé le problème. L'hypothèse de l'autorisation Android « Appareils à proximité » est écartée.
- **Relance au toucher** : chaque fois que la page passe en arrière-plan ou perd le focus, Chrome coupe l'écoute **et
  oublie l'autorisation de scan du site**. Toute relance repasse donc par la demande d'autorisation de Chrome. L'ancienne
  page ne le disait pas. Elle gardait un bandeau périmé (« touche l'écran »), ignorait les touchers pendant qu'une
  demande attendait sa réponse, et ignorait aussi, par conception, les touchers après certains échecs.
- **Correction** : la page ne promet plus la relance par un toucher quelconque et ne la tente plus. Un bouton
  **Relancer l'écoute** relance. Le bandeau suit l'état réel : écoute interrompue, relance en attente de l'accord de
  Chrome, échec avec l'erreur exacte.

## Panne d'origine : cause réelle

**Constat sur le téléphone.** Avec la page corrigée, **Écouter** a affiché
`NotAllowedError: requestLEScan() call is blocked by user.` Chrome avait pourtant déjà les autorisations Android
« Appareils à proximité » et « Position ». Après **Réinitialiser les autorisations** dans les réglages du site, l'écoute
est repartie : capture `capture-ecoute-ok.png`, prise après un appui volontaire sur **Arrêter**, d'où « à l'arrêt ».

**Explication (code de Chromium).**

- Cette erreur correspond au code `SCANNING_BLOCKED` (`bluetooth_error.cc`).
- `WebBluetoothServiceImpl::RequestScanningStart` interroge `IsBluetoothScanningBlocked()` pour l'origine de la page,
  **avant** le contrôle du geste et avant toute invite. Si le site est bloqué, le refus est immédiat et aucune
  invite ne s'affiche.
- Ce blocage est enregistré par `BlockBluetoothScanning()` quand l'utilisateur répond **Bloquer** à l'invite « … veut
  rechercher des appareils Bluetooth à proximité » (`OnBluetoothScanningPromptEvent`, événement `kBlock`). Il peut aussi
  venir d'un réglage du site. Il est persistant : il survit aux rechargements et aux mises à jour, jusqu'à la
  réinitialisation des autorisations du site.
- L'ancienne page avalait cette erreur (`console.warn`) et la remplaçait par ses nouveaux essais hors geste
  (`SecurityError`). D'où le message trompeur « nouvel essai automatique… » qui a duré.

**Hypothèse écartée.** Le diagnostic précédent retenait, comme cause la plus probable, la perte de l'autorisation
Android « Appareils à proximité » (erreur attendue : `NotFoundError: Bluetooth adapter not available.`). Le téléphone
l'a démentie : l'autorisation était accordée et l'erreur était un `NotAllowedError`. Le bouton d'aide à l'autorisation
Android reste proposé, mais seulement après cette autre erreur.

**Ce que la page dit désormais pour cette erreur.** Le bandeau « La recherche Bluetooth est bloquée pour ce site »
donne la marche suivie par l'utilisateur : réglages du site → **Autorisations** → **Réinitialiser les autorisations**,
puis **Réessayer** et **Autoriser**. Elle était déjà en place et a fonctionné.

## Défaut : la relance au toucher

**Symptôme.** Après un passage sur une autre application, la page affichait « Écoute interrompue : touche l'écran pour
la relancer » avec « Aucune erreur du navigateur : le scan Bluetooth est inactif (BluetoothLEScan.active = false). »
Toucher le radar ou les cartes ne relançait pas l'écoute. **Réessayer** la relançait.

**Faits établis dans le code de Chromium.**

1. **Page masquée ou focus perdu : scan coupé, autorisation oubliée.** `OnVisibilityChanged` (états `HIDDEN` ou
   `OCCLUDED`) et `OnWebContentsLostFocus` appellent `ClearAdvertisementClients()`. Cette fonction retire tous les
   scans de la page **et** remet à zéro `allowed_scan_filters_` et `accept_all_advertisements_`, c'est-à-dire
   l'autorisation donnée à l'invite. Côté page, `Bluetooth::PageVisibilityChanged()` vide les récepteurs, et
   `BluetoothLEScan.active` (calculé par `IsScanActive`) passe à `false`. C'est le message des captures.
2. **Chaque relance après un retour redemande l'autorisation.** L'autorisation étant oubliée, `requestLEScan()`
   relance la découverte puis **réaffiche l'invite** de Chrome (`ShowPermissionPrompt`). La promesse reste en attente
   jusqu'à la réponse. Une relance n'est donc jamais « juste un toucher » : il faut aussi répondre **Autoriser**.
3. **Pendant l'invite, aucun paquet n'arrive à la page.** `ScanningClient::SendEvent` n'envoie rien tant que
   `allow_send_event_` est faux : les appareils vont seulement dans la liste de l'invite.
4. **Une invite peut être annulée sans que l'utilisateur ait répondu**, par exemple :
   - toucher en dehors de la boîte de dialogue ;
   - nouvelle perte du focus ou masquage : le client détruit répond `PROMPT_CANCELED` grâce à
     `WrapCallbackWithDefaultInvokeIfNotRun` ;
   - nouvelle demande alors que la précédente attend encore le démarrage de la découverte : c'est la **nouvelle**
     qui reçoit `PROMPT_CANCELED` (`request_scanning_start_callback_` déjà pris). Si l'invite est déjà affichée,
     Chromium la ferme (`device_scanning_prompt_controller_.reset()`) et en ouvre une autre. Ce que reçoit alors
     l'ancienne demande n'est pas visible dans le code lu.

   La page reçoit alors `InvalidStateError: User canceled the permission prompt.`

**Ce que faisait l'ancienne page (certain, lu dans son code).**

- **Bandeau périmé.** Un toucher appelait `openScan()`, qui passait le statut à « démarrage… ». Le bandeau
  « touche l'écran pour la relancer » n'était retiré qu'en cas de succès. Pendant toute l'attente de l'invite, la page
  continuait donc à demander de toucher l'écran.
- **Touchers ignorés pendant l'attente.** Tant qu'une demande était en cours, tout nouveau toucher était ignoré
  (`if (opening) return`). **Réessayer** renvoyait même la demande déjà en attente, sans rien relancer.
- **Touchers ignorés après certains échecs.** Après un échec autre que « geste requis » (par exemple l'invite annulée,
  point 4), les touchers étaient ignorés exprès : seul **Réessayer** relançait. Or le bandeau d'erreur n'était affiché
  qu'après la réponse de `getAvailability()`. Entre les deux, le statut disait « interrompue » et le bandeau promettait
  encore « touche n'importe où sur la page ».
- **Pourquoi Réessayer marchait.** C'est un bouton traité directement. Il relance dans tous les états, y compris après
  un échec, alors que le toucher quelconque passait par un filtre (`onGesture`) qui l'écartait dans les cas ci-dessus.
  Et l'utilisateur l'a touché une fois la demande précédente terminée.

**Le symptôme rapporté est donc en partie une question d'affichage.** La capture 1 prouve qu'au moins un toucher a
bien envoyé une demande. Mais la page ne le montrait pas : le bandeau restait, et Chrome attendait la réponse à son
invite. « Le toucher ne relance pas » décrit ce que l'utilisateur voyait, pas forcément ce que faisait la page.

**Ce qui n'a pas pu être établi.** Dans l'état « interrompue » simple, un toucher sur le radar et un appui sur
**Réessayer** appelaient la même fonction, avec le même geste vu par Chrome. Sans trace prise sur le téléphone, on ne
peut pas dire si chacun des touchers de l'utilisateur est tombé dans un des cas ignorés ci-dessus, ou si Chrome Android
a traité différemment le toucher d'une zone non cliquable (`touch-action: none` sur tout le radar). La relance par un
toucher quelconque ne peut donc pas être rendue fiable de façon vérifiable. Elle avait en plus un défaut de fond : elle
faisait surgir l'invite d'autorisation de Chrome pendant un geste sans rapport (ouvrir une fiche, déplacer une carte).

## Ce que montrent les deux captures

**`capture-retour-1.png` : statut « démarrage… », bandeau « touche l'écran », paquets reçus 3 à 4 s plus tôt.**

- Dans l'ancien code, seul `openScan()` affiche « démarrage… ». Un toucher (ou le chien de garde, dans les 5 s qui
  suivent un toucher) avait donc **bien envoyé une demande** `requestLEScan()`.
- Le bandeau restait affiché parce qu'il n'était retiré qu'en cas de succès. Ce n'est pas la preuve que le toucher a
  été ignoré : c'est la preuve que la page n'affichait pas ce qu'elle faisait.
- Les paquets de 3 à 4 s montrent que l'écoute tournait encore juste avant. La coupure venait d'avoir lieu, après une
  absence courte (volet de notifications, changement d'application de quelques secondes), et la relance l'avait suivie
  de près.
- Plus aucun paquet n'arrivait ensuite. C'est cohérent avec une demande en attente de l'invite de Chrome (point 3) ou
  du démarrage de la découverte.

**`capture-retour-2.png` : statut « interrompue », même bandeau, derniers paquets vieux de 43 s.**

- Dans l'ancien code, ce texte précis (`BluetoothLEScan.active = false`) n'est produit que par le chien de garde, et
  seulement depuis l'état « écoute ». Le succès d'une relance efface le bandeau. Première lecture : entre les deux
  captures, une relance a été **acceptée**, l'écoute a repris, puis elle a de nouveau été **coupée** environ 43 s avant
  la capture, probablement par un nouveau masquage ou une nouvelle perte du focus (point 1).
- Seconde lecture possible : la demande de la capture 1 a **échoué** (invite annulée, point 4). Après un succès
  antérieur, l'ancienne page affichait aussi « interrompue » en cas d'échec. Le bandeau, lui, n'était remplacé
  qu'après la réponse de `getAvailability()`. Dans cet état, les touchers étaient ignorés par conception et seul
  **Réessayer** agissait, ce qui est exactement le symptôme rapporté.
- L'ordre exact des touchers n'étant pas connu, les deux lectures restent ouvertes. Elles mènent aux mêmes défauts :
  le bandeau ne reflétait pas l'état réel, des touchers étaient ignorés sans le dire, et chaque relance demandait de
  nouveau l'autorisation de Chrome sans que la page le dise.

## Ce qui a été changé

Dans `index.html` (section « Bluetooth scanning ») :

- **Plus de relance par un toucher quelconque.** Les écouteurs `click` et `keydown` sur tout le document sont retirés.
  Le chien de garde ne relance plus rien lui-même, même juste après un geste. Toucher une carte ou le radar ne fait
  plus surgir l'invite de Chrome.
- **Bandeau « Écoute interrompue » honnête.**
  - Il donne la cause (page masquée, focus perdu, scan inactif, Bluetooth coupé) et l'état exact.
  - Il ne promet plus « touche n'importe où ».
  - Il propose un bouton **Relancer l'écoute** et prévient que Chrome redemandera sans doute l'autorisation :
    répondre **Autoriser**.
- **Demande sans réponse expliquée.** Au premier **Écouter**, si Chrome n'a pas répondu au bout de 6 s, le bandeau
  « En attente de la réponse de Chrome… » apparaît, avec le bouton **Relancer l'écoute**.
- **Coupure pendant une relance.** Si le Bluetooth est coupé pendant qu'une demande attend, cette demande est
  abandonnée. Sa réponse tardive ne masque pas le bandeau, et **Relancer l'écoute** repart tout de suite.
- **Relance en attente affichée.** Pendant une relance, le bandeau devient « Relance demandée à Chrome… » : répondre
  **Autoriser** si Chrome le demande. Le bouton reste disponible.
  - Après 3 s sans réponse, un nouvel appui envoie une demande de plus. La première demande acceptée par Chrome est
    gardée, et les autres sont arrêtées dès qu'elles sont acceptées.
  - Un refus n'est affiché que si plus aucune demande n'attend. Ainsi, quand Chrome refuse la nouvelle demande
    parce que la précédente démarre encore (point 4), la précédente garde sa chance.
  - Un appui plus rapproché affiche « Demande déjà envoyée à Chrome… » : aucun toucher sur le bouton n'est sans
    effet visible.
- **La page n'arrête plus elle-même un scan que Chrome dit actif.** Après un masquage ou une perte du focus, la page
  affiche « interrompue ». Si Chrome indique encore le scan comme actif, elle ne l'arrête pas : seul **Arrêter**
  arrête l'écoute. Si des paquets arrivent, l'écoute reprend d'elle-même et le bandeau disparaît.
  **Relancer l'écoute** arrête ce scan avant d'en ouvrir un nouveau.
- **« Autorisation non donnée »** (invite fermée sans réponse) s'affiche en orange, comme une interruption : il n'y a
  rien à corriger, **Réessayer** suffit.
- **Erreur affichée tout de suite.** Le bandeau d'erreur, avec l'erreur exacte et le bouton **Réessayer**, ne dépend
  plus de `getAvailability()`. Cette réponse précise seulement l'explication d'un `NotFoundError` : Bluetooth éteint ou
  non.
- **Renouvellement des 20 min.** Il n'est plus fait en cachette au premier toucher, car un renouvellement raté coupait
  un scan qui marchait. Après 20 min d'écoute, si aucun paquet n'est arrivé depuis 60 s alors que des paquets
  arrivaient avant, un avis « Aucun paquet depuis N s » propose **Relancer l'écoute**. Le bouton arrête l'ancien scan
  puis ouvre le nouveau. Un paquet qui revient retire l'avis. Si le renouvellement reste muet, l'avis revient au bout
  de 60 s. L'avis n'est écrit qu'une fois, pour ne pas être annoncé toutes les 3 s par un lecteur d'écran.
- **Inchangés** : seul **Arrêter** arrête l'écoute ; l'écran reste allumé pendant l'écoute ; décodage, cartes, bulles,
  fiches, filtres, vue liste et affichage des erreurs. Les tests de non-régression (`t1`, `t3`, `t5`, `t8`) le couvrent.

Dans les tests :

- **Banc de test** : il reproduit désormais les points 1 à 4 ci-dessus. Le diagnostic précédent supposait à tort que
  `active` restait vrai après un masquage.
- **Nouveaux tests** : `t9` (banc), `t10` (relance), `t11` (bandeau), `t12` (renouvellement).
- **Anciens tests réécrits** : ceux qui exigeaient la relance au toucher quelconque. L'exigence a changé.

## Écarts assumés

- **Relance par un toucher quelconque retirée**, comme le CDC le permet : elle n'est pas vérifiable ici, et elle
  déclenchait l'invite d'autorisation sur des gestes sans rapport. Le moyen simple de relancer est le bouton
  **Relancer l'écoute** (ou **Réessayer** après une erreur), toujours affiché quand l'écoute ne tourne pas.
- **Renouvellement des 20 min** : il n'est plus automatique. Aucune page ne peut relancer un scan sans geste, et le faire
  au premier toucher venu s'est révélé risqué. Il est proposé quand l'écoute devient muette.
- **Polices** (travail précédent) : les polices externes restent retirées ; la page utilise les polices du système.

## Sources consultées

- Chromium, service Web Bluetooth du navigateur : `RequestScanningStart` (blocage, geste), `ClearAdvertisementClients`,
  `OnVisibilityChanged`, `OnWebContentsLostFocus`, `OnBluetoothScanningPromptEvent` :
  https://github.com/chromium/chromium/blob/main/content/browser/bluetooth/web_bluetooth_service_impl.cc
- Chromium, `ScanningClient` (`allow_send_event_`, réponse `PROMPT_CANCELED` par défaut) :
  https://github.com/chromium/chromium/blob/main/content/browser/bluetooth/advertisement_client.cc et
  https://github.com/chromium/chromium/blob/main/content/browser/bluetooth/advertisement_client.h
- Chromium, moteur de rendu : `requestLEScan`, `PageVisibilityChanged`, `IsScanActive`, `CancelScan` :
  https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/modules/bluetooth/bluetooth.cc et
  https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/modules/bluetooth/bluetooth_le_scan.cc
- Chromium, codes d'erreur et messages exacts (`SCANNING_BLOCKED`, `PROMPT_CANCELED`…) :
  https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/modules/bluetooth/bluetooth_error.cc
- Spécification Web Bluetooth Scanning (activation transitoire) : https://webbluetoothcg.github.io/web-bluetooth/scanning
- Documentation Chrome Web Bluetooth : https://developer.chrome.com/docs/capabilities/bluetooth
- Android, autorisations Bluetooth (hypothèse écartée) :
  https://developer.android.com/develop/connectivity/bluetooth/bt-permissions

Les fichiers de Chromium ont été lus sur la branche `main` en décembre 2026.

## Ce qui reste incertain

- **La raison exacte de chaque toucher sans effet.** Les cas certains sont ceux décrits plus haut : touchers ignorés
  pendant l'attente de l'invite ou après un échec, et bandeau périmé. On ne sait pas lequel s'est produit à chaque
  toucher. On ne sait pas non plus si Chrome Android a, en plus, traité différemment un toucher sur le radar
  (`touch-action: none`). Aucune trace du téléphone n'est disponible.
- **L'invite à chaque relance.** Elle découle du code `main` de Chromium (`ClearAdvertisementClients`). La version
  installée sur le téléphone peut différer. Si l'invite n'apparaît pas à la relance, ce n'est pas un défaut : Chrome
  a gardé l'autorisation.
- **`active = false` après une perte du focus.** Le navigateur retire le scan (certain). Que la page voie alors
  `active = false` est une déduction : la connexion du client est fermée et l'ensemble des récepteurs de Blink
  retire normalement un récepteur déconnecté. Ce point n'a pas été lu dans le code. Si une version de Chrome ne le
  signale pas, la page garde un filet : sans paquet pendant 60 s après la perte du focus, elle déclare l'écoute
  interrompue. Pendant ces 60 s, elle peut afficher « écoute » à tort.
- **La simulation d'une invite remplacée.** Le banc annule l'ancienne demande quand une nouvelle invite la remplace.
  Dans Chrome, cette ancienne demande peut aussi rester sans réponse. La page ignore de toute façon sa réponse.
- **La perte du focus sur Android.** On ne sait pas quels événements la provoquent : volet de notifications,
  incrustation d'une autre application, boîte de dialogue système. Chacun coupe l'écoute, qu'il faut alors relancer.
- **L'apparence de l'invite sur Android**, et ce qu'y fait un toucher en dehors (annulation probable), n'ont pas pu
  être lues : le fichier Java correspondant était introuvable à l'adresse attendue.
- **L'origine du blocage d'origine** : on ne sait pas quand ni comment « Bloquer » a été enregistré pour le site
  (réponse à une invite, réglage de Chrome).
- **Le bridage d'Android après 30 min** de scan sans filtre : l'avis « Aucun paquet depuis N s » ne distingue pas
  ce bridage de capteurs qui se taisent. Il propose de relancer sans rien imposer.

## Marche à suivre sur le téléphone

Avant la mise en ligne, `npm test` vérifie la page dans la simulation. Une fois la page publiée, sur le téléphone :

1. Ouvrir https://yerpj.github.io/bthome_quick_scanner/ dans Chrome, puis recharger la page (menu ⋮ → ⟳) pour ne
   pas garder l'ancienne version en cache.
2. Toucher **Écouter**, puis **Autoriser** dans la demande de Chrome. Le statut doit afficher « écoute · N appareils ».
   Ne jamais répondre **Bloquer** : c'est ce qui avait causé la panne d'origine. En cas de blocage, le bandeau
   l'explique : réglages du site → **Autorisations** → **Réinitialiser les autorisations**.
3. Passer sur une autre application, puis revenir.
   - Le bandeau « Écoute interrompue » doit apparaître, avec le bouton **Relancer l'écoute**.
   - Toucher le radar ou une carte ne doit **rien** relancer, ni faire apparaître de demande de Chrome.
4. Toucher **Relancer l'écoute**.
   - Le bandeau doit passer à « Relance demandée à Chrome… ».
   - Si Chrome demande l'autorisation, toucher **Autoriser** : le bandeau disparaît, le statut repasse à « écoute »
     et les paquets reviennent.
   - Noter si la demande d'autorisation est apparue : cela confirme que Chrome l'oublie à chaque retour.
5. Refaire les étapes 3 et 4, en touchant cette fois en dehors de la demande de Chrome. Si Chrome l'annule, le
   bandeau doit afficher « Autorisation non donnée » avec `InvalidStateError: User canceled the permission prompt.`
   Toucher **Réessayer** puis **Autoriser**.
6. Si, à l'étape 4, rien ne se passe pendant plusieurs secondes, toucher de nouveau **Relancer l'écoute** : une
   nouvelle demande part. Noter ce cas, avec ce qu'affiche la ligne « Erreur exacte » du bandeau.
7. Baisser le volet de notifications pendant l'écoute, puis le remonter. Si l'écoute est coupée, le bandeau
   l'indique. Relancer comme à l'étape 4.
8. Laisser écouter plus de 20 min sans toucher l'écran.
   - L'écran ne doit pas s'éteindre.
   - Si l'avis « Aucun paquet depuis N s » apparaît alors que des capteurs émettent, toucher **Relancer l'écoute** et
     noter le résultat.
9. Toucher **Arrêter** : le statut passe à « à l'arrêt » et le bandeau disparaît.
10. Vérifier le reste : déplacer une carte, la réduire en bulle, ouvrir sa fiche, filtrer, passer en vue liste.
11. En cas de doute, raccorder le téléphone en USB et ouvrir `chrome://inspect` sur l'ordinateur (débogage USB
    activé). La console de la page affiche chaque refus (`requestLEScan …`).
