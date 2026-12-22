# Cryptographie basée sur les codes correcteurs d'erreurs

## Présentation du projet

Ce projet a été réalisé dans le cadre du Master 1 Maths-Cryptis à l'Université de Limoges, pour l'unité d'enseignement Crypto avancée, durant l'année universitaire 2025-2026.

L'objectif est d'étudier, d'implémenter et d'évaluer des mécanismes fondamentaux de la cryptographie basée sur les codes correcteurs d'erreurs, une approche importante de la cryptographie post-quantique.

Le travail porte principalement sur deux composantes :

- L'algorithme ISD (Information Set Decoding) de Prange.
- Le système de chiffrement QC-MDPC, basé sur le protocole BIKE-2.

## Objectifs

- Comprendre le problème du décodage par syndrome.
- Implémenter l'algorithme ISD de Prange en langage C.
- Réaliser l'élimination de Gauss sur le corps fini F2.
- Étudier les codes MDPC et quasi-cycliques QC-MDPC.
- Implémenter les opérations polynomiales dans F2[X]/(X^n - 1).
- Mettre en œuvre le déchiffrement itératif par l'algorithme BitFlip.
- Évaluer les performances et la sensibilité des paramètres.

## Technologies utilisées

- Langage C
- Arithmétique binaire sur F2
- Manipulation de matrices binaires
- Opérations polynomiales
- Algorithmes de décodage et cryptographie post-quantique

## Contenu du projet

### 1. Algorithme ISD de Prange

Étude et implémentation d'une attaque générique contre le problème du décodage par syndrome.

Les travaux comprennent :
- Le principe de l'algorithme ISD.
- La sélection aléatoire d'ensembles d'information.
- L'élimination de Gauss sur F2.
- L'analyse de la complexité théorique.
- Les expérimentations numériques.

### 2. Système de chiffrement QC-MDPC (BIKE-2)

Implémentation des principales opérations du système :

- Génération des clés.
- Chiffrement.
- Déchiffrement par BitFlip.
- Multiplication polynomiale cyclique.
- Inversion de polynômes par l'algorithme d'Euclide étendu.

### 3. Analyse expérimentale

Étude des performances et de l'influence des paramètres sur le déchiffrement.

Paramètres étudiés :
- La taille n.
- Le poids w.
- Le seuil T.
- Le poids de l'erreur t.

## Résultats obtenus

### Algorithme ISD

Pour n = 1000, k = 500 et t = 10 :
- 5 instances réussies sur 5.
- Environ 4099 itérations en moyenne.
- Temps moyen : 20 260,97 ms.

Pour n = 400, k = 200 et t = 20 :
- Aucune solution trouvée dans la limite de 2 000 000 itérations.

### Système QC-MDPC

Avec n = 4813, w = 39 et T = 26 :

- Génération des clés : 38,76 ms.
- Chiffrement : 12,60 ms.
- Déchiffrement : 84,66 ms.
- Taux de succès : 5/5 instances.

L'analyse de sensibilité met notamment en évidence une zone de stabilité pour T compris entre 22 et 28 et pour w compris entre 35 et 43.

## Auteurs

- Ousmane KEBE
- Cheikh Omar DIARRA

## Encadrement

Philippe Gaborit

## Formation

Master 1 Maths-Cryptis  
Université de Limoges  
Unité d'enseignement : Crypto avancée  
Année universitaire : 2025-2026

## Référence bibliographique

Philippe Gaborit et Jean-Christophe Deneuville, *Code-based Cryptography*, Université de Limoges, 2020.
