# Spam Email Detection

## Description

Ce projet a pour objectif de détecter automatiquement les emails spam à partir de leur contenu textuel.

Le problème est traité comme une tâche de classification supervisée.  
Chaque email possède une classe :

- `ham` : email normal
- `spam` : email indésirable

Le texte des emails est transformé en vecteurs numériques avec TF-IDF, puis plusieurs modèles de Machine Learning sont entraînés et comparés.

## Dataset

Le dataset utilisé contient 5171 emails.

Il contient les colonnes suivantes :

| Colonne | Description |
|---|---|
| `label` | Classe de l'email : ham ou spam |
| `text` | Contenu de l'email |
| `label_num` | Classe numérique : 0 pour ham, 1 pour spam |

Répartition des classes :

| Classe | Nombre |
|---|---:|
| ham | 3672 |
| spam | 1499 |

## Méthodologie

Les étapes principales du projet sont :

1. Chargement du dataset
2. Nettoyage des données
3. Exploration du dataset
4. Séparation des variables d'entrée et de sortie
5. Division du dataset en données d'entraînement et de test
6. Transformation du texte avec TF-IDF
7. Entraînement de plusieurs modèles
8. Évaluation des modèles
9. Choix du meilleur modèle
10. Test avec de nouveaux emails

## Modèles testés

Les modèles suivants ont été testés :

- Naive Bayes
- Logistic Regression
- Linear SVM
- Decision Tree
- Random Forest

## Résultats

| Modèle | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Naive Bayes | 0.952657 | 0.903537 | 0.936667 | 0.919804 |
| Logistic Regression | 0.986473 | 0.967320 | 0.986667 | 0.976898 |
| Linear SVM | 0.986473 | 0.973510 | 0.980000 | 0.976744 |
| Decision Tree | 0.956522 | 0.923588 | 0.926667 | 0.925125 |
| Random Forest | 0.979710 | 0.942857 | 0.990000 | 0.965854 |

Le meilleur modèle selon le F1-score est **Logistic Regression**.

## Modèle final

Le modèle final choisi est **Logistic Regression**.

Résultats du modèle final :

| Classe | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| ham | 0.99 | 0.99 | 0.99 | 735 |
| spam | 0.97 | 0.99 | 0.98 | 300 |

Matrice de confusion :

|  | Prédit ham | Prédit spam |
|---|---:|---:|
| Réel ham | 725 | 10 |
| Réel spam | 4 | 296 |

Le modèle fait seulement 14 erreurs sur 1035 emails de test.

## Test avec de nouveaux emails

Quelques exemples de prédiction :

| Email | Prédiction |
|---|---|
| Congratulations! You have won a free iPhone. Click here to claim your prize now. | spam |
| Hello, can we meet tomorrow to discuss the project? | spam |
| Limited offer! Buy now and get 90% discount on all products. | spam |
| Please find attached the report for our meeting. | ham |

Le modèle peut encore faire des erreurs, surtout avec certains emails courts.

## Conclusion

Dans ce projet, nous avons construit un système de détection des emails spam avec des techniques de Machine Learning.

La transformation TF-IDF a permis de convertir les emails en vecteurs numériques.  
Ensuite, plusieurs modèles ont été entraînés et comparés.

Les résultats montrent que Logistic Regression donne les meilleures performances globales, avec une accuracy proche de 99% et un très bon F1-score pour la classe spam.

Le modèle est capable de détecter la majorité des emails spam, mais il peut encore être amélioré avec plus de données ou un meilleur prétraitement du texte.

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook