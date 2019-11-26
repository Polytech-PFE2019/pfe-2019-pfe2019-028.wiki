Notre système est composé de 4 services :
- Path
- Task/Tree
- Device/Territory 
- RDF/SPARQL

![](https://github.com/Polytech-PFE2019/pfe-2019-pfe2019-028/blob/master/wiki_images/global_architecture.png)

## Path
Ce service est dédié à la représentation des chemins de tâches extraits depuis l'arbre de tâches. Il permet de calculer les différents chemins de tâche possible à partir de la représentation du CTT disponible dans le service _Task/Tree_. Il offre une interface permettant de faire des opérations sur les chemins ne modifiant pas leur contenu (ex : zoom). Il est également appelé depuis le service _Task/Tree_ à la suite d'opérations modifiant la structure de l'arbre afin d'assurer la cohérence des deux représentations de ce dernier. Les opérations ne modifiant que le contenu du CTT (ex : changement du dispositif d'une tâche) n'ont pas besoin d'être propagées sur les chemins puisque ces derniers font des références sur les tâches. Cependant, _Task/Tree_ appel le service _Path_ lors de telles opérations afin de récupérer les warnings relatifs aux chemins (cf. diagrammes de séquence, section Architecture) (ex : détecter la redondance d'un changement de dispositif : smartphone - tablette - smartphone - tablette)

## Task/Tree
Ce service sert à représenter les tâches du CTT sous la forme d'objets Java pouvant être facilement manipulés (affichage client, etc.). Il permet notamment de faire des opérations sur l'arbre (ex : zoom sur un sous-arbre). Ce service est aussi appelé lors de modifications structurelles (ex : ajout d'une tâche) et non structurelles (ex : modification du dispositif d'une tâche) depuis le service _Task/Tree_. Les tâches contiennent l'ensemble de leurs sous-tâches. Ainsi, on dispose d'une représentation Java de la totalité du CTT. Chaque tâche référence un ensemble de dispositifs et pour chacun d'entre eux un territoire associé.  

## Device/Territory
Représentation des dispositifs et des territoires associés à chacun. Le device est une aggregate root par laquelle les tâches accèdent aux territoires auxquels elles ont été associées. 

## RDF/SPARQL 
Représentation RDF du CTT. Ce service permet d'appliquer les règles SPARQL de répartition et participe à la fabrication de certains warnings. Lors de l'application d'une règle de répartition, il va appeler le service _Device/Territory_ pour avoir l'ensemble des dispositifs disponibles. Un appel à ce même service sera aussi fait d'une requête de changement de dispositif pour une tâche afin de vérifier que le dispositif existe bien. Enfin, le service _RDF/SPARQL_ est celui qui garantit la cohérence des deux représentations du CTT en faisant des appels sur les services _Task/Tree_ et _Path_ lors de modifications structurelles et des appels au premier seulement lors de modifications non structurelles.

## Warnings

Notre système va générer des warnings à chaque appel afin d'avertir le client des conséquences de ses actions en termes métier. Les warnings sont envoyé en retour d'un appel au système. Ils sont calculés dans différents services de l'application:
- service _Task/Tree_
- service _RDF/SPARQL_
- service _Path_

Les warnings sont de plusieurs types:
- Alternance de mêmes dispositifs
- Partage d'une tâche entre plusieurs chemins rendant sa modification conséquente
- Nombre de territoires élevé sur un même dispositif. 

## Ports

Service | Port
--- | ---
Path | 8081
Task/Tree | 8083
Device/Territory | 8080
RDF/SPARQL | 8082