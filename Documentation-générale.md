## Introduction


PME2022 est un logiciel de gestion d'entreprise et des ressources humaines. Il est en anglais et est à destination des petites et moyennes entreprises. L'utilisateur (le/la RH d'une entreprise par exemple ) peut interagir avec les différentes fonctionnalités du logiciel via une interface en ligne de commandes claire et simple.\
Voici la **liste des fonctionnalités** présentes :

- Création d'une entreprise en déclarant son nom et son chiffre d'affaires.
- Modification du nom et du chiffre d'affaires de l'entreprise.
- Recrutement d'un employé ou un cadre à l'entreprise.
- Licenciement d'un employé ou d'un cadre de l'entreprise.
- Changement du nom d'une personne de l'entreprise.
- Modification du grade d'un cadre de l'entreprise.
- Modification du salaire d'un employé ou d'un cadre de l'entreprise.
- Affichage de tous les collaborateurs de l'entreprise, ou seulement de ceux ayant le statut de cadre, ou encore de ceux ayant un statut d'employé basique.
- Affichage d'informations diverses sur les salaires des employés et cadres de l'entreprise.
- Enregistrement des informations sur l'entreprise et ses collaborateurs dans un fichier.
- Quitter l'application.

Par défaut, un collaborateur a un salaire mensuel de base correspondant à son age\*100.Pour les cadres, ce salaire sera majoré par une prime correspondant à son grade.

Ce logiciel, développé en Kotlin, comporte plusieurs classes qui sont detaillées dans ce **diagramme de classe** ci-dessous.

[Voir le diagramme de classe](Diagramme%20Classe)

Nous verrons dans un premier temps les **différentes classes et leurs fonctions**, puis nous verrons **un exemple d'utilisation du logiciel** et enfin nous **conclurons et décrirons certaines possibilités d'améliorations et de continuités** de ce logiciel.

_Cliquez sur les liens pour voir la documentation._

## Les différentes classes et leurs fonctions

### Les classes liées aux collaborateurs :

[Voir les classes liées aux collaborateurs](Classe%20Person%20+%20Employee%20+%20Executive)

### La classe Company :

[Voir la classe Company](Class%20Company)

### La classe ConsoleInterface et le point d'entrée de l'application (Main)

[Voir la classe ConsoleInterface et le point d'entrée](Class%20ConsoleInterface)

### Les classes Tests :

[Voir les classes de tests](Class%20Tests)

## Exemple d'utilisation de la CLI (interface en ligne de commande)

Ce section présente un exemple d'utilisation de la CLI où toutes les fonctionnalités seront mises en exergue.

### Lancement du programme et création d'une entreprise

![ex1](uploads/2bf93a89069e6aacb39ff4f0a022a0cc/ex1.png)

### Modification de son nom et de son chiffre d'affaires

![ex2](uploads/7682e9b004d259d34a37b1563a8b55f0/ex2.png) \
![ex3](uploads/ef8e7cf10f512a7e2a085d9c7ceaa618/ex3.png) \
![ex9](uploads/0053658cfa70712fdcd96c73f6c31799/ex9.png)

### Recrutement de deux employés et de deux cadres.

- Deux employés : \
  ![ex5](uploads/f7fe34b4fb097b842e6c0fba48d5bc5f/ex5.png)\
  ![ex6](uploads/70e98986b634a1a1bb159095ec23e3ed/ex6.png)
- Deux cadres : \
  ![ex7](uploads/a4fe886f387a4ee17e4eee9d7e3f7e10/ex7.png)\
  ![ex8](uploads/b6f8dec3eff31daf0f3b120454a0235a/ex8.png)\
  ![notrecruitable](uploads/c4f5432fc6689e476732ba718aac213f/notrecruitable.png)

### Modification du prénom d'un de nos cadres et du nom d'un de nos employés:

![ex10](uploads/41352909378c393632c5b794c51093c8/ex10.png)\
![ex11](uploads/cd20ffed1e917771feeec17a74e1ca24/ex11.png)

### Augmentation du grade d'un de nos cadres :

![ex12](uploads/eff24baf520ce83ed363b6b7ddb0f947/ex12.png)

### Affichage des collaborateurs et des salaires:

\-Affichage des employés uniquement:\
![ex13](uploads/b71b5bbea2787b4af5cb6a0b3c737669/ex13.png) \
\-Affichage des cadres uniquement\
![ex14](uploads/8562bb1c0ca443e801f0c1b0465d1231/ex14.png) \
\-Affichage de tous les collaborateurs:\
![ex15](uploads/a7b7a2ed26ff397183c37da878ecb00e/ex15.png) \
\-Affichage des salaires:\
![ex16](uploads/b76f52c781a36ccb7ec1ccded135ca2a/ex16.png) 

### Licenciement d'un collaborateur :

![ex17](uploads/a0b76ac0b24a33eb431f50c6db9df541/ex17.png)\
![ex18](uploads/6ca85f19463f0987acf7c5345f2bd4d7/ex18.png)

### Augmentation de salaire pour un cadre et un employé :

![increase1](uploads/66b039f4012cd595c3b9f4e9e950eba5/increase1.png)
![increase2](uploads/591059eca21b5bde246c63e8cf630a60/increase2.png)
![ex22](uploads/bd5877669a5ba20cb23cf8974aae0ab5/ex22.png)

La fonction d'augmentation de salaires prends en charge les mauvais cas comme toutes les autres fonctions (si l'on cherche à recruter un enfant par exemple.) Voici deux exemples :\
![ex23](uploads/870adb1368e5f4efb5cd4c6392c2f473/ex23.png)\
![ex24](uploads/2afdc49ac38dff2f0eda12e5db2369fd/ex24.png)

### Sauvegarder les données en JSON :

Notre utilisateur peut enregistrer dans un fichier json ses données (le nom de l'entreprise, son chiffre d'affaires, la liste des employés et les salaires etc) formatées en json, ce qui peut être très utile. <br>

![json1](uploads/0995397c4fb907c8d353302be3c6cefa/json1.png)
<br>
Le fichier .json est enregistré à la racine du dossier du projet. Il est identifiable par le nom de l'entreprise suivi de la date du jour. Lorsqu'un utilisateur réenregistre lors du même session/ le même jour ses données, le nouvel enregistrement écrasera l'ancien. S'il enregistre des données un autre jour, un nouveau fichier sera crée.<br>
![json2](uploads/7ea9fe78179907033e041fd164cb2b75/json2.png)<br>
Voici le contenu de notre fichier json, le tout va tenir dans la même ligne, ici, j'ai fait des retours à la ligne simplement pour la visibilité: 
<br>
![json3](uploads/cb1739da20baec8d1d3ee8989a4231d2/json3.png)<br>

### Quitter l'application:

Dans le menu général, il suffit d'indiquer le chiffre 10:\
![ex25](uploads/940c0eaec8eb984b47cd73ac12404f22/ex25.png)

## Conclusion

Ce logiciel a été conçu de sorte à être amélioré. Le code a été organisé pour qu'il soit maintenable et pour qu'il puisse évoluer facilement. Dans la logique métier, cette première version comporte pleins de fonctionnalités de bases qu'on pourrait étendre et ajouter pleins d'options et d'affichage d'informations pour l'utilisateur. <br> <br>
Dans le futur, on pourrait envisager une interface graphique, la possibilité d'enregistrer et gérer plusieurs entreprises ou encore rajouter la date de recrutement et une ancienneté pour chaque employé. On pourrait définir des catégories (service marketing, commercial, R&D) et afficher des informations selon ces catégories. 