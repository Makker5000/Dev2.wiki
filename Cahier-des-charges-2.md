# **Cahier des charges 2 : Gestion de Championnat de Formule 1**

## **Présentation de la cliente :**
Madame Victoire Anne, gérante d’un circuit de Formule 1 dénommé « GrandPrix des 3 Monts », connu dans toute l’Europe. Célèbre pour ses nombreuses victoires en Formule 3 dans les années 90, elle s’est lancée en tant qu’entrepreneuse et a construit son propre circuit. Elle possède des connaissances de base en informatique grâce à ses nombreuses formations suivies pendant ses années en tant que pilote. Son adresse e-mail pour la contacter est la suivante : [a.victoire@gmail.com](mailto:a.victoire@gmail.com)

## **Présentation du projet :**
L’idée du projet est de développer un système de gestion de championnat de Formule 1, incluant la gestion des séances d'essais, qualifications, courses sprint et courses du dimanche, ainsi que le suivi et l'évolution du classement des pilotes tout au long de la saison.

## **Objectif du projet :**
L’objectif serait d’avoir un programme informatique entièrement automatisé qui accélérerait le processus de mise en commun des résultats capturés par les différentes équipes pendant la session. Cela améliorerait également la précision des temps faits par chacun des coureurs pendant la course et éviterait la consommation excessive de papier par l’entreprise. De plus, Madame Victoire pourrait ainsi mieux se concentrer sur le déroulement des courses en tant que telles et sur le déploiement de nouveaux concepts de courses.

## **Intervenants :**
* L’équipe de développement indépendante composée de Detilleux Bruno, Loan, Yassa, Gaspard
* La cliente responsable du circuit de course « GrandPrix des 3 Monts », Madame Victoire.

## **Fonctionnalités requises :**
### **Gestion des Séances d'Essais (P1, P2, P3) :**
* Générer aléatoirement les temps dans les 3 secteurs pour chaque voiture à chaque passage.
* Suivre le meilleur temps dans chaque secteur.
* Classer les voitures en fonction de leur tour complet le plus rapide.
* Indiquer la différence de temps avec la voiture qui précède.
* Identifier si une voiture est aux stands ou hors course (abandon).
* Conserver sur fichier le classement final, les meilleurs temps S1, S2, S3, et le meilleur tour à la fin de chaque séance.

### **Gestion des Qualifications (Q1, Q2, Q3) :**
* Relever les temps dans les 3 secteurs pour chaque voiture à chaque passage.
* Suivre le meilleur temps dans chaque secteur.
* Classer les voitures en fonction de leur tour complet le plus rapide.
* Indiquer la différence de temps avec la voiture qui précède.
* Identifier si une voiture est aux stands ou hors course.
* Conserver sur fichier le classement final à la fin de chaque séance.

### **Gestion des Courses Sprint et Courses du Dimanche :**
* Maintenir le classement initial de la grille de départ.
* Suivre la différence de temps avec la voiture qui précède.
* Relever les temps dans les 3 secteurs à chaque passage pour chaque voiture.
* Suivre le meilleur temps dans chaque secteur.
* Suivre le meilleur tour.
* Identifier si une voiture est hors course (abandon) ou aux stands.
* Gérer le temps aux stands et faire sortir la voiture à sa place dans la course.
* Conserver sur fichier le classement final, les meilleurs temps S1, S2, S3, et le meilleur tour.

### **Gestion du Championnat :**
* Suivre l'évolution du classement des pilotes tout au long de la saison.
* Attribuer des points aux pilotes en fonction de leur performance dans la course sprint et la course du dimanche.
* Attribuer des points bonus au pilote ayant réalisé le meilleur tour pendant la course du dimanche (s'il est dans les 10 premiers).
* Conserver sur fichier le classement du championnat après chaque course.

### **Affichage Régulier des Résultats en Cours :**
Réaliser un affichage simple et régulier des résultats en cours de séance qui facilitera le suivi des temps des coureurs en temps réel.

### **Paramétrage du Programme :**
Permettre le paramétrage du format des grands prix (sprint ou non) en adaptant le nombre de tours pour la course sprint et la course du dimanche en fonction de la longueur du circuit, tout en maintenant le nombre total de kilomètres similaire.

## **Livrables attendus / Contraintes :**
* Code source du programme en C pour une portabilité maximale sur les systèmes informatiques déjà présents dans les voitures et les infrastructures du circuit.
* Fichier exécutable compatible avec le système d'exploitation Linux afin d’avoir une compatibilité accrue avec les systèmes existants.
* Documentation détaillée du code, y compris les explications sur la synchronisation des processus et de la mémoire partagée.
* Fichiers de configuration permettant le paramétrage du programme.
* Prototype fonctionnel disponible avant la prochaine saison.

## **MVP :**
Une version simplifiée des fonctionnalités requises est attendue en ne ciblant qu’en un premier temps la gestion des séances d’essais. Les fonctionnalités minimales requises sont les suivantes :

* Générer aléatoirement les temps dans les 3 secteurs pour chaque voiture à chaque passage.
* Suivre le meilleur temps dans chaque secteur.
* Classer les voitures en fonction de leur tour complet le plus rapide.
* Indiquer la différence de temps avec la voiture qui précède.
* Identifier si une voiture est aux stands ou hors course (abandon).
* Conserver sur fichier le classement final, les meilleurs temps S1, S2, S3, et le meilleur tour à la fin de chaque séance.

## **Enveloppe budgétaire :**
L’équipe de développement travaille avec un salaire minimum de 22 €/h par employé. Les temps estimés pour la conception d’un tel programme informatique sont les suivants :

* 10h pour l’identification et la compréhension du besoin de la cliente.
* 15h pour l’analyse des infrastructures déjà en place.
* 20h pour le développement du programme minimum.
* 15h pour les tests et le déploiement.
* 10h pour l’ajout des fonctionnalités additionnelles.
Ce qui ferait un total de 70h de travail réparti entre les différents membres de l’équipe de développement. Cela ferait un total TVAC de 1540 €. Le montant est susceptible de changer en fonction des demandes supplémentaires de la cliente.

## **Date de Livraison Prévue :**
L’équipe travaillera en étroite collaboration avec la cliente sous le principe de méthodes Agiles. Des réunions seront faites tous les mois pour suivre l’avancement du projet ainsi que la modification éventuelle de certaines fonctionnalités. La date de livraison du programme avec les fonctionnalités de base est prévue pour le 25 février 2023. La première version finale est attendue pour le 17 avril 2023.
