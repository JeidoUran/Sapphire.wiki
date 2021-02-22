Les commandes Debug sont listées ici. Elles commencent toutes avec le préfixe "!" et ne fonctionnent qu'en mode de discussion /dire. Certaines commandes sont utilisables sur la cible actuelle, il vous suffit d'utiliser la commande normalement tout en ayant une cible. Si la cible est invalide, la commande sera utilisée sur vous, ou échouera, selon les cas.

Commandes générales

| Nom | Utilisation | Détails | Exemple | Utilisable sur cible |
|---------|-----------|------------|---------|---------|
| `nudge` |   `!nudge <Valeur> {u/d}`   |  Vous déplace en fonction de la valeur entrée. | `!nudge 5u` vous déplacera 5 yalms vers le haut | Oui |
| `info` |   `!info`   | Affiche votre rang de GM et les infos du serveur || Non |
| `help` |   `!help`   | Liste les commandes Debug utilisables avec votre GMRank || Non |
| `inject` | `!inject <nom du fichier>` | Injecte un packet capturé au préalable. Visible par tous les personnages aux alentours. Le fichier doit se trouver sur l'ordinateur hébergeant le serveur | `!inject Mes Documents\test.dat`| Non |
| `injectc` | `!injectc <nom du fichier>` | Injecte un packet de chat capturé au préalable. Le fichier doit se trouver sur l'ordinateur hébergeant le serveur || Non |

!set Commands

