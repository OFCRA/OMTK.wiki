# Fiche du module

* nom/répertoire: IA_skills
* objectif: abaisser les compétences des unités IA
* paramétrable: oui, dans le fichier _ofcra\IA_skills\main.sqf_
* comportement par défaut: voir les valeurs dans le fichier _ofcra\IA_skills\main.sqf_


# Paramètres

Ce module est paramétrable dans le fichier _ofcra\IA_skills\main.sqf_, en modifiant directement les valeurs compétences (=skills) que permet Arma 3 ([source: wiki Arma3](https://community.bistudio.com/wiki/AI_Sub-skills))


* aimingAccuracy: compétence de visée, affectant:
    * la visée vers les unités
    * la précision dans l'estimation de la distance et le calcul du "zeroing" (= tirer plus haut en fonction de l'éloignement)
    * la compensation de la dispersion de l'arme
    * la compensation du recul de l'arme
    * l'estimation de la certitude avant de faire feu 

* aimingShake: compétence de bougé, affectant la durée pendant laquelle la tenue de l'arme reste ferme et précise
* aimingSpeed: compétence de rapidité du feu, concernant le temps pris pour se tourner vers la cible et  stabiliser la visée
* commanding: compétence de commandement, affectant la rapidité d'échange d'information au sein du groupe sur les menaces détectées.
* courage: compétence de prise de risque, affectant le morale
* general: compétence générale par défaut des autres compétences si pas spécifiées, et affectant la prise de décision
* reloadSpeed: compétence de rapidité de rechargement et changement d'armes
* spotDistance: compétence de détection, affectant la distance de détection auditive et visuelle, et la précision des informations sur la cible
* spotTime: compétence de rapidité sur les réactions au danger, à l'engagement, et à l'observation de menaces.

