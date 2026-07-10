# Projet de Sélection IA — Exploration et Nettoyage de Données avec Python

Bienvenue dans le dépôt GitHub du projet d'exploration de données pour l'entreprise **Sell4All**.

---

## 1. Présentation du besoin traité
L'entreprise **Sell4All**, spécialisée dans la vente en ligne de vêtements d'occasion, souhaite intégrer après 6 mois d'activité une fonctionnalité d'Intelligence Artificielle afin de recommander automatiquement des produits à ses utilisateurs (système de recommandation basé sur l'âge, le pays, le genre et les dépenses).

Avant de pouvoir concevoir ce modèle d'IA, ma mission en tant que Développeur IA Junior a été de **qualifier, explorer et nettoyer le jeu de données brut (`dataset-sell4all.csv`)** afin de garantir des données fiables et prêtes à être exploitées.

---

## 2. Étapes suivies pendant les 3 jours de réalisation

- **Jour 1 : Configuration & Préparation de l'environnement**
    * Installation et isolation de l'environnement de développement sous Linux Fedora en utilisant Miniconda.
    * Configuration du dépôt Git local, gestion des clés SSH et liaison avec le dépôt distant GitHub.
    * Installation et apprentissage des bases des bibliothèques clés (`Pandas` et `Matplotlib`) via des tutoriels vidéo sur YouTube.
- **Jour 2 : Exploration & Analyse Statistique**
    * Chargement du jeu de données et affichage des premières lignes.
    * Analyse du résumé technique (`df.info()`) et rédaction des explications conceptuelles (notions de valeurs non-nulles, types de données).
    * Calcul des indicateurs statistiques (moyennes, médianes globales et calcul de la médiane d'âge par pays.
- **Jour 3 : Visualisation, Nettoyage & Livrables**
    * Création d'un graphique à barres pour analyser le chiffre d'affaires (dépenses) par pays.
    * Application des filtres de nettoyage (suppression des clients ayant dépensé moins de 10 € et élimination des doublons).
    * Exportation du fichier final nettoyé et rédaction de la documentation (`README.md`).

---

## 3. Fonctionnalités développées et Éléments finalisés

* **Calculs statistiques :** Création des scripts pour trouver la moyenne et la médiane des âges et des dépenses des clients.
* **Question Bonus :** Utilisation de `.groupby()` pour calculer la médiane d'âge spécifique pour chaque pays.
* **Graphique :** Génération d'un graphique à barres avec Matplotlib pour afficher clairement les dépenses totales par pays.
* **Nettoyage des données :** Filtrage automatique pour supprimer les clients ayant dépensé moins de 10 € et suppression de tous les doublons.
* **Exportation :** Création du nouveau fichier propre `dataset-sell4all-clean.csv` avec uniquement les 4 colonnes demandées (`Country`, `Age`, `Gender`, `Customer spendings`).

---

## 4. Difficultés rencontrées et Solutions mises en place

 **Gestion de la persistance de l'état dans Jupyter (Kernel Session) :**
    * *Difficulté :* Lors des tests sur les cellules de nettoyage, certaines variables restaient stockées en mémoire vive (RAM) même après modification du code, ce qui faussait l'ordre logique d'exécution.
    * *Solution :* Utilisation de la commande `Kernel > Restart & Run All` pour réinitialiser la mémoire à zéro et s'assurer que le script s'exécute parfaitement (de la cellule 1 à la dernière).

## 5. Mode d'exécution du projet

### Prérequis
* Système d'exploitation : Linux (testé sous Fedora Workstation).
* Gestionnaire d'environnement : `Miniconda`

### Étapes pour lancer le projet

1.  **Cloner le dépôt GitHub :**
    ```bash
    git clone [https://github.com/Abderrahmane-lrt/YouCode-Sell4All-AI.git](https://github.com/Abderrahmane-lrt/YouCode-Sell4All-AI.git)
    cd YouCode-Sell4All-AI
    ```

2.  **Créer et activer l'environnement virtuel  :**
    ```bash
    conda create --name youcode-lab python=3.12 -y
    conda activate youcode-lab
    ```

3.  **Installer les dépendances :**
    ```bash
    pip install pandas matplotlib jupyter
    ```

4.  **Lancer Jupyter Notebook :**
    ```bash
    jupyter notebook
    ```
    *Cliquez ensuite sur le fichier `.ipynb` pour ouvrir et exécuter les cellules.*


