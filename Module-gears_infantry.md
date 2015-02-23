# Fiche du module

* nom/répertoire: gears_infantry
* objectif: équiper automatiquement les slots des unités humaines en fonction de la classe et du camp
* paramétrable: oui
* comportement par défaut: voir les équipements définis par défaut dans les fichiers __ofcra\gears_infantry\bluefor.sqf__ et __ofcra\gears_infantry\redfor.sqf__

# Paramètres

Les équipements sont directement modifiables dans les fichiers de définition, et sont issues du [mod RHS](http://www.rhsmods.org/).
Le principe est qu'il y a des classes OFCRA ; les équipements de ces classes sont définis dans les fichiers du module. Pour utiliser ces classes OFCRA, il faut utiliser les classes correspondantes listées dans le tableau ci-dessous lors de l'ajout des unités dans l'éditeur.

![Factions](https://raw.githubusercontent.com/OFCRA/mission_pack/master/ofcra/wiki/img/factions.png)

Exemple: à la classe _OFCRA medic_ du camp REDFOR correspondent les unités d'infanterie suivantes:

* Russia (MSV)\Medic
* Russia (VDV)\Medic
* CSAT\Combat Life Saver

N'importe laquelle de ces 3 unités sera considérée comme de la classe _OFCRA medic_, et sera ainsi équipée avec le mod RHS selon la configuration de la classe définie dans la fichier __ofcra\gears_infantry\redfor.sqf__


Cela permet de réaliser des missions avec les unités originales d'Arma3, et de les rendre compatible OFCRA dynamiquement.

# Tableau de correspondance Classes/Unités

CLASSES OFCRA | UNITÉS ARMA3 BLUEFOR | UNITÉS ARMA3 REDFOR
------------- | -------------------- | --------------------
CDC | NATO\Officer<br/>FIA\Officer | Russia (MSV)\Officer<br/>Russia (MSV)\Officer (Armored)<br/>Russia (VDV)\Officer<br/>Russia (VDV)\Officer (Armored)<br/>CSAT\Officer<br/>
CDG |USA (Army - Woodland)\Team Leader<br/>USA (Army - Desert)\Team Leader<br/>NATO\Team Leader<br/>FIA\Team Leader|Russia (MSV)\Sergeant<br/>Russia (VDV)\Sergeant<br/>CSAT\Team Leader
CDE |USA (Army - Woodland)\Squad Leader<br/>USA (Army - Desert)\Squad Leader<br/>NATO\Squad Leader<br/>FIA\Squad Leader|Russia (MSV)\Junior Sergeant<br/>Russia (VDV)\Junior Sergeant<br/>CSAT\Squad Leader
MEDIC | USA (Army - Woodland)\medic<br/>USA (Army - Desert)\medic<br/>NATO\Combat Life Saver<br/>FIA\Combat Life Saver| Russia (MSV)\Medic<br/>Russia (VDV)\Medic<br/>CSAT\Combat Life Saver
GRENADIER |USA (Army - Woodland)\Grenadier<br/>USA (Army - Desert)\Grenadier<br/>NATO\Grenadier<br/>FIA\Grenadier|Russia (MSV)\Grenadier<br/>Russia (MSV)\Grenadier (RPG-7V2)<br/>Russia (VDV)\Grenadier<br/>Russia (VDV)\Grenadier (RPG-7V2)<br/>CSAT\Grenadier
GRENADIER ASSISTANT | NATO\Ammo Bearer<br/>FIA\Ammo Bearer|Russia (MSV)\Grenadier Assistant<br/>Russia (VDV)\Grenadier Assistant<br/>CSAT\Ammo Bearer
AUTO-RIFLEMAN |USA (Army - Woodland)\Autorifleman<br/>USA (Army - Woodland)\Machine Gunner<br/>USA (Army - Desert)\Autorifleman<br/>USA (Army - Desert)\Machine Gunner<br/>NATO\Autorifleman<br/>FIA\Autorifleman |Russia (MSV)\Machine Gunner<br/>Russia (VDV)\Machine Gunner<br/>CSAT\Autorifleman
AUTO-RIFLEMAN ASSISTANT|USA (Army - Woodland)\Automatic Rifleman Ass. (M249)<br/>USA (Army - Woodland)\Machine Gunner Assistant<br/>USA (Army - Desert)\Automatic Rifleman Ass. (M249)<br/>USA (Army - Desert)\Machine Gunner Assistant<br/>NATO\Asst. Autorifleman|Russia (MSV)\Machine Gunner Assistant<br/>Russia (VDV)\Machine Gunner Assistant<br/>CSAT\Assit. Autorifleman
GUNNER |USA (Army - Woodland)\Machine Gunner<br/>USA (Army - Desert)\Machine Gunner|Russia (MSV)\Machine Gunner<br/>Russia (VDV)\Machine Gunner
GUNNER ASSISTANT|USA (Army - Woodland)\Machine Gunner Assistant<br/>USA (Army - Desert)\Machine Gunner Assistant|Russia (MSV)\Machine Gunner Assistant<br/>Russia 
ANTI-TANK |USA (Army - Woodland)\AT Specialist (Javelin)<br/>USA (Army - Desert)\AT Specialist (Javelin)<br/>NATO\Missile Specialist (AT)<br/>NATO\Rifleman (AT)<br/>FIA\Rifleman (AT)| Russia (MSV)\Rifleman (RPG-26)<br/>Russia (MSV)\Rifleman (RShG-2)<br/>Russia (VDV)\Rifleman (RPG-26)<br/>Russia (VDV)\Rifleman (RShG-2)<br/>CSAT\Missile Specialist (AT)
ANTI-TANK ASSISTANT|NATO\Asst. Missile Specialist (AT)|CSAT\Missile Specialist (AT)
RIFLEMAN |USA (Army - Woodland)\Rifleman<br/>USA (Army - Woodland)\Rifleman (Light)<br/>USA (Army - Woodland)\Rifleman (M136)<br/>USA (Army - Woodland)\Rifleman (M16)<br/>USA (Army - Desert)\Rifleman<br/>USA (Army - Desert)\Rifleman (Light)<br/>USA (Army - Desert)\Rifleman (M136)<br/>USA (Army - Desert)\Rifleman (M16)<br/>NATO\Rifleman<br/>NATO\Rifleman (Light)<br/>NATO\Rifleman (Unarmed)<br/>FIA\Rifleman<br/>FIA\Rifleman (Light)<br/>FIA\Rifleman (Unarmed)|Russia (MSV)\Rifleman<br/>Russia (VDV)\Rifleman<br/>CSAT\Rifleman<br/>CSAT\Rifleman (Light)<br/>CSAT\Rifleman (Unarmed)
MARKSMAN |USA (Army - Woodland)\Marksman<br/>USA (Army - Desert)\Marksman<br/>NATO\Marksman<br/>FIA\Marksman|Russia (MSV)\Marksman<br/>Russia (VDV)\Marksman<br/>CSAT\Marksman
SNIPER |USA (Army - Woodland)\Sniper<br/>USA (Army - Desert)\Sniper<br/>NATO\Sniper|CSAT\Sniper
GROUND CREW |USA (Army - Woodland)\Crew<br/>USA (Army - Woodland)\Crew (Combat)<br/>USA (Army - Woodland)\Driver<br/>USA (Army - Desert)\Crew<br/>USA (Army - Desert)\Crew (Combat)<br/>USA (Army - Desert)\Driver<br/>NATO\Crewman|Russia (MSV)\Crew<br/>Russia (MSV)\Crew (Armored)<br/>Russia (MSV)\Crew (Combat)<br/>Russia (MSV)\Crew Commander<br/>Russia (MSV)\Driver<br/>Russia (MSV)\Driver (Armored)<br/>Russia (VDV)\Crew<br/>Russia (VDV)\Crew (Armored)<br/>Russia (VDV)\Crew (Combat)<br/>Russia (VDV)\Crew Commander<br/>Russia (VDV)\Driver<br/>Russia (VDV)\Driver (Armored)<br/>CSAT\Crewman
AIR CREW |USA (Army - Woodland)\Helicopter Crew<br/>USA (Army - Woodland)\Helicopter Pilot<br/>USA (Army - Desert)\Helicopter Crew<br/>USA (Army - Desert)\Helicopter Pilot<br/>NATO\Helicopter Crew<br/>NATO\Helicopter Pilot<br/>NATO\Pilot|Russia (VVS - Grey)\Pilot<br/>Russia (VVS - Grey)\Pilot (Combat Helicopter)<br/>Russia (VVS - Grey)\Pilot (Transport)<br/>CSAT\Helicopter Crew<br/>CSAT\Helicopter Pilot<br/>CSAT\Pilot
EXPLOSIVE SPECIALIST |NATO\Explosive Specialist<br/>FIA\Explosive Specialist|CSAT\Explosive Specialist

# ERREURS

Si jamais la mission contient des classes d'unités que le module ne connait pas, un message apparaît dans la log:

![error_msg](https://github.com/OFCRA/mission_pack/blob/master/ofcra/wiki/img/gears_infantry_error.png)
