# Fiche du module

* nom/répertoire: infantry_loadouts
* objectif: équiper automatiquement les slots des unités humaines en fonction de la classe et du camp
* paramétrable: oui
* comportement par défaut: voir les équipements définis par défaut dans les fichiers __ofcra\gears_infantry\bluefor.sqf__ et __ofcra\gears_infantry\redfor.sqf__

# Paramètres

Les équipements sont directement modifiables dans les fichiers de définition, et sont issues du [mod RHS](http://www.rhsmods.org/).
Le principe est qu'il y a des classes OFCRA ; les équipements de ces classes sont définis dans les fichiers du module. Pour utiliser ces classes OFCRA, il faut utiliser les classes correspondantes listées dans le tableau ci-dessous lors de l'ajout des unités dans l'éditeur.

![Factions](https://raw.githubusercontent.com/OFCRA/mission_pack/master/ofcra/wiki/img/factions.png)

Exemple: à la classe _OFCRA rifleman_ du camp BLUEFOR correspondent les unités d'infanterie suivantes (_format = FACTION\CLASS\UNIT_):

* NATO\Men\Rifleman
* NATO\Men\Rifleman (Light)
* NATO\Men\Rifleman (Unarmed)

N'importe laquelle de ces 3 unités sera considérée comme de la classe _OFCRA rifleman_, et sera ainsi équipée avec le mod RHS selon la configuration de la classe définie dans la fichier __ofcra\gears_infantry\bluefor.sqf__


Cela permet de réaliser des missions avec les unités originales d'Arma3, et de les rendre compatible OFCRA dynamiquement.

# Tableau de correspondance Classes/Unités

CLASSES OFCRA | UNITÉS ARMA3 BLUEFOR | UNITÉS ARMA3 REDFOR
------------- | -------------------- | --------------------
CDC | NATO\Men\Officer<br/>FIA\Officer | CSAT\Men\Officer<br/>
CDG | NATO\Men\Squad Leader<br/>FIA\Men\Squad Leader | CSAT\Men\Squad Leader
CDE | NATO\Men\Team Leader<br/>FIA\Men\Team Leader | CSAT\Men\Team Leader
MEDIC | NATO\Combat Life Saver<br/>FIA\Combat Life Saver| CSAT\Combat Life Saver
GRENADIER | NATO\Men\Grenadier<br/>FIA\Men\Grenadier | CSAT\Men\Grenadier
GRENADIER ASSISTANT | NATO\Men\Ammo Bearer<br/>FIA\Men\Ammo Bearer | CSAT\Men\Ammo Bearer
AUTO-RIFLEMAN | NATO\Men\Autorifleman<br/>FIA\Men\Autorifleman | CSAT\Men\Autorifleman
AUTO-RIFLEMAN ASSISTANT| NATO\Men (Support)\Asst. Autorifleman | CSAT\Men (Support)\Assit. Autorifleman
GUNNER | NATO\Men (Support)\Gunner (GMG)<br/>NATO\Men (Support)\Gunner (HMG)<br/>NATO\Men (Support)\Gunner (Mk6) | CSAT\Men (Support)\Gunner (GMG)<br/>CSAT\Men (Support)\Gunner (HMG)<br/>CSAT\Men (Support)\Gunner (Mk6)
GUNNER ASSISTANT| NATO\Men (Support)\Asst. Gunner (HMG/GMG)<br/>NATO\Men (Support)\Asst. Gunner (Mk6) | CSAT\Men (Support)\Asst. Gunner (HMG/GMG)<br/>CSAT\Men (Support)\Asst. Gunner (Mk6)
ANTI-TANK | NATO\Men\Missile Specialist (AT)| CSAT\Men\Missile Specialist (AT)
ANTI-TANK ASSISTANT | NATO\Men (Support)\Asst. Missile Specialist (AT)| CSAT\Men (Support)\Missile Specialist (AT)
ANTI-TANK LIGHT | NATO\Men\Rifleman (AT)<br/>FIA\Men\Rifleman (AT)| CSAT\Men\Rifleman (AT)
MARKSMAN | NATO\Men\Marksman<br/>FIA\Men\Marksman | CSAT\Men\Marksman
SNIPER | NATO\Men (Sniper)\Sniper | CSAT\Men (Sniper)\Sniper
SPOTTER | NATO\Men (Sniper)\Spotter | CSAT\Men (Sniper)\Spotter
DRIVER | NATO\Men\UAV Operator | CSAT\Men\UAV Operator
GROUND CREW | NATO\Men\Crewman | CSAT\Men\Crewman
PILOT | NATO\Men\Helicopter Pilot<br/>NATO\Men\Pilot | CSAT\Men\Helicopter Pilot<br/>CSAT\Men\Pilot
AIR CREW | NATO\Men\Helicopter Crew | CSAT\Men\Helicopter Crew
EXPLOSIVE SPECIALIST | NATO\Men\Explosive Specialist<br/>FIA\Men\Explosive Specialist | CSAT\Men\Explosive Specialist
RIFLEMAN | NATO\Men\Rifleman<br/>NATO\Men\Rifleman (Light)<br/>NATO\Men\Rifleman (Unarmed)<br/>FIA\Men\Rifleman<br/>FIA\Men\Rifleman (Light)<br/>FIA\Men\Rifleman (Unarmed)|CSAT\Men\Rifleman<br/>CSAT\Men\Rifleman (Light)<br/>CSAT\Men\Rifleman (Unarmed)

# ERREURS

Si jamais la mission contient des classes d'unités que le module ne connait pas, un message apparaît dans la log:

![error_msg](https://github.com/OFCRA/mission_pack/blob/master/ofcra/wiki/img/gears_infantry_error.png)
