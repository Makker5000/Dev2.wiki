**# Cahier des charges 2 : Projet OS - Gestion de Championnat de Formule 1 en C sous Linux**

**## Présentation du projet :**
L’idée du projet est de développer un système de gestion de championnat de Formule 1 incluant la gestion des séances d'essais, qualifications, courses sprint et courses du dimanche, ainsi que le suivi et l'évolution du classement des pilotes tout au long de la saison.

## ** Objectif du projet :**
Le but de ce projet est de nous familiariser avec les concepts de mémoires partagées et de processus en langage C au travers d’un travail collaboratif se faisant par groupe de maximum 4 avec pour thème « Gestion d’un championnat de Formule 1 en C sous Linux »

## ** Intervenants : **
-	Les élèves du groupe 5 de 2ème  en OS composé de Detilleux Bruno, Loan, Yassa, Gaspard
-	La professeure en charge d’encadrer ce projet d’OS : Madame Masson

## ** Fonctionnalités requises :**
### ** Gestion des Séances d'Essais (P1, P2, P3) :**
-	Générer aléatoirement les temps dans les 3 secteurs pour chaque voiture à chaque passage.
-	Suivre le meilleur temps dans chaque secteur.
-	Classer les voitures en fonction de leur tour complet le plus rapide.
-	Indiquer la différence de temps avec la voiture qui précède.
-	Identifier si une voiture est aux stands ou hors course (abandon).
-	Conserver sur fichier le classement final, les meilleurs temps S1, S2, S3, et le meilleur tour à la fin de chaque séance.

### ** Gestion des Qualifications (Q1, Q2, Q3) :**
-	Relever les temps dans les 3 secteurs pour chaque voiture à chaque passage.
-	Suivre le meilleur temps dans chaque secteur.
-	Classer les voitures en fonction de leur tour complet le plus rapide.
-	Indiquer la différence de temps avec la voiture qui précède.
-	Identifier si une voiture est aux stands ou hors course.
-	Conserver sur fichier le classement final à la fin de chaque séance.

### ** Gestion des Courses Sprint et Courses du Dimanche :**
-	Maintenir le classement initial de la grille de départ.
-	Suivre la différence de temps avec la voiture qui précède.
-	Relever les temps dans les 3 secteurs à chaque passage pour chaque voiture.
-	Suivre le meilleur temps dans chaque secteur.
-	Suivre le meilleur tour.
-	Identifier si une voiture est hors course (abandon) ou aux stands.
-	Gérer le temps aux stands et faire sortir la voiture à sa place dans la course.
-	Conserver sur fichier le classement final, les meilleurs temps S1, S2, S3, et le meilleur tour.

### ** Gestion du Championnat :**
-	Suivre l'évolution du classement des pilotes tout au long de la saison.
-	Attribuer des points aux pilotes en fonction de leur performance dans la course sprint et la course du dimanche.
-	Attribuer des points bonus au pilote ayant réalisé le meilleur tour pendant la course du dimanche (s'il est dans les 10 premiers).
-	Conserver sur fichier le classement du championnat après chaque course.


### ** Affichage Régulier des Résultats en Cours :**
Réaliser un affichage simple et régulier des résultats en cours de séance, et donc utiliser un mécanisme de "refresh" pour actualiser l'affichage.

### ** Paramétrage du Programme :**
Permettre le paramétrage du format des grands prix (sprint ou non) en adaptant le nombre de tours pour la course sprint et la course du dimanche en fonction de la longueur du circuit, tout en maintenant le nombre total de kilomètres similaire.

## ** Livrables attendus / Contraintes :**
-	Code source du programme en C.
-	Fichiers exécutables compatibles avec le système d'exploitation Linux.
-	Documentation détaillée du code, y compris les explications sur la synchronisation des processus.
-	Fichiers de configuration permettant le paramétrage du programme.
-	Rapport complet à déposer sur Moodle avant la défense du projet.

## **Présentation et Défense :**
Préparation d'une présentation orale et démonstration du fonctionnement du programme ainsi qu’une séance de réponse aux questions de l'équipe pédagogique.

## **Remarques Importantes :**
Le travail complet doit être soigné en passant par la présentation du rapport et les détails tels que les noms, numéros de page, etc. L'aspect visuel et la clarté de la présentation orale sont également pris en compte.

## **Date de Livraison Prévue :**
Le 31 décembre 2023. La date pourra être changée et avancée à la guise du professeur en fonction de l’horaire d’examen qui sera fournis.
