Cahier des Charges de l’Application "SkillTracker"



1. Introduction

"SkillTracker" est une plateforme permettant aux étudiants en développement web de suivre et documenter leur progression dans l’apprentissage des compétences techniques. L'application intègre une planification d'objectifs, un suivi visuel des progrès, et des quiz pour évaluer les compétences

2. Objectifs
- Permettre aux utilisateurs (étudiants) de suivre leur progression dans l’apprentissage de compétences en développement web, aussi bien sur le back-end que le front-end.
- Offrir une interface intuitive pour la gestion des compétences et des objectifs d’apprentissage.
- Motiver les utilisateurs via des quiz interactifs pour évaluer leurs compétences.
- Utiliser des technologies modernes comme Node.js, npm et SQLite et React.

3. Technologies Utilisées
- Back-End : Node.js, Express.js, SQLite.
- Front-End : React, CSS (ou framework CSS au choix).
- Base de données : SQLite pour stocker les compétences, les objectifs et les résultats des quiz.
- API REST : Gestion des compétences, objectifs et quiz.
  
4. Installation
  4.1 Cloner le dépôt: 

      Dans le Terminal:
      git clone : https://github.com/ChrisTy-015/SkillTracker.git
      cd (nomdudossier)
  
  4.2 Installation de Express: 
      
      npm install express 

  4.3 Démarrage du Server 

      node (server.js)

 5. Architecture des Routes API

- Tâches 
 - POST /tasks : Ajouter une nouvelle tâche à un objectif.
 - GET /tasks : Récupérer toutes les tâches.
 - PUT /tasks/:id : Mettre à jour une tâche (statut, description, etc.).
 - DELETE /tasks/:id : Supprimer une tâche.

- Objectifs
  - `POST /goals` : Ajouter un objectif lié à une compétence.
  - `GET /goals` : Voir les objectifs planifiés.
  - `PUT /goals/:id` : Marquer un objectif comme atteint.
  - `DELETE /goals/:id` : Supprimer un objectif.



6. Base de Données (SQLite)
La base de données gérera les informations suivantes :
- Users : Informations utilisateur (nom, email).
- Tasks:  Ensemble de Taches.
- Goals : Objectifs associés aux compétences.

7. Interface Utilisateur (Front-End avec React)

 7.1 Suivi des Compétences
- Tableau de bord : Liste de toutes les compétences avec des barres de progression.
- Formulaire d’ajout : Un formulaire pour permettre à l’utilisateur d’ajouter une compétence et un objectif d’apprentissage.

 7.2 Gestion des Taches
- Vue des Taches : Un panneau où l’utilisateur peut voir ses Taches d’apprentissage avec les échéances associées.
- Notifications : Un rappel visuel indiquant les objectifs à atteindre.


8. Structure du Projet et Gestion du Code
- Création d’un repo GitHub public : Le code sera versionné sur GitHub, avec une branche `main` et des sous-branches pour chaque fonctionnalité majeure.
- Wiki pour la documentation : Utiliser la section Wiki pour documenter les spécifications et les fonctionnalités de l’application.

9. Livrables
- Version MVP : Une première version fonctionnelle avec la gestion des compétences et des objectifs.
- Version étendue: Ajout des quiz interactifs et de la visualisation avancée des progrès (graphiques, historiques).

10. Plan de Développement
- Étape 1 : Mise en place de l’API REST avec Node.js et Express (compétences, objectifs).
- Étape 2 : Création de la base de données SQLite pour gérer les compétences et les objectifs.
- Étape 3 : Développement du front-end avec React.
- Étape 4 : Ajout des fonctionnalités avancées (quiz, visualisation des progrès).
  
11. Tests et Validation
- Tests unitaires : Pour chaque fonctionnalité majeure (ajout de compétence, mise à jour des objectifs, soumission de quiz).
- Tests d’intégration : Vérifier que l’API et le front-end interagissent correctement.

 Conclusion
Le projet "SkillTracker" offre aux étudiants un outil puissant et interactif pour suivre leur progression dans l’apprentissage du développement web, tout en leur permettant de renforcer leurs compétences techniques sur des technologies modernes comme Node.js et React.