| Nom | Utilisation | Détails | Exemple | Utilisable sur cible |
|---------|-----------|------------|---------|---------|
| `nudge` |   `!nudge <Valeur> {u/d}`   |  Vous déplace en fonction de la valeur entrée. | `!nudge 5u` vous déplacera 5 yalms vers le haut | Oui |
| `pos` |   `!set pos <x> <y> <z>`   | Change votre position dans la zone actuelle (note : il s'agit des coordonnées internes et non celles visibles sous la mini-map) |  `!set pos 0 0 0` vous placera aux coordonnées internes 0 0 0 de la zone | Oui |
| `tele` |   `!set tele <AetheryteID>`   | Téléporte instantanément vers l'étherite dont l'ID à été entré || Non |
| `discovery` |   `!set discovery <ZoneID> <DiscoverID>`   | Découvre des parties de mini-map en fonction des ID entrés || Non |
| `discovery_reset` |   `!set discovery_reset`   | Réinitialise toutes les maps du jeu, et les affiche comme étant non-découvertes || Non |
| `bgm` |   `!set bgm <BGMID>`   | Change la musique actuelle pour tous les joueurs aux alentours | `!set bgm 586` jouera _eScape_ | Non |
| `classjob` |   `!set classjob <Class/JobID>`   | Change votre Classe en fonction de l'ID entré | `!set classjob 5` pour passer Archer | Oui |
| `cfpenalty` |   `!set cfpenalty <time>`   | Inflige une pénalité d'outil de mission (en minutes) || Non |
| `eorzatime` |   `!set eorzeatime <offset>`   | Décale l'heure éorzéenne du nombre entré pour la totalité des joueurs actuellement connectés || Non |
| `fly` |   `!set fly`   | Active temporairement le vol, quelle que soit la zone. A réactiver à chaque fois que vous descendez de monture | Par défaut, le vol est activé sur toutes les zones, même celle où c'est normalement impossible, comme les donjons. Cette commande peut servir en cas de dysfonctionnement du vol | Oui |
| `gmrank` |   `!set gmrank <rank>`   | Modifie le GMRank de la cible. Ne peut pas être utilisé sur vous-même | `!set gmrank 1` passera le GMRank de la cible à 1 | Oui |
| `model` |   `!set model <ModelChara>`   | Modifie votre apparence. | `!set model 2335` vous transformera en Midgardsormr | Oui |
| `name` |   `!set name <nom>`   | Modifie temporairement votre nom | `!set name Hello World ?!` changera votre nom en `Hello World ?!`| Oui |
| `teleportanimation` ou `tpanim` |   `!set tpanim <1 ou 2>`   | Affiche une animation de téléportation spéciale. Ces animations ne fonctionnent que sur les modèles pour lesquelles elles ont été crée. | `!set tpanim 1` affichera l'animation de disparition des Asciens si vous utilisez le modèle correspondant, et vous fera disparaître. `!set tpanim 2` vous fera réapparaître. | Non |
| `gearmodel` |   `!set gearmodel <slot> <valeur>`   | Modifie le visuel du slot d'équipement entré | A tester | Non |
| `mount` |   `!set mount <MountID>`   | Fait apparaître la monture entrée | `!set mount 119` pour utiliser le faucon transporteur | Oui |
| `festival` |   `!set festival <festivalID> <additionalID>`   | Active les festivaux entrés | Les festivaux sont ce qui permets à certaines map de s'altérer dynamiquement, comme par exemple les cité-États lors d'évènements saisonniers | Non |
| `festivaldisable` |   `!set festivaldisable`   | Désactive tout festival en cours || Non |
| `eurekastep` |   `!set eurekastep <valeur>`   | Modifie la progression de tous les joueurs autour de vous dans les zones Eurêka en fonction de la valeur entrée | Cela peut-être utile pour modifier l'apparence de zones comme Eurêka Hydatos | Non |
| `visual` |   `!set visual <id>`   | Affiche un effet visuel | Tous les effets de statut, mais aussi les effets visuels de nombreux ennemis sont disponibles | Oui |
| `entitytype` |   `!set entitytype <valeur1> <valeur2> <valeur3>`   | Modifie le type de modèle, le type de sous-modèle et le type d'ennemi | `!set entitytype 2 5 4` vous fera apparaître en tant qu'ennemi pour les autres joueurs. `!set entitytype 2 6 1` vous fera apparaître comme un ennemi non ciblable et sans nom affiché. | Oui |
| `bnpcname` |   `!set bnpcname <ID>`   | Modifie le nom de bNPC. Ne fonctionne que si vous apparaissez en tant qu'ennemi. | Cette commande est nécessaire afin d'avoir un nom affiché lorsque vous apparaissez en tant qu'ennemi, car le nom du personnage sera masqué. `!set bnpcname 7970` vous donnera le nom "Owain". | Oui |
| `bnpcbase` |   `!set bnpcbase <ID>`   | Modifie la base de bNPC. Ne fonctionne que si vous apparaissez en tant qu'ennemi. | Le terme "base" défini des attribus génériques tels que la taille, l'affichage du niveau, et autres flags spécifiques propres à certains ennemis. Ces "bases" peuvent être utilisées sur n'importe quels ennemis, même pour celles normalement prévues pour des ennemis uniques. Par exemple, `!set bnpcbase 882` vous donnera la base d'Odin, ce qui vous donnera une taille de 1, et affichera votre nom de personnage en tant que titre sous votre bNPPCName actuel, entre autres.  | Oui |
| `displayflags` |   `!set displayflags <ID>`   | Modifie les DisplayFlags en fonction de la valeur entrée | Ces flags sont parfois utilisés pour afficher certains effets spécifiques.  | Oui |

!add Commands

| Nom | Utilisation | Détails | Exemple | Utilisable sur cible |
|---------|-----------|------------|---------|---------|
| `title` |   `!add title <TitleID>`   | Ajoute le titre entré à la liste des titres |
| `bnpc` |   `!add bnpc <bNPCTemplateName>`   | Spawns the entered bNPC on the calling character (make sure you enter the bNPC's name and not its ID, for example, `!add bnpc littleladybug_49`)|
| `status` |   `!add status <StatusID> <Duration> <Param>`   | Inflicts the entered Status Effect to the calling character |

| `op` |   `!add op <OpCode>`   | Sends the OpCode entered  |
| `actrl` |   Refer to the [Actor Control](/SapphireServer/Sapphire/wiki/ActorControl) page for usage   | Sends the Actor Control entered  |

!get Commands


| Name | Usage | Details |
|---------|-----------|------------|
| `pos` |   `!get pos`   | Indique votre position actuelle dans la zone |

!instance Commands

| Name | Usage | Details |
|------|-------|---------|
| `create` or `cr` | `!instance cr <ContentFinderConditionID>` | Creates an instance for the InstanceContent entered and gives you its ID |
| `bind` | `!instance bind <InstanceID>` | Binds player to the instance entered |
| `unbind` | `!instance unbind <InstanceID>` | Unbinds player from the instance entered |
| `createzone` or `crz` | `!instance crz <ZoneID>` | Creates an instance for the zone or PublicContent entered and gives you its ID|
| `set` | `!instance set <index> <value>` | Alters the director vars of the instance |
| `objstate` | `!instance objflag <Eobj Name> <state>` | Alters the state of the eobj entered<br>(In most cases, `1` disables them, and `0` enables them)|
| `objflag` | `!instance objflag <Eobj Name> <flag1> <flag2>` | Alters the flags of the eobj entered|
| `bgm` | `!instance bgm <BGMID>` | Changes the current background music to the one entered<br>Only works in InstanceContent|
| `return` or `ret` | `!instance ret` | Exits the current instance|
| `remove` or `rm` | `!instance rm <InstanceID>` | Deletes the instance entered|

!publiccontent or !pc Commands

| Name | Usage | Details |
|------|-------|---------|
| `create` or `cr` | `!instance cr <ContentFinderConditionID>` | Creates an instance for the PublicContent entered and gives you its ID |
| `bind` | `!instance bind <InstanceID>` | Binds player to the instance entered |
| `unbind` | `!instance unbind <InstanceID>` | Unbinds player from the instance entered |
| `set` | `!instance set <index> <value>` | Alters the director vars of the instance |
| `objstate` | `!instance objflag <Eobj Name> <state>` | Alters the state of the eobj entered<br>(In most cases, `1` disables them, and `0` enables them)|
| `objflag` | `!instance objflag <Eobj Name> <flag1> <flag2>` | Alters the flags of the eobj entered|
| `bgm` | `!instance bgm <BGMID>` | Changes the current background music to the one entered<br>Only works in InstanceContent|
| `return` or `ret` | `!instance ret` | Exits the current instance|
| `remove` or `rm` | `!instance rm <InstanceID>` | Deletes the instance entered|

!rp Commands

| Name | Usage | Details | Exemple |
|---------|-----------|------------|---------|
| `prepare` |   `!rp prepare`   | Prépare une session RP. A utiliser avant toute autre commande `!rp` |
| `add` ou `addnpc` ou `addspec `|   `!rp add`   | Ajoute votre cible à la liste des participants à la session RP, respectivement en tant que joueur, NPC, ou Spectateur
| `zone` |   `!rp zone <ZoneID> <x> <y> <z>`   | Définit une zone de départ pour la session RP | `!rp zone 621 150 0 124` définira la zone de départ de la session aux Lacs, aux coordonnées internes X150 Y0 Z124
| `theme` |   `!rp theme <theme>`   | Définit un thème pour la session RP | `!rp theme La bataille finale du Bolb` définira le thème de la session RP en `La bataille finale du Bolb`
| `test` |   `!rp test`   | Vous renvoie une liste des participants, de la zone et du thème de la session RP, sans la déclencher
| `start` |   `!rp start`   | Démarre la session RP, et le notifie dans le log serveur. Si une zone a été défini avec `!rp zone`, tous les participants seront téléportés vers cette zone aux coordonnées définies
| `log` |   `!rp log <message>`   | Ajoute manuellement un message au log serveur | `!rp log Nous nous dirigeons maintenant vers le sommet de la tour` ajoutera le message `Nous nous dirigeons maintenant vers le sommet de la tour` au log serveur
| `call` |   `!rp call`   | Téléporte tous les participants à la session RP vers vous
| `loadscreen` |   `!rp loadscreen`   | Déclenche un écran de chargement pour tous les joueurs autour de vous. Réutiliser la commande, ou téléporter un joueur y mets fin
| `stop` |   `!rp stop`   | Met fin à la session RP, et le notifie dans le log serveur


!replay Commands

| Name | Usage | Details |
|---------|-------|---------|
| `start` |   `!replay start <folder name>`   | Starts replaying the packets contained in the folder entered |
| `stop` |   `!replay stop`   | Stops a replay |
| `info` |   `!replay info`   | Shows infos about an ongoing replay |

!script Commands

| Name | Usage | Details |
|------|-------|---------|
| `unload` | `!script unload <name>` | Unloads a currently loaded script via its set name |
| `find` or `f` | `!script find <name>` | Searches loaded scripts names for the search term - case sensitive |
| `load` or `l` | `!script load <path>` | Loads the specified script from the supplied path |
| `queuereload` or `qrl` | `!script find queuereload <name>` | Queues a script to be reloaded on the next server tick |