# Fiche du module

* nom/répertoire: score_board
* objectif: définir les objectifs de missions, qui sont évalués dans le tableau des scores lancé en fin de partie
* paramétrable: oui
* comportement par défaut: ne définit aucun objectif, et affiche au bout de 2h de jeu la liste des survivants des 2 camps.

# Paramètres

Ce module est paramétrable dans le fichier __.\init.sqf__ de la mission, en définissant un ou plusieurs objectifs avec la syntaxe suivante:

## Durée de la mission
On peut définir à la seconde prêt la durée de la mission (utile pour tester les objectifs et vérifier les points inscrits au tableau des scores en lançant le tableau des scores au bout de 20s de partie, par exemple)
Le format est: [heures, minutes, secondes] ex: [1,30,15] pour une durée d' 1h30min15s

```
OFCRA_SC_DUREE_MISSION = [2, 0, 0]; // indique ici 2h de mission, valeur par défaut
```

## Définition des objectifs

Le tableau des scores va analyser le résultat des différents objectifs et calculer automatiquement les points. Ces objectifs sont expliqués plus en détails dans les section suivante, mais en voici un exemple:

```
OFCRA_SC_LISTE_OBJECTIFS = [
	[5, "BLUEFOR+REDFOR", "DANS_ZONE", "Capture de Bagango", "cap_area", ["DIFF", 1]],
	[3, "BLUEFOR", "ACTION", "Donner le code", "diego", 0, {[] call doNothing;}],
	[3, "REDFOR", "DESTRUCTION", "Destruction du poste avance",["LISTE",[564914,564908,564909,564911]]],
	[2, "BLUEFOR+REDFOR", "SURVIE", "Davantage de survivants", ["DIFF", 1]]
];
```
__IMPORTANT__ on voit que chaque objectif se termine par une ',', sauf le dernier !!!

Chaque ligne du tableau définit complètement un objectif, en lui donnant un nom, un nombre de points associés, le ou les camps pour qui l'objectif est valide, le type d'objectif (défense de zone, survivants, actions...) ainsi que des paramètres qui sont propres à chaque type.

Ainsi, les paramètres seront:
```
[nb_points, "camp_concerné",  "type", "nom_objectif", paramètres_spécifiques_liés_au_type ] 
```

Avec: 

* nb_points: un nombre (entier) qui permet de donner des importances différentes aux différents objectifs si ils sont plusieurs
* "camp_concerné": valeur parmi {"BLUEFOR"|"REDFOR"|"BLUEFOR_REDFOR"}, qui définit le camp qui peut empocher les points. Ex: avec un objectif "BLUEFOR" de destruction de station radar, si REDFOR la détruit au lieu de la défendre, les points partent chez BLUEFOR. Si le camp concerné est "BLUEFOR_REDFOR", c'est le camp qui réussit l'objectif qui empoche les points (objectif commun, typiquement une zone de cap).
* "nom_objectif": le nom de l'objectif qui apparaîtra sur le tableau des scores en fin de partie (ne pas mettre d'accents ou caractères spéciaux)
* "type": valeur parmi {"CAPTURE"|"SURVIE"|"DESTRUCTION"|"ACTION"|"FLAG"}, les différents types d'objectifs sont vus en détails dans la section suivante.
* paramètres_spécifiques_liés_au_type: liste de paramètres qui dépendent du type d'objectif


# Types d'objectifs
## CAPTURE

### Principe
Le type __"CAPTURE"__ définit un objectif de capture de zone: la présence du camp dans la-dite zone gagne l'objectif.

### Paramètres spécifiques

Il y a 3 paramètres spécifiques: [..., "nom_zone","mode", nb_valeur]

* "nom_zone": nom de la zone (défini dans l'éditeur) 
* "mode": valeur parmi {"DIFF"|"NUM"}, "DIFF" veut dire que le nombre d'unités présentes doit être supérieur en nombre de _nb_valeur_ par rapport au camp adversaire, "NUM" indique que le nombre total d'unités doit etre superieur à _nb_valeur_
* nb_valeur: nombre entier

### Exemples

```
[ "Centre de Commandement", 3, "REDFOR", "CAPTURE", "centre_commandement", "DIFF", 1] call ofcra_fn_add_objective; 
[ "Zone de crash", 1, "BLUEFOR_REDFOR", "CAPTURE", "helico_crash_zone", "DIFF", 3] call ofcra_fn_add_objective;
[ "Armurerie", 3, "BLUEFOR", "CAPTURE", "weapons_building", "NUM", 2] call ofcra_fn_add_objective;
```

Ci-dessus 3 objectifs:
* "Centre de commandement" peut rapporter 3 pts au camp REDFOR si REDFOR est présent en surnombre (d'au moins 1 unité) dans la zone qui s'appelle "centre_commandement"
* "Zone de crash" peut rapporter 1 pt au camp qui réussira à être en sur-nombre d'au moins 3 unités par rapport à l'autre camp dans la zone qui s'appelle "helico_crash_zone"
* "Armurerie" peut rapporter 3 pts au camp BLUEFOR si BLUEFOR place au moins 2 unités dans la zone qui s'appelle "weapons_building" (peut importe si REDFOR y est présent en sur-nombre ou pas)

## DESTRUCTION

### Principe
Le type __"DESTRUCTION"__ définit un objectif sur le fait de détruire un objet durant la mission

### Paramètres spécifiques

Il y a 1 seul paramètre spécifique: [..., "nom_objet"]

* "nom_objet": nom ou id de l'objet à détruire (défini dans l'éditeur) 

### Exemples

```
[ "Station radar", 2, "BLUEFOR", "DESTRUCTION", "radar01"] call ofcra_fn_add_objective; 
[ "Armurerie", 1, "BLUEFOR_REDFOR", "DESTRUCTION", "456218547"] call ofcra_fn_add_objective;
```

Ci-dessus 2 objectifs:
* "Centre de commandement" peut rapporter 2 pts au camp BLUEFOR si BLUEFOR détruit l'objet dont le nom est "radar01"
* "Armurerie" peut rapporter 1 pt au camp qui détruira l'objet dont l'id est "456218547"

## ACTION

### Principe
Le type __"ACTION"__ définit une action -dans le menu contextuel- rattachée à un objet de la map: l'exécution de l'action valide l'objectif.

### Paramètres spécifiques

Il y a 2 paramètres spécifiques: [..., "nom_objet", "nom_action1"]

* "nom_objet": nom ou id de l'objet auquel l'action sera rattachée (défini dans l'éditeur) avec une proximité requise de __3 m__ .
* "nom_action": texte affiché dans le menu contextuel permettant d'effectuer l'action

### Exemples

```
[ "Détruire les données", 5, "BLUEFOR_REDFOR", "ACTION", "ordi_portable", "Détruire le disque"] call ofcra_fn_add_objective;
```

Ci-dessus 1 objectif:
* "Détruire les données" peut rapporter 5 pts au camp qui exécutera en premier l'action contextuelle "Détruire le disque" qui est disponible à une distance de 3m de l'objet "ordi_portable" 

## TRIGGER

### Principe
Le type __"TRIGGER"__ définit 2 actions -dans le menu contextuel- rattachées à un objet de la map: ces 2 actions permettent aux 2 camps de basculer un objet dans 2 états différents: un camp peut être chargé de couper la lumière dans une ville tandis que l'autre doit maintenir la lumiere allumée. Un camp disposera donc de l'action "Éteindre la lumière", tandis que l'autre "Allumer la lumière", et peu importe le nombre de changements d'état de la lumière durant la partie, l'objectif ne considère que l'état à la fin de la mission.

_Note: ce type d'objectif n'a de sens que pour un objectif commun BLUEFOR_REDFOR._

### Paramètres spécifiques

Il y a 4 paramètres spécifiques: [..., "nom_objet", "nom_action1", "nom_action2", "camp_gagnant_par_défaut"]

* "nom_objet": nom ou id de l'objet auquel l'action sera rattachée (défini dans l'éditeur) avec une proximité requise de __3 m__ .
* "nom_action1": texte affiché dans le menu contextuel au démarrage de la mission et devant être exécuté par le "camp_démarrage"
* "nom_action2": texte affiché dans le menu contextuel une fois que l'action "nom_action1" a été exécutée
* "camp_gagnant_par_défaut": valeur parmi {"BLUEFOR"|"REDFOR"}, indiquant le camp qui gagne l'objectif si aucune action n'est exécutée.

### Exemples

```
[ "Alimentation électrique", 3, "BLUEFOR_REDFOR", "TRIGGER", "4567815433435", "Couper le réseau", "Rétablir le réseau", "BLUEFOR"] call ofcra_fn_add_objective;
```

Ci-dessus 1 objectifs:
* "Alimentation électrique" peut rapporter 3 pts au camp qui exécutera en dernier son action, sachant qu'au démarrage de la mission, c'est BLUEFOR qui gagne par défaut, REDFOR doit tenter d'exécuter l'action "Couper le réseau" sur l'objet "4567815433435" (imaginons un transformateur de quartier), et si REDFOR réussie à exécuter son action, ce sera alors au tour de BLUEFOR de devoir exécuter "Rétablir le réseau" pour gagner. Le gagnant sera donc le dernier camp à avoir exécuté son action.

## SURVIVOR

### Principe
Le type __"SURVIVOR"__ définit un objectif sur le nombre d'unités survivantes à la fin de la mission.

### Paramètres spécifiques

Il y a 2 paramètres spécifiques: [..., "mode", nb_valeur]

* "mode": valeur parmi {"DIFF"|"NUM"}, "DIFF" veut dire que le nombre d'unités survivantes doit être supérieur en nombre de _nb_valeur_ par rapport au camp adversaire, "NUM" indique que le nombre total d'unités doit etre superieur à _nb_valeur_ en absolu.
* nb_valeur: nombre entier

### Exemples

```
[ "Survivants", 1, "REDFOR", "SURVIVOR", "NUM", 1] call ofcra_fn_add_objective; 
[ "Rescapés", 1, "BLUEFOR_REDFOR", "SURVIVOR", "DIFF", 2] call ofcra_fn_add_objective;
```

Ci-dessus 2 objectifs:
* "Survivants" peut rapporter 1 pt au camp REDFOR si au moins 1 unité est survivante à la fin de la mission
* "Rescapés" peut rapporter 1 pt au camp qui aura au moins 2 unités survivantes de plus par rapport à l'autre camp à la fin de la mission. 





