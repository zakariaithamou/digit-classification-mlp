# Digit Classification MLP

Projet de classification des chiffres manuscrits du jeu de donnees MNIST avec des perceptrons multicouches (MLP).

Le projet compare deux architectures de reseaux de neurones implementees avec Scikit-Learn puis avec TensorFlow/Keras.

## Contenu du projet

```text
digit-classification-mlp/
├── notebooks/
│   ├── Task1_MNIST_Data_Preparation.ipynb
│   ├── Task2_Classification_ScikitLearn.ipynb
│   └── Task3_Classification_TensorFlow.ipynb
├── Rapport_MNIST_PMC__AITHAMOU_v3.pdf
├── cahier des charges ML 2025-2026.pdf
└── README.md
```

## Jeux de donnees

MNIST contient 70 000 images de chiffres manuscrits en niveaux de gris.

- Dimensions des images : `28 x 28` pixels
- Nombre de classes : 10, correspondant aux chiffres de 0 a 9
- Base d'apprentissage : 60 000 exemples
- Base de test : 10 000 exemples
- Normalisation : valeurs des pixels ramenees dans l'intervalle `[0, 1]`

## Modeles testes

### Scikit-Learn

- Modele 1 : MLP avec une couche cachee de 100 neurones
- Modele 2 : MLP avec deux couches cachees de 10 puis 20 neurones
- Activation : ReLU
- Optimiseur : Adam
- Critere de selection : taux de classification sur la base de test

### TensorFlow / Keras

- Modele 1 :
  - Flatten
  - Couche Dense de 100 neurones avec activation ReLU
  - Couche de sortie Dense de 10 neurones avec activation Softmax
  - 100 epochs
- Modele 2 :
  - Flatten
  - Couches Dense de 10 puis 20 neurones avec activation ReLU
  - Couche de sortie Dense de 10 neurones avec activation Softmax
  - 300 epochs
- Taille des lots : 64 exemples
- Optimisation : Adam

## Prerequis

- Python 3.10 ou version ulterieure recommandee
- Jupyter Notebook ou JupyterLab
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
- TensorFlow

Pour Google Colab, les bibliotheques suivantes peuvent etre installees si necessaire :

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
```

## Installation

```bash
git clone <URL_DU_DEPOT>
cd digit-classification-mlp
python -m venv .venv
```

Activation de l'environnement virtuel sous Windows :

```bash
.venv\Scripts\activate
```

Installation des dependances :

```bash
pip install jupyter numpy pandas matplotlib scikit-learn tensorflow
```

Lancement de Jupyter :

```bash
jupyter notebook
```

## Utilisation

Executer les notebooks dans l'ordre suivant :

1. `Task1_MNIST_Data_Preparation.ipynb`
   - Telecharge la base MNIST avec `fetch_openml`
   - Affiche des exemples
   - Divise les donnees en 60 000 exemples d'apprentissage et 10 000 exemples de test
   - Definit les variables `X_train`, `X_test`, `y_train` et `y_test`
2. `Task2_Classification_ScikitLearn.ipynb`
   - Normalise les donnees
   - Entraine les deux MLP Scikit-Learn
   - Compare les precisions d'apprentissage et de test
   - Selectionne automatiquement le meilleur modele
3. `Task3_Classification_TensorFlow.ipynb`
   - Charge MNIST directement depuis TensorFlow
   - Normalise les images
   - Definit, compile et entraine les deux architectures Keras
   - Evalue les resultats sur les bases d'apprentissage et de test

> Les variables `X_train`, `X_test`, `y_train` et `y_test` sont utilisees dans le deuxieme notebook. Executez donc le premier notebook avant le deuxieme dans la meme session Jupyter.

## Fichiers PDF

- `Rapport_MNIST_PMC__AITHAMOU_v3.pdf` : rapport du projet
- `cahier des charges ML 2025-2026.pdf` : cahier des charges fourni

## Auteur

AITHAMOU Abdessamad
