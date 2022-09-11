# Bienvenue sur la documentation de Learn@Home

Learn@Home est une application qui met en relation des enfants en difficulté scolaire avec des enseignants bénévoles. Projet 10 de la formation OpenClassrooms "Développeur Front End", dans lequel je dois me mettre dans la peau du chef de projet et définir les besoins de l'application.

A partir des besoins du client, définis lors d'une première réunion, j'ai créé une [documentation Github](https://github.com/Abdel-Kader59/Learn-Home/wiki) contenant pour chaque page de l'application : l'objectif de la page, les questions que je dois préciser avec le client, les composants essentiels qui doivent être développés, des user stories et un diagramme cas d'usage (réalisés avec [Draw.io](https://app.diagrams.net/)).

J'ai également réalisé avec [Figma](https://www.figma.com/) une première ébauche d'une maquette dynamique. Enfin, j'ai d'ors et déjà commencé à remplir un [projet Github](https://github.com/users/Abdel-Kader59/projects/5) (Kanban) avec les principales tâches à réaliser.

**Documentation**

* [Home](https://github.com/Abdel-Kader59/Learn-Home/wiki) ([organisation application](https://github.com/Abdel-Kader59/Learn-Home/wiki#organisation-application) | [stack technique](https://github.com/Abdel-Kader59/Learn-Home/wiki#stack-technique))
* Pages de l'application : [Connection](https://github.com/Abdel-Kader59/Learn-Home/wiki/Page-de-connection) | [Tableau de bord](https://github.com/Abdel-Kader59/Learn-Home/wiki/Page-tableau-de-bord) | [Tâches](https://github.com/Abdel-Kader59/Learn-Home/wiki/Page-tableau-de-bord) | [Chat](https://github.com/Abdel-Kader59/Learn-Home/wiki/Page-tableau-de-bord) | [Calendrier](https://github.com/Abdel-Kader59/Learn-Home/wiki/Page-tableau-de-bord)

**Liens utiles :**
* [Repositorie Github](https://github.com/Abdel-Kader59/Learn-Home)
* [Maquette de l'application](https://www.figma.com/file/OoVuK8vRvS0HHUoaQsfQI9/Learn%40Home)
* [Kanban du projet](https://github.com/users/Abdel-Kader59/projects/5)

# Organisation application
![asset drawio](https://user-images.githubusercontent.com/90103156/189528455-a69ef1d4-34e3-41c0-843b-faf21b138618.png)

L'application se compose pour l'instant d'une [Page de connection](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-de-connection) menant à un [tableau de bord](https://github.com/Abdel-Kader59/Learn-Home/wiki/tableau-de-bord). Une sidebar permet ensuite de naviguer entre le tableau de bord, un [calendrier](https://github.com/Abdel-Kader59/Learn-Home/wiki/tableau-de-bord), la [La liste des tâches](https://github.com/Abdel-Kader59/Learn-Home/wiki/tableau-de-bord) et le [messagerie instantanée](https://github.com/Abdel-Kader59/Learn-Home/wiki/tableau-de-bord) (chat). Deux types d'utilisateurs sont possibles, enseignants ou apprenants, les utilisateurs non enregistrés n'ont pas accès à l'application au delà de la page de connection.

# stack technique

Une première proposition de stack, à discuter avec le client en fonction du budget et des exigences en termes de fiabilité / disponibilité.

_Front end_ : Application React, possibilité de passer mobile facilement via React native, technologie moderne et facile de recruter. Je recommanderais TypeScript ou ReScript, pour un code plus fiable et maintenable. Tailwind CSS (et UI ?) pour le style. GraphQL pour communiquer avec le back end sans fetch toute l'API et typer statiquement les requêtes.

_Back end_ : Simple API qui va gérer plusieurs tables de la DB : utilisateurs (avec son profil, ses contacts, etc), tâches, événements... Relativement simple, peut-être fait dans la technologie qui plait le plus aux devs déjà dans l'équipe et sur laquelle on peut recruter facilement.

_Back end chat_ : Application Elixir pour profiter de la haute disponibilité et de la fiabilité de la VW BEAM de Erlang dans un langage moderne et une syntaxe Ruby-like. Potentiellement utiliser Phoenix / Phoenix Liveview pour le rendu.

_Database_ : PostGreSQL si Elixir. Stocke les données des deux back ends.