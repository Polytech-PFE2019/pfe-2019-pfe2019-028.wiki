Notre système est composé de 4 services :
- Path
- Task/Tree
- Device/Territory 
- RDF/SPARQL

## Path
Ce service est dédié à la représentation des chemins de tâches extraits depuis l'arbre de tâches. Il permet de calculer les différents chemins de tâche possible à partir de la représentation du CTT disponible dans le service _Task/Tree_. Il offre une interface permettant de faire des opérations sur les chemins ne modifiant pas leur contenu (ex : zoom). Il est également appelé depuis le service _Task/Tree_ à la suite d'opérations modifiant la structure de l'arbre afin d'assurer la cohérence des de ses deux représentations. Les opérations ne modifiant que le contenu du CTT (ex : changement du dispositif d'une tâche) n'ont pas besoin d'être propagées sur les chemins puisque ces derniers font des références sur les tâches. Enfin, le service _Path_ est chargé du calcul d'une partie des warnings (cf. section Warnings) (ex : détecter la redondance d'un changement de dispositif : smartphone - tablette - smartphone - tablette)

## Task/Tree
Ce service sert à représenter les tâches du CTT sous la forme d'objets Java pouvant être facilement manipulés (affichage client, etc.). Il permet notamment de faire des opérations sur l'arbre (ex : zoom sur un sous-arbre). Ce service est aussi appelé lors de la modification du CTT RDF afin d'assurer la cohérence entre les deux représentations de l'arbre. (cf. diagrammes de séquence ci-dessous). Enfin il calcule une partie des warnings

## Tree
Représentation de l'arbre de tâches, application des règles 

## Device
Représentation des dispositifs