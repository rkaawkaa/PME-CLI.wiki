Ce document présente les fonctions de la classe ConsoleInterface. Elle définit toutes les fonctions nécessaires au bon fonctionnement de l'interface en ligne de commandes. 
Il présente également le point d'entrée de l'application. 

## Le point d'entrée de notre application
Lorsque notre application se lance, la fonction main va instancier un objet de classe CLI pour lancer ensuite sa fonction Welcoming qui accueille simplement l'utilisateur, avant de lui demander d'enregistrer son entreprise dans le logiciel et d'afficher ensuite à l'utilisateur le menu des différentes fonctionnalités associées à son entreprise nouvellement enregistré. 

## Classe ConsoleInterface

Comme indiqué ci-dessus, les fonctions Welcoming et createCompany sont lancées automatiquement à l'ouverture de l'application. Ensuite, le menu est affiché via la fonction displayMenu();
<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/6ec47413-0ca6-46a6-b7b3-c3f3c405ad15)<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/31d6a0fe-8e3f-46f5-b6a4-1a0f4bd7e8c8)<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/7562d81b-92aa-4ac3-90a8-66242c7bfb9f)<br>
L'utilisateur va renseigner son choix en tapant le numéro associé. A chacun de ses choix est associée une fonction qui se lance et qui permet d'effectuer l'action voulu par l'utilisateur. Une fois que cette action est terminée, nous revenons au menu principal.<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/ae536758-4b3b-45fe-aed6-e255ae9f11c0)
<br>
L'affichage du menu ne se fait qu'après 1.5secondes, car à la fin d'une action, souvent un message est affichée à l'utilisateur et ce délai va permettre à notre utilisateur de lire le message.
<br>

Pour certains choix, on va demander à l'utilisateur des informations complémentaires qu'on va récupérer grâce aux fonctions readline et qu'on utilisera pour appeler nos différentes fonctions de nos classes de collaborateurs ou de la classe Company présentées ici :[Classes collaborateurs](Classe%20Person%20+%20Employee%20+%20Executive) et [Classe company](Class Company) <br>

Voici un exemple pour la modification du nom ou du chiffre d'affaires de l'entreprise:<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/9a43a307-962a-4a06-b8a7-62b6a50bc4fd)
<br>
Dans tous les cas, les fonctions qui se lancent à partir des choix de notre utilisateur dans le menu général vont elles-mêmes appelées les fonctions de nos classes Company et Collaborateurs.
<br>
Par exemple, la fonction recruitEmployee qui gère l'action liée au recrutement d'un employé va appeler la fonction hireEmployee de la classe Company.<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/d6ba2819-7b46-4085-b7d8-e3965a6bc11a)
<br>![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/289a8539-65cd-4073-8070-c40948ad6898)






