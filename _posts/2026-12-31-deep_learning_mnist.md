---
title: "Reconnaître des chiffres manuscrits, et voir ceux qui résistent"
date: 2026-12-31
permalink: /posts/2026/12/31/deep_learning_mnist/
categories: [python]
tags:
  - python
  - deep-learning
  - fastapi
---

Je lis *Introduction au Deep Learning* d'Eugene Charniak (Dunod) et je programme au fur et à mesure ce qu'il décrit. Le code des deux premiers chapitres est sur GitHub : [learngift/TIL_DL](https://github.com/learngift/TIL_DL). Il est accompagné d'un petit site FastAPI super sympa, qui permet de voir les résultats de l'apprentissage, et surtout les chiffres que le réseau n'arrive pas à lire.

## Trois réseaux

Le but est de reconnaître les chiffres manuscrits de MNIST : 70 000 petites images de 28 × 28 pixels, dont 10 000 gardées pour le test final.

| Réseau | Écrit avec | Réussite en test |
|---|---|---|
| Une couche (chapitre 1) | NumPy | 92,39 % |
| Une couche (chapitre 2) | TensorFlow | 92,39 % |
| Deux couches, 100 neurones internes et ReLU (chapitre 2) | TensorFlow | 97,88 % |

La version NumPy calcule elle-même ses dérivées, ce qui aide beaucoup à comprendre la rétropropagation. Avec TensorFlow, cette partie disparaît du code, et le résultat est le même. Le livre utilise TensorFlow 1 ; les programmes sont écrits pour TensorFlow 2.

## Voir les erreurs

Un pourcentage ne dit pas sur quoi le réseau se trompe. Le site affiche donc les 70 000 images, avec le chiffre attendu et celui que le modèle a trouvé. On peut choisir le modèle, se limiter à un chiffre, ou n'afficher que les erreurs :

![Le site n'affiche que les images mal reconnues : sous chacune, le chiffre attendu puis le chiffre trouvé]({{ '/assets/img/mnist-erreurs.png' | relative_url }})

Les 99,39 % affichés ici portent sur les 70 000 images, y compris celles qui ont servi à l'entraînement ; sur les seules images de test, on retrouve les 97,88 % du tableau.

La barre de gauche représente toutes les images, séparées en entraînement, validation et test. On clique dessus pour aller directement à l'endroit voulu, et un clic sur une image l'agrandit.

## Essayer

Le [README](https://github.com/learngift/TIL_DL#readme) donne les commandes pour installer les dépendances avec Poetry, télécharger MNIST et lancer les entraînements. Ensuite, le site se lance avec :

    cd site
    poetry run uvicorn til_dl.app:app --port 3000

Il ne reste qu'à ouvrir <http://127.0.0.1:3000>.
