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

![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/2c6d5b58-d03f-440e-a504-92a78db41aea)

### Modification de son nom et de son chiffre d'affaires

![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/0a3f31a7-e186-4fb2-8f32-298b801c2aa0) \
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/35b90cbe-9f19-46b1-836f-951a9dcc42e0) \
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/414c48c9-179e-4b69-8956-8d7ec42b5909)

### Recrutement de deux employés et de deux cadres.

- Deux employés : \
  ![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/bd5035ef-b7e5-4ee3-a838-8b292b17c041)\
  ![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/2cf16c88-c17f-4870-bf7f-dfc412078ed5)
- Deux cadres : \
  ![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/952ae3ab-a74b-4000-b4dc-74cd16c51b64) \
  ![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/b886b6b0-e932-4a21-877b-15c5affd8a69)\
  ![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/09d95b32-1bf1-47db-9c01-86f4948031be)

### Modification du prénom d'un de nos cadres et du nom d'un de nos employés:

![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/8b8406b5-7cc4-40b5-bf15-f80f54b7733d)\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/62312d12-730d-4c5e-bc72-a4410b70324f)

### Augmentation du grade d'un de nos cadres :

![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/130f16e1-87c0-4066-a844-b65c770f8f47)

### Affichage des collaborateurs et des salaires:

\-Affichage des employés uniquement:\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/896771a4-e542-455f-bb99-fed922576fb9) \
\-Affichage des cadres uniquement\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/46650e8f-b002-41a9-bc3b-d9815002968d) \
\-Affichage de tous les collaborateurs:\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/e425d56a-a7b6-4099-8da2-7d29eb433213) \
\-Affichage des salaires:\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/101782cf-cd6c-4d5a-80d6-82c90bef4ae5)

### Licenciement d'un collaborateur :

![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/ef9e5a7b-545e-42aa-9d3d-e06574a2cbe1)\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/b30fbf21-841b-4c38-ad7b-2fd1ab57b565)

### Augmentation de salaire pour un cadre et un employé :

![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/553e4bac-16a8-4d5d-b653-7fa748f9a6cc)
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/ba23613f-f45b-41e4-9976-b61f55b9e736)
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/6bc09784-ded1-4a33-8666-915ba1289999)

La fonction d'augmentation de salaires prends en charge les mauvais cas comme toutes les autres fonctions (si l'on cherche à recruter un enfant par exemple.) Voici deux exemples :\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/6e0b91fe-e1da-4372-8ead-1157c47ad940)\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/e4c53796-697c-4645-83c7-813b607f5653)

### Sauvegarder les données en JSON :

Notre utilisateur peut enregistrer dans un fichier json ses données (le nom de l'entreprise, son chiffre d'affaires, la liste des employés et les salaires etc) formatées en json, ce qui peut être très utile. <br>

![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/50b915eb-1b63-47a4-9609-44f93808e2b2)
<br>
Le fichier .json est enregistré à la racine du dossier du projet. Il est identifiable par le nom de l'entreprise suivi de la date du jour. Lorsqu'un utilisateur réenregistre lors du même session/ le même jour ses données, le nouvel enregistrement écrasera l'ancien. S'il enregistre des données un autre jour, un nouveau fichier sera crée.<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/4004df0a-72d3-43e3-8e94-2e36c04c1c51)<br>
Voici le contenu de notre fichier json, le tout va tenir dans la même ligne, ici, j'ai fait des retours à la ligne simplement pour la visibilité: 
<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/e8bdbccf-099d-4f10-9949-c1cce0e72051)<br>

### Quitter l'application:

Dans le menu général, il suffit d'indiquer le chiffre 10:\
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/562f1445-0581-477b-9668-6f2106e1b1f2)

## Conclusion

Ce logiciel a été conçu de sorte à être amélioré. Le code a été organisé pour qu'il soit maintenable et pour qu'il puisse évoluer facilement. Dans la logique métier, cette première version comporte pleins de fonctionnalités de bases qu'on pourrait étendre et ajouter pleins d'options et d'affichage d'informations pour l'utilisateur. <br> <br>
Dans le futur, on pourrait envisager une interface graphique, la possibilité d'enregistrer et gérer plusieurs entreprises ou encore rajouter la date de recrutement et une ancienneté pour chaque employé. On pourrait définir des catégories (service marketing, commercial, R&D) et afficher des informations selon ces catégories. 