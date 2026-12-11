# Conception et mise en œuvre d'un système de supervision industrielle multiposte d'une cuve de stockage avec pompage automatisé

## 1. Présentation du projet

Ce projet consiste à concevoir et mettre en œuvre un système de supervision industrielle multiposte destiné au contrôle et à la surveillance d'une installation automatisée de stockage de liquide.

L'installation repose sur un automate programmable Siemens S7-400 chargé de piloter le procédé industriel. Les informations de fonctionnement sont transmises à un système de supervision permettant aux opérateurs de surveiller l'installation, de consulter les états des équipements et d'effectuer les commandes autorisées.

Le projet sera réalisé dans un environnement simulé, sans automate physique.

## 2. Objectifs

- Étudier le fonctionnement du procédé industriel.
- Définir les architectures matérielle, logicielle et réseau.
- Programmer l'automate Siemens S7-400.
- Concevoir les interfaces de supervision.
- Étudier les échanges de données entre l'automate et les postes de supervision.
- Mettre en œuvre les alarmes et l'historisation des données.
- Étudier les mécanismes de communication et de disponibilité d'une architecture multiposte.
- Réaliser des essais et valider le fonctionnement global.

## 3. Procédé industriel étudié

Le procédé comprend notamment :

- Une cuve de stockage.
- Une pompe de remplissage.
- Une vanne de commande.
- Des détecteurs de niveau bas et haut.
- Un transmetteur analogique de niveau.
- Des retours d'état des équipements.
- Des commandes opérateur.
- Des alarmes de fonctionnement et de sécurité.

## 4. Environnement technique

- Automate : Siemens S7-400.
- Ingénierie : TIA Portal V17.
- Supervision : WinCC Advanced V17.
- Simulation : environnement logiciel Siemens disponible.
- Postes de travail : machines virtuelles Windows 10 sous VirtualBox.
- Système hôte : Ubuntu.
- Gestion de versions : Git et GitHub.

**Remarque :** les fonctionnalités de supervision multiposte et les possibilités d'une architecture WinCC Server/Client seront étudiées en tenant compte des éditions logicielles et des licences effectivement disponibles.

## 5. Organisation du projet

Le projet est organisé en modules progressifs :

1. Analyse fonctionnelle.
2. Cahier des charges fonctionnel.
3. Architecture matérielle.
4. Architecture logicielle.
5. Préparation de l'environnement de simulation.
6. Programmation de l'automate.
7. Configuration de la supervision.
8. Création et configuration des variables.
9. Conception des écrans.
10. Mise en place du poste client.
11. Gestion des alarmes.
12. Historisation et courbes de tendance.
13. Gestion des utilisateurs et des droits.
14. Diagnostic et maintenance.
15. Tests et validation finale.

## 6. Gestion documentaire et versionnement

Les documents techniques, les configurations, les résultats des essais et les captures d'écran seront archivés dans le présent dépôt.

Chaque module fera l'objet :
- d'une documentation des manipulations réalisées ;
- d'une présentation des notions techniques étudiées ;
- d'une vérification des résultats ;
- d'une validation avant de passer au module suivant ;
- d'un commit Git et d'une synchronisation avec GitHub.

## 7. État d'avancement

**Statut :** préparation de l'environnement et organisation du projet.
