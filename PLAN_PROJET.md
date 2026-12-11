# PLAN DE RÉALISATION DU PROJET

## Projet
Conception et mise en œuvre d'un système de supervision industrielle multiposte d'une cuve de stockage avec pompage automatisé.

## Objectif général

Concevoir, programmer, configurer et tester un système automatisé supervisé permettant le contrôle d'une cuve de stockage, tout en étudiant les échanges de données entre plusieurs postes de supervision.

## Organisation des modules

### MODULE 01 — Analyse fonctionnelle
- Présentation du procédé.
- Identification des équipements.
- Description des modes de fonctionnement.
- Définition des séquences de fonctionnement.
- Identification des conditions de sécurité.

### MODULE 02 — Cahier des charges fonctionnel
- Définition des besoins.
- Définition des fonctions principales et contraintes.
- Définition des exigences de fonctionnement.
- Définition des critères de validation.

### MODULE 03 — Architecture matérielle
- Identification des équipements d'automatisme.
- Étude de l'automate Siemens S7-400.
- Identification des entrées et sorties.
- Définition de l'architecture des postes de supervision.

### MODULE 04 — Architecture logicielle
- Organisation du programme automate.
- Organisation des données.
- Définition des échanges automate-supervision.
- Organisation des projets de supervision.

### MODULE 05 — Préparation de l'environnement de simulation
- Vérification des logiciels Siemens.
- Préparation du poste serveur.
- Préparation du poste client.
- Étude des possibilités de simulation et de communication.

### MODULE 06 — Programmation de l'automate
- Création du projet automate.
- Configuration matérielle.
- Déclaration des variables.
- Programmation des séquences.
- Gestion des défauts et sécurités.
- Tests du programme.

### MODULE 07 — Configuration de la supervision
- Création du projet de supervision.
- Configuration des communications.
- Définition des paramètres généraux.

### MODULE 08 — Variables et communications
- Création des variables externes.
- Association avec les variables automate.
- Vérification des échanges de données.

### MODULE 09 — Conception des écrans
- Vue générale du procédé.
- Représentation de la cuve.
- Commande de la pompe et de la vanne.
- Affichage des mesures et états.
- Navigation entre les écrans.

### MODULE 10 — Poste client
- Préparation du second poste.
- Étude de l'architecture de communication.
- Configuration du poste client selon les possibilités logicielles disponibles.
- Vérification de la cohérence des données affichées.

### MODULE 11 — Gestion des alarmes
- Définition des alarmes.
- Configuration des événements.
- Affichage et acquittement.
- Vérification des alarmes en simulation.

### MODULE 12 — Historisation et courbes
- Définition des variables à archiver.
- Configuration des archives.
- Affichage des courbes de tendance.
- Vérification des données historisées.

### MODULE 13 — Gestion des utilisateurs et des droits
- Création des utilisateurs.
- Définition des rôles.
- Attribution des autorisations.
- Vérification des accès.

### MODULE 14 — Diagnostic et maintenance
- Surveillance des communications.
- Diagnostic des défauts.
- Analyse des pertes de communication.
- Étude des dysfonctionnements entre postes.

### MODULE 15 — Tests et validation finale
- Élaboration des procédures d'essai.
- Tests fonctionnels.
- Tests des communications.
- Vérification des alarmes et archives.
- Bilan des résultats.
- Documentation finale.

## Méthode de travail

Chaque module sera réalisé selon la démarche suivante :

1. Présentation des objectifs.
2. Explication des notions techniques nécessaires.
3. Réalisation pratique, étape par étape.
4. Vérification des résultats.
5. Documentation des manipulations et observations.
6. Validation du module.
7. Archivage et versionnement avec Git.
8. Synchronisation avec GitHub.

## Règle de progression

Aucun module ne sera considéré comme terminé sans vérification et validation des résultats. Le passage au module suivant se fera après validation du module en cours.
