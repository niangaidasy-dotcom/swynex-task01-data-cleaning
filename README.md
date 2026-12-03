# RAPPORT DE NETTOYAGE DES DONNÉES \- TASK 01

**Projet** : Stage Data Analyst \- Swynex (Simulation)  
**Date** : 02/12/2026  
**Auteur** : Aïda Sy NIANG&nbsp;

## 1\. Objectif

Nettoyer les enregistrements de transactions brutes (`retail-sales-raw.csv`) en inspectant et corrigeant les identifiants de commande en double, les dates invalides et les prix manquants.

## 2\. Environnement et Configuration (Reproductibilité)

- **Environnement** : Google Colab (Sandbox local, pas d'accès à des systèmes de production).  
- **Bibliothèques** : Python 3.x, Pandas, NumPy.  
- **Fichier d'entrée** : `retail-sales-raw.csv` (encodage `latin1`).  
- **Données** : Fictives / Synthétiques. Aucune donnée personnelle (PII) ou identifiants réels n'ont été utilisés.

## 3\. Hypothèses et Limites

- **Hypothèse 1** : En cas de `order_id` en double, la première occurrence est considérée comme la version correcte, les suivantes sont des erreurs de saisie et sont supprimées.  
- **Hypothèse 2** : Les prix manquants (`unit_price`) ne sont pas imputés (pas de moyenne/médiane) car cela fausserait l'analyse de rentabilité. Les lignes concernées sont exclues.  
- **Limite** : Le fichier d'entrée étant fictif, certaines anomalies métier profondes ne peuvent pas être détectées sans règles métier supplémentaires.

## 4\. Workflow (De l'entrée à la sortie)

1. Chargement du CSV brut avec gestion de l'encodage `latin1`.  
2. Détection et suppression des `order_id` en double.  
3. Conversion de la colonne `date` en format datetime (les formats invalides deviennent `NaT` et sont supprimés).  
4. Suppression des lignes où `unit_price` est manquant.  
5. Normalisation textuelle (ex: capitalisation de la colonne `category`).  
6. Export en `utf-8` du fichier propre et du journal de qualité.

## 5\. Résumé du Journal de Qualité

Les détails complets sont disponibles dans `quality_log.csv`.
