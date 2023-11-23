## General
Ce document présente les trois classes et leurs fonctions. 

**La classe Person** est une classe **abstraite** car on ne veut pas pouvoir instancier de personnes dans ce logiciel mais uniquement des employés ou des cadres. Le but de la classe Person est de permettre aux **classes Employee et Executives d'hériter** de celles-ci. **Précisement, la classe Employee hérite de Person et la classe Executive hérite de Employee.**<br><br>
Les fonctions toString des 3 classes ont été surchargées pour renvoyer des messages plus claires et qui vont dépendre de la situation des personnes. Il y'a un message d'informations conditionnelles.(en fonction de leur âge, leur employabilité, leur grade...)<br>

Nous avons définis des fonctions de récupérations de noms et de prénoms ainsi que de changement de noms et de prénoms dans la classe Person pour que celles-ci soient héritées les deux classes Employee et Executive pour permettre à l'utilisateur de modifier le nom et prénom d'un employé ainsi que pour pouvoir lui afficher les informations sur ses collaborateurs. <br>
En effet, les attributs de ces classes sont en protected donc il a fallu écrire nous-mêmes les getters et setters. Seule l'attribut Grade de la classe Executive est en private car c'est une classe finale. <br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/f4065c84-fc9d-40fb-bd2a-fd4456596e2d)
<br>

## Classe Employee
Pour la classe **Employee**, par défaut, un employé ou un cadre n'ont pas d'employeur. C'est seulement au moment du recrutement (fonction hireEmployee de la classe Company )par une entreprise que ceux-ci ont un employeur. <br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/11a95aa5-e755-4925-8ecc-0a9ae6c482e8)<br>
Fonction de la classe Employee:<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/f905578b-8b0e-4952-ab3a-0b8a66b9cd26)<br>
Lors de la fonction hireEmployee:<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/f39dee8e-3d65-4516-8149-983db92e4700)<br>

A l'instanciation d'un employé ou d'un cadre (avant qu'une entreprise ne veuille le recruter), nous vérifions si celui-ci est en âge légale de travailler ou non. 
<br>![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/2a9e1874-28df-438d-86e6-6a983c97dd43)<br>
S'il a plus que 16 ans et peut travailler, nous calculons son salaire de base. 
Lors de l'exécution de la fonction hireEmployee de la classe Company, nous vérifions que le bool isRecruitable soit égal à true. Si ce n'est pas le cas, la personne ne pourra pas être recruté et un message d'informations s'affichera à l'utilisateur. <br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/6228c718-5b30-4dd0-ad4d-362fc0ec188d)<br>
<br>

Dans le cahier des charges, il était indiqué que le logiciel ne devait permettre que l'augmentation de salaires d'un employé. Ainsi, si nous essayons de lui attributer un salaire plus bas, le logiciel renvoie un message d'erreur. 
<br>![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/f41b4f7b-4c9e-4768-b79c-d5c6154bc6dc)
<br>![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/c9442d92-035b-4679-989c-6686f39a7710)
<br>![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/75ec1ca6-4855-4d6e-9527-29ecf223a195)
<br>

## Classe Executive 

Pour un cadre, il est possible de changer son grade et donc de changer son salaire total. Si le cadre est trop jeune, il ne peut pas avoir un grade valide.
<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/8bbe6d5e-c791-4d07-b93e-4f597afcd9c2)
<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/640d6a81-1abf-4bea-8e8f-353de238855d)


