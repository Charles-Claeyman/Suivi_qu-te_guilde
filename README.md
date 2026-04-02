# Suivi de progression de quêtes – Guilde Dofus Touch [Projet perso en cours]

## 🎯 Contexte

Dans le jeu Dofus Touch, certaines récompenses majeures nécessitent de compléter de longues séries de quêtes.

Ce projet vise à faciliter la progression collective d'une guilde en permettant :

* le suivi individuel des quêtes
* l’identification de joueurs ayant un niveau d’avancement similaire
* l’optimisation de la progression via l’analyse des prérequis

---

## 🧠 Objectifs Data

* Centraliser les données de progression des joueurs
* Modéliser les dépendances entre quêtes (prérequis)
* Identifier des groupes de joueurs pouvant progresser ensemble
* Analyser les blocages dans la progression

---

## 🏗️ Modélisation des données

### Tables principales :

* **Quêtes**

  * id
  * nom
  * ordre
  * type (principale / optionnelle)
  * url (source externe)

* **Joueurs**

  * id
  * pseudo
  * personnage
  * guilde

* **Progression**

  * joueur_id
  * quete_id
  * statut (à faire / en cours / terminé)
  * date_mise_a_jour

* **Prérequis**

  * quete_id
  * quete_prerequise_id

---

## ⚙️ Pipeline de données

1. Source initiale : fichier Excel des quêtes
2. Enrichissement des données :

   * scraping des pages web (ex : Papycha)
   * extraction des prérequis via Beautiful Soup
3. Stockage : base SQL Server
4. Visualisation : Power BI
5. Interface utilisateur : Power Apps 

---

## 📊 Analyses envisagées

* Taux de progression par joueur
* Identification des quêtes bloquantes
* Matching de joueurs ayant un niveau similaire
* Optimisation du parcours via quêtes optionnelles

---

## 🛠️ Compétences développées

* Modélisation de base de données relationnelle
* Web scraping avec Python
* Transformation et structuration de données
* Data visualisation avec Power BI
* Développement d’applications low-code avec Power Apps

---

## 🚧 Améliorations futures

* Mise à jour automatique des données en ligne
* Système de recommandation de quêtes
* Matching automatique de joueurs
* Déploiement cloud (optionnel)
