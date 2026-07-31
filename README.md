#  Artificial Neuron  (Perceptron Unitaire)

Ce projet propose une implémentation pure et minimaliste d'un **neurone artificiel unique** (Perceptron) en Python. L'objectif est de comprendre les mathématiques fondamentales du Deep Learning sans dépendre de frameworks lourds.

## 🚀 Spécificités du Projet
* **Zéro framework** : Pas de TensorFlow, Keras ou PyTorch.
* **Algèbre linéaire avec NumPy** : Utilisation exclusive de `numpy` pour les calculs matriciels (produit scalaire et matriciel , vectorisation d'équation, mise à jour des poids) [source].
* **Concepts implémentés** : 
  * Combinaison linéaire ($Z = X \cdot W + b$)
  * Fonction d'activation (Sigmoïde)
  * Calcul de la fonction de coût (Log Loss / Maximum de vraissemblance)
  * Descente de gradient (Rétropropagation / Backpropagation)

## Installation

```bash
# 1. Cloner le projet
git clone git@github.com:bancofenelon/Artificial_neuron.git
cd Artificial_neuron

# 2. Installer la seule dépendance requise
pip install numpy scikit-learn
```

## Utilisation

Le script principal entraîne le neurone à résoudre un problème de classification binaire simple par exemple classification de plantes en toxiques et non toxiques (qui d'ailleurs est considéré comme exemple dans ce projet)  ou une séparation de données linéaires.

```bash
python Artificial_neuron.ipynb.py
```

##  Structure du Projet
* `Artificial_neuron.ipynb` : Contient l les fonctions `initialisation`, `logg_loss`, `model`, `update` et `predict`et modélise leur interaction de manière à simuler le neurone artificiel.


---
👤 **Auteur** : [bancofenelon](https://github.com)

