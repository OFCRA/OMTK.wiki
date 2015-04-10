Bienvenue sur le wiki mission_toolkit !

Vous trouverez ici toutes les infos nécessaires pour l'utiliser et le personnaliser.

#Objectif

Le mission_toolkit sert à l'élaboration de missions pour les activités de l'OFCRA: initialement fait pour les mission officielles, le mission_toolkit peut servir de base pour toute autre mission de type PvP publiques, Coop' ou autres trainings.

Il ajoute des fonctionnalités nécéssaires à toute mission officielle tout en vous permettant d'en ajouter d'autres, certaines sont d'ailleurs configurables.

# Fonctionnalités fournies

Le mission_toolkit est constitué de différents modules indépendants les uns des autres, chacun fournissant un type de fonctionnalité:

* gears_infantry: définit automatiquement les équipements de tous les joueurs humains de la mission, en fonction de leur camp (BLUEFOR/REDFOR) et de leur classe (CDE, medic, grenadier, etc...)
* gears_vehicules: définit automatiquement les équipements des véhicules, notamment le contenu de leur cargo.
* IA_skills: re-définit les capacités des unités IA, afin de revoir à la baisse leur distance de détection etc...
* objective_setter: définit un ou plusieurs objectifs de mission, avec un nombre de points, etc.. ainsi que le tableau final des scores.

# Comment l'utiliser dans vos missions

##1. Créer une mission vide 

1. Lancer Arma3 avec les modules officiels à jour, plus éventuellement les modules additionnels requis par la mission (l'utilisation de ArmaSync est fortement recommandée)
2. Lancer l'éditeur sur la carte souhaitée
3. Enregistrer votre mission vide

##2. Ajouter le mission_toolkit

4. Dans le répertoire de votre mission (_ex: Documents/Arma3/missions/maMission/_), dézipper le fichier disponible ici: [mission_toolkit-master.zip](https://codeload.github.com/OFCRA/mission_toolkit/zip/master)
5. Dans votre répertoire de mission, déplacer tout le contenu du répertoire __mission_toolkit-master__ dans le répertoire parent. Le répertoire de mission contient donc:

* mission_toolkit-master/
* ofcra/
* description.ext
* init.sqf
* LICENSE
* mission.sqm
* README.md

Supprimer le répertoire (vide) _mission_toolkit-master/_

## 3. Éditer la mission

6. Placer les OB sur la carte ainsi que les zones ou autres objets servant aux objectifs et au scénario

## 4. Paramétrer le mission_pack 

7. Modifier le fichier _Documents/Arma3/missions/maMission/description.ext_ en mettant le nom de votre mission dans le champ __onLoadName__
8. Définir la durée de mission et les objectifs dans le fichier _Documents/Arma3/missions/maMission/init.sqf_ tel que l'example ci-dessous (consulter le module objective_setter pour plus d'information):

```
["Cantine", 2, "AREA", "zone_cantine" DIFF, 1] call addObjective;
["Station radar", 1, "DESTRUCTION", "id_de_l'objet", "BLUEFOR"] call addObjective;
["Vol de la cle", 1, "ACTION",  "FIRST", "id_de_l'objet", "Voler la cle usb"] call addObjective;

duration="2h"
reminders = ["1h", "30m", "10m", "3m", "1m", "30s", "10s"]

```
