#Bienvenue sur le wiki du mission_toolkit !

Vous trouverez ici toutes les infos nécessaires pour l'utiliser et le personnaliser.

##Objectif

Le mission_toolkit sert à l'élaboration de missions pour les activités de l'OFCRA: initialement fait pour les mission officielles, le mission_toolkit peut servir de base pour toute autre mission de type PvP publiques, Coop' ou autres trainings.

Il ajoute des fonctionnalités nécessaires à toute mission officielle tout en vous permettant d'en ajouter d'autres, certaines sont d'ailleurs configurables.

## Fonctionnalités fournies

Le mission_toolkit est constitué de différents modules indépendants les uns des autres, chacun fournissant un type de fonctionnalité:

* [[IA_skills|Module IA_skills]]: configure les capacités de l'IA (vers le bas)
* [[difficulty_check|Module difficulty_check]]: lève une alerte si la mission n'a pas été lancée en difficulté _elite_
* [[infantry_loadouts|Module infantry_loadouts]]: équipe tous les slots automatiquement (exceptions possibles)
* [[kill_logger|Module kill_logger]]: logs tous les hits de la partie dans le fichier RPT du serveur
* [[radio_lock|Module radio_lock]]: empêche la récupération de radios ennemies
* [[radio_settings|Module radio_settings]]: _[en dev]_ configure les fréquences des radios TFAR
* [[score_board|Module score_board]]: permet de définir les objectifs de la mission, avec notamment le tableau des scores final affichant le status des joueurs et les résultats des différents objectifs définis.
* [[test_mode|Module test_mode]]: permet de lancer le serveur en mode test, pour tester les connexions des joueurs, en désactivant la fin de partie et en rendant les slots immortels
* [[vehicles_cargos|Module vehicles_cargos]]: charge les cargos de tous les types de v&eacute;hicules automatiquement
* [[warm_up|Module warm_up]]: _[en dev]_ permet de d&eacute;finir une plage de connexion 2 min. avec impossibilité de bouger

## Comment l'utiliser dans vos missions

###1. Créer une mission vide 

* 1.1  Lancer Arma3 avec les modules officiels à jour, plus éventuellement les modules additionnels requis par la mission (l'utilisation de Arma3Sync est __fortement__ recommandée)
* 1.2. Lancer l'éditeur sur la carte souhaitée
* 1.3. Enregistrer votre mission vide (_ex: MaMission_)

###2. Ajouter le mission_toolkit

* 2.1. Dans le répertoire de votre mission (_ex: Documents/Arma3/missions/MaMission/_), dézipper le fichier disponible ici: [mission_toolkit-master.zip](https://codeload.github.com/OFCRA/mission_toolkit/zip/master)
* 2.2. Dans votre répertoire de mission, déplacer tout le contenu du répertoire __mission_toolkit-master__ dans le répertoire parent. Le répertoire de mission contient donc:

 - mission_toolkit-master/
 - ofcra/
 - description.ext
 - init.sqf
 - LICENSE
 -  mission.sqm
 - README.md

* 2.3. Supprimer le répertoire (devenu vide) _mission_toolkit-master/_

###3. Éditer la mission

* 3.1. Placer les OB sur la carte ainsi que les zones ou autres objets servant aux objectifs et au scénario

###4. Paramétrer le mission_toolkit
* 4.1. Modifier le fichier _Documents/Arma3/missions/MaMission/description.ext_ en mettant le nom de votre mission dans le champ __onLoadName__
* 4.2. Définir les loadouts à utiliser pour les camps, la durée de mission et les objectifs dans le fichier _Documents/Arma3/missions/MaMission/init.sqf_ (consulter la documentation sur les modules  pour plus d'information)
* 4.3. Désactiver les modules dont vous n'avez pas besoin en commentant la ligne correspondante dans le fichier _Documents/Arma3/missions/MaMission/ofcra/ofcra.sqf (les modules sont désactivables également par les paramètres de mission accessible depuis le lobby)

###5. Jouer !
* 5.1. tester les objectifs, vérifier l'absence d'erreur dans le fichier RPT
* 5.2. exporter la mission en tant que mission Multi-Player et valider en mode serveur