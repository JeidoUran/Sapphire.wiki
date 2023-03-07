Les commandes Debug utiles sont listées ici. Elles commencent toutes avec le préfixe "!" et ne fonctionnent qu'en mode de discussion /dire. Certaines commandes sont utilisables sur la cible actuelle, il vous suffit d'utiliser la commande normalement tout en ayant une cible. Si la cible est invalide, la commande sera utilisée sur vous, ou échouera, selon les cas.

# Commandes générales

| Nom | Utilisation | Détails | Exemple | Utilisable sur cible |
|---------|-----------|------------|---------|---------|
| `!nudge` |   `!nudge <Valeur>{u/d}`   |  Vous déplace en fonction de la valeur entrée. | `!nudge 5` vous déplacera 5 yalms devant vous, `!nudge 5u` vous déplacera 5 yalms vers le haut | Oui |
| `!info` |   `!info`   | Affiche votre rang de GM et les infos du serveur || Non |
| `!help` |   `!help`   | Liste les commandes Debug utilisables avec votre GMRank || Non |


# Commandes utiles
| Nom | Utilisation | Détails | Exemple |
|---------|-----------|------------|---------|
| `!set classjob` |   `!set classjob <Class/JobID>`   | Change votre Classe en fonction de l'ID entré | `!set classjob 5` pour passer Archer |
| `!action use`|   `!action use <ActionID>`   | Exécute visuellement l'action entrée | Si vous avez une cible, l'action s'effectuera sur celle-ci |
| `!random` ou `!dice` ou `!roll` ou `!r` ou `!d`|   `!dice <Valeur>`   | Lance 1dValeur | Si aucune valeur n'est entrée, lance 1d100 par défaut |
| `!gmrandom` ou `!gmdice` ou `!gmroll` ou `!gmr` ou `!gmd`|   `!gmdice <Valeur>`   | Lance 1dValeur et cache le résultat aux joueurs alentours | Si aucune valeur n'est entrée, lance 1d100 par défaut |
| `!rp pv` ou `!rp hp`|   `!rp pv <Valeur>{+/-}`   | Modifie vos PV | `!rp pv 1000` passe vos PV à 1000. `!rp pv 1000-` soustrait 1000 PV à vos PV actuels |
| `!rp pm` ou `!rp mp`|   `!rp pm <Valeur>{+/-}`   | Modifie vos PM | `!rp pm 1000` passe vos PM à 1000. `!rp pm 1000-` soustrait 1000 PM à vos PM actuels |
| `!rp posture`|   `!rp posture <off/def>`   | Change votre posture en offensif si `off`, défensif si `def` |  |
| `!rp setorder` |   `!rp setorder <Texte>`   | Mémorise "Texte" | Cette commande et la suivante sont utilisées pour se souvenir de l'ordre de combat. Par exemple `!rp setorder Jeido > Eden > Rasha` |
| `!rp getorder` ou `!rp init` |   `!rp init`   | Renvoie la variable stockée par `!rp setorder` | Cette commande et la précédente sont utilisées pour se souvenir de l'ordre de combat. Avec l'exemple précédent, `!rp getorder` affichera dans le chat `Jeido > Eden > Rasha` |
| `!set mount` |   `!set mount <MountID>`   | Fait apparaître la monture entrée | `!set mount 119` pour utiliser le faucon transporteur |
| `!set visual` |   `!set visual <id>`   | Affiche un effet visuel | Tous les effets de statut, mais aussi les effets visuels de nombreux ennemis sont disponibles, voir [Références Visuals](/JeidoUran/Sapphire/wiki/R%C3%A9f%C3%A9rences-Visuals) pour une liste non exhaustive |
| `!tell` |   `!tell <Nom Joueur> <Message>`   | Force l'envoi d'un murmure au joueur entré | Utile pour communiquer par /murmure dans un donjon. `!tell Jeido Uran Salut` enverra le message "Salut" à Jeido Uran |
| `!set model` |   `!set model <ModelChara>`   | Modifie votre apparence. | `!set model 2335` vous transformera en Midgardsormr. Utiliser CMTool ou Anamnesis pour une liste des modèles/ID |
| `!add party` |   `!add party`   | Ajoute de force la cible à l'équipe | Utile pour ajouter quelqu'un à l'équipe dans un donjon |
| `!instance ret` |   `!instance ret`   | Quitte l'instance en cours | Vous ramène à votre zone et position d'avant l'instance |
| `!player respawn` |   `!player respawn`   | Force un despawn et un respawn de votre personnage | Utile si votre personnage n'apparaît plus |
| `!player reset` |   `!player reset`   | Remets à zéro certaines valeurs de votre personnage | Utile si votre personnage n'apparaît plus et que `!player respawn` n'a pas fonctionné |
| `!system shutdown` |   `!system shutdown`   | Lance l'arrêt de la machine hébergeant le serveur | Vous ne pouvez utiliser cette commande que si vous y avez été autorisé au préalable. Utile si Jeido va se coucher mais que des joueurs continuent à RP. |
| `!system shutdown cancel` |   `!system shutdown cancel`   | Annule l'arrêt de la machine hébergeant le serveur | Vous ne pouvez utiliser cette commande que si vous y avez été autorisé au préalable. |


# Commandes de gestion de session RP
| Name | Usage | Details | Exemple |
|---------|-----------|------------|---------|
| `prepare` |   `!rp prepare`   | Prépare une session RP. A utiliser avant toute autre commande `!rp` |
| `add` |   `!rp add`   | Ajoute votre cible à la liste des participants à la session RP.
| `zone` |   `!rp zone <ZoneID> <x> <y> <z>`   | Définit une zone de départ pour la session RP | `!rp zone 621 150 0 124` définira la zone de départ de la session aux Lacs, aux coordonnées internes X150 Y0 Z124
| `zone current` |   `!rp zone current`   | Définit votre position comme zone de départ pour la session RP | Utilise votre zone et position actuelle pour la zone de départ de la session
| `theme` |   `!rp theme <theme>`   | Définit un thème pour la session RP | `!rp theme La bataille finale du Bolb` définira le thème de la session RP en `La bataille finale du Bolb`
| `info` |   `!rp info`   | Vous renvoie une liste des participants, de la zone et du thème de la session RP, sans la déclencher
| `start` |   `!rp start`   | Démarre la session RP, et le notifie dans le log serveur. Si une zone a été défini avec `!rp zone`, tous les participants seront téléportés vers cette zone aux coordonnées définies
| `log` |   `!rp log <message>`   | Ajoute manuellement un message au log serveur | `!rp log Nous nous dirigeons maintenant vers le sommet de la tour` ajoutera le message `Nous nous dirigeons maintenant vers le sommet de la tour` au log serveur
| `call` |   `!rp call`   | Téléporte tous les participants à la session RP vers vous
| `loadscreen` |   `!rp loadscreen`   | Déclenche un écran de chargement pour tous les joueurs autour de vous. Réutiliser la commande, ou téléporter un joueur y mets fin
| `stop` |   `!rp stop`   | Met fin à la session RP, et le notifie dans le log serveur
| `clean` |   `!rp clean`   | Remets à zéro la zone et le thème de la session RP