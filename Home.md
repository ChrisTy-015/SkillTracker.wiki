Cahier des Charges de l’Application "SkillTracker"



1. Introduction
L’application "SkillTracker" a pour but d’aider les étudiants en développement web à suivre et documenter leur acquisition de compétences. Elle permet de planifier des objectifs d’apprentissage, de visualiser les progrès réalisés, et de renforcer les connaissances via des quiz interactifs. Ce projet permet également aux étudiants de mettre en pratique leurs compétences techniques sur Node.js et React.

2. Objectifs
- Permettre aux utilisateurs (étudiants) de suivre leur progression dans l’apprentissage de compétences en développement web, aussi bien sur le back-end que le front-end.
- Offrir une interface intuitive pour la gestion des compétences et des objectifs d’apprentissage.
- Motiver les utilisateurs via des quiz interactifs pour évaluer leurs compétences.
- Utiliser des technologies modernes comme Node.js (back-end) et React (front-end).

3. Technologies Utilisées**
- Back-End : Node.js, Express.js, SQLite.
- Front-End : React, CSS (ou framework CSS au choix).
- Base de données** : SQLite pour stocker les compétences, les objectifs et les résultats des quiz.
- API REST : Gestion des compétences, objectifs et quiz.
  
4. Fonctionnalités Principales

 4.1 Suivi des compétences

- Ajouter une compétence : L’utilisateur peut ajouter des compétences à suivre (ex. : "Maîtriser Express.js", "Apprendre les hooks en React").
- Mise à jour de la progression : Pour chaque compétence, l’utilisateur peut indiquer son niveau d’avancement (débutant, intermédiaire, avancé).
- Suppression d'une compétence : L’utilisateur peut retirer une compétence une fois celle-ci maîtrisée ou non pertinente.

4.2 Planification des objectifs d'apprentissage
- Définir des objectifs : L’utilisateur peut définir des objectifs hebdomadaires ou mensuels (ex. : "Terminer un tutoriel d’Express.js en une semaine").
- Notifications (simulées) : Envoi de rappels à l’utilisateur pour suivre ses objectifs. Les notifications seront simulées avec des setTimeout.
- Suivi des objectifs : Marquer un objectif comme atteint ou en cours.

 4.3 Visualisation des progrès
- Tableau de bord : Interface récapitulative pour visualiser les compétences en cours d’acquisition avec leur niveau d’avancement.
- Graphiques : Affichage sous forme de barres de progression ou graphiques pour rendre la progression plus visuelle.
- Classement des compétences : Organiser les compétences selon leur niveau d'avancement ou les objectifs atteints.

 4.4 Quiz pour évaluer les compétences
- Quiz dynamiques : Génération de quiz en QCM sur des compétences spécifiques (ex. : JavaScript, React, Node.js).
- Résultats des quiz : Les résultats influencent la progression des compétences dans l'application et sont affichés dans un historique personnel.
  
 5. Architecture des Routes API

- Compétences**
  - `POST /skills` : Ajouter une nouvelle compétence.
  - `GET /skills` : Récupérer la liste des compétences de l’utilisateur.
  - `PUT /skills/:id` : Mettre à jour le niveau de progression d'une compétence.
  - `DELETE /skills/:id` : Supprimer une compétence.

- Objectifs
  - `POST /goals` : Ajouter un objectif lié à une compétence.
  - `GET /goals` : Voir les objectifs planifiés.
  - `PUT /goals/:id` : Marquer un objectif comme atteint.
  - `DELETE /goals/:id` : Supprimer un objectif.

- Quiz
  - `POST /quiz/submit` : Soumettre les réponses à un quiz et voir les résultats.
  - `GET /quiz/history` : Récupérer l’historique des résultats de quiz.

6. Base de Données (SQLite)
La base de données gérera les informations suivantes :
- Users : Informations utilisateur (nom, email).
- Skills: Compétences avec leur niveau d’avancement (débutant, intermédiaire, avancé).
- Goals : Objectifs associés aux compétences.
- Quiz Results : Résultats des quiz effectués par les utilisateurs.

7. Interface Utilisateur (Front-End avec React)

 7.1 Suivi des Compétences
- Tableau de bord : Liste de toutes les compétences avec des barres de progression.
- Formulaire d’ajout : Un formulaire pour permettre à l’utilisateur d’ajouter une compétence et un objectif d’apprentissage.

 7.2 Gestion des Objectifs
- Vue des objectifs : Un panneau où l’utilisateur peut voir ses objectifs d’apprentissage avec les échéances associées.
- Notifications : Un rappel visuel indiquant les objectifs à atteindre.

7.3 Quiz
- Questions en QCM : Interface pour répondre aux questions de quiz.
- Historique des résultats : Affichage des résultats obtenus à chaque quiz.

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