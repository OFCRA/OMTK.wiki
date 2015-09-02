# Fiche du module

* nom/répertoire: kill_logger
* objectif: logguer les HIT
* paramétrable: non
* comportement par défaut: loggue les HIT dans le fichier RPT du serveur

Les lignes dans le RPT sont préfixées par __[OFCRA] KILL:__ ou __[OFCRA] HIT:__

Ex:
```
[OFCRA] HIT: 'un_joueur' est blesse par 'un_autre_joueur'"
[OFCRA] KILL: 'un_joueur' est tue par 'un_autre_joueur'"
```
	