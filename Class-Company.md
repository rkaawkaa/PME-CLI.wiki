Ce document présente la classe Company.

Celle-ci contient la majorité des méthodes liées aux fonctionnalités du logiciel. (ajout d'un employé, afficher les salaires...)

Les fonctions modifyName et modifyTurnOver permettent de modifier le nom et le chiffre d'affaires de l'entreprise et de renvoyer un message à l'utilisateur lui fournissant des informations utiles. Pour voir ces messages, rendez-vous à la section "Exemple d'utilisation de la CLI" sur la page [Documentation générale](Documentation générale). <br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/f35ea65e-cb05-432f-bcff-75c22b26ae8b)
<br>
Les fonctions displayExecutives, displayEmployees et displayEveryWorkers permettent respectivement d'afficher à l'utilisateur tous les cadres, tous les employés et tous les collaborateurs de la boite. La fonction displaySalaries donnent des informations sur les salaires de l'entreprise. Encore une fois, pour une demonstration, voir la section d'exemple d'utilisation.<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/066c89a9-35e1-4f8d-a2c3-62486b8ff4bd)<br>

La fonction hireEmployee fonctionne aussi bien pour recruter un employé qu'un cadre. Elle ajoute l'employé à la liste des employés (un mutableSet) de l'entreprise si celui-ci n'y est pas déjà et si celui-ci est en âge de travailler.CF la classe Employee [Voir la classe Employee](Classe%20Person%20+%20Employee%20+%20Executive)<br>![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/e7741c0f-7585-497d-bafc-1b25b36bfc22)
<br>
La fonction fireEmployee fonctionne similairement à la fonction hireEmployee. Elle vérifie simplement que l'employé que l'on veut congédier est bien dans la liste des employés de l'entreprise.
<br>
![image](https://github.com/rkaawkaa/PME-CLI/assets/88223901/44a34008-03ff-43f7-9794-e6e2f0feeaae)