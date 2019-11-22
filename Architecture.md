# Architecture of the system

Notre système est composé de 4 services :
- Path
- Task/Tree
- Device/Territory 
- RDF/SPARQL

## Path
Ce service est dédié à la représentation des chemins de tâches extraits depuis l'arbre de tâches. Il offre une interface permettant de faire des opérations sur les chemins ne modifiant pas leur contenu (ex : zoom). Il est également appelé depuis le service _Task/Tree_ pour la création des chemins lors du chargement du ficher RDF décrivant le CTT ou pour leur modification lors de l'ajout d'une tâche. Les opérations ne modifiant que le contenu du CTT n'ont pas besoin d'être propagées sur les chemins puisque ces derniers font des références sur les tâches. Enfin, le service _Path_ est chargé du calcul d'une partie des warnings (cf. section Warnings) (ex : détecter la redondance d'un changement de dispositif : smartphone - tablette - smartphone - tablette)

## Task/Tree
Ce service sert à représenter les tâches du CTT sous la forme d'objets Java pouvant être facilement manipulés (affichage client, etc.). Il permet notamment de faire des opérations sur l'arbre (ex : zoom sur un sous-arbre).  

## Tree
Représentation de l'arbre de tâches, application des règles 

## Device
Représentation des dispositifs