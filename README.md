# Stagify

Plateforme web de gestion des stages, développée en équipe de 5 étudiants dans le cours Projet collaboratif (420-567) du DEC Techniques de l'informatique, au Cégep André-Laurendeau, à l'automne 2026.

L'idée : gérer tout le cycle d'un stage au même endroit, de l'offre publiée par un employeur jusqu'au contrat signé, en passant par les candidatures des étudiants et le suivi du gestionnaire de stages du cégep.

## Ce que l'application fait

Trois rôles, chacun avec son tableau de bord :

**Étudiant**
- Consulter les offres de stage et postuler avec son CV (téléversement PDF, CV visible dans l'app)
- Suivre l'état de ses candidatures avec des badges de statut
- Choisir son stage parmi ses candidatures acceptées, ce qui génère le contrat

**Employeur**
- Publier des offres de stage
- Recevoir les candidatures, accepter ou refuser les CV
- Convoquer en entrevue, puis embaucher ou refuser avec un message

**Gestionnaire de stages**
- Superviser les étudiants, les employeurs et les candidatures par session
- Assigner les étudiants à un professeur superviseur
- Consulter les rapports et l'état d'avancement des candidatures
- Générer les contrats de stage en PDF

Le tout avec authentification par JWT, interface bilingue (français/anglais), pagination des longues listes et données de démonstration pour tester les trois rôles.

## Stack

- **Back-end** : Java 25, Spring Boot 4.1, Spring Security + JWT (jjwt), Spring Data JPA, PostgreSQL (H2 pour les tests), iText pour la génération de PDF, Lombok
- **Front-end** : React 19, Vite, React Router, Tailwind CSS 4, i18next, react-pdf
- **Tests** : JUnit / Spring Boot Test côté back, Vitest + Testing Library côté front
- **Outils** : Maven, Docker Compose (PostgreSQL), Git/GitHub avec pull requests et revues de code, Jira pour le suivi des tickets en sprints

## Lancer le projet

Prérequis : Java 25, Node.js, Docker.

```bash
# 1. Base de données PostgreSQL
docker compose up -d

# 2. Back-end (à la racine du repo)
./mvnw spring-boot:run

# 3. Front-end
cd react-vite-project
npm install
npm run dev
```

Les tests : `./mvnw test` pour le back-end, `npm test` dans `react-vite-project` pour le front-end.

## Contexte et équipe

Projet de session réalisé en méthode agile (sprints, daily, revues de code) par l'équipe EQ2 : Hatim Fakhour, Valentin Dimitrov, Alrik Leung, Anthony Small et Daniil Dim.

Je suis membre de l'équipe et j'ai contribué au front-end comme au back-end, entre autres au choix du stage par l'étudiant et aux badges de statut des candidatures, ainsi qu'aux comptes et données de démonstration.

Ce repo est un fork du repo d'équipe [small-anthony/Stagify](https://github.com/small-anthony/Stagify), conservé tel quel pour montrer le projet et l'historique de travail.
