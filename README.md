

# 🔥 Détection précoce d’incendies à partir d’images



**Projet réalisé par :** KOFFI Kouamé Jean-Baptiste & KOUASSI Kouadio Prosper

---

## 📝 Description

Étude comparative de deux architectures hybrides pour détecter le feu ou la fumée à partir d’images :

1. **CNN + Vision Transformer (ViT)**
2. **CNN + Transformer Encoder léger**

Le projet analyse leur capacité à combiner informations locales (CNN) et globales (Transformers) pour une détection rapide et fiable.

---

## 📂 Jeu de données

* **Fire Recognition Image Dataset** : [Lien vers le dataset](https://data.mendeley.com/datasets/7jk6xh7h6w/1)
* Classes finales : `fire` / `no fire`
* 1 112 images originales + 66 672 images augmentées
* Les images sont redimensionnées à **224×224** et normalisées.

⚠️ **Remarque :** Le dataset n’est pas inclus pour des raisons de taille. Placez-le dans `data/`.

---

## 🏗 Structure du projet

```text
projet-deep/
├─ data/                        # Dataset (non suivi par Git)
├─ projet_3_fire_recognition.ipynb  # Notebook principal
├─ Slide_projet_deep_learning.pptx  # Présentation
├─ rapport_projet_groupe_3.pdf      # Rapport
├─ download_data.py              # Script pour télécharger le dataset
└─ README.md                     # Ce fichier
```

---

## ⚙️ Modèles testés

| Modèle                    | Dataset original               | Dataset augmenté                 |
| ------------------------- | ------------------------------ | -------------------------------- |
| CNN + ViT                 | Accuracy ≈ 99 %, Rappel ≈ 1.0  | Accuracy ≈ 76 %, Rappel = 1.0    |
| CNN + Transformer Encoder | Accuracy ≈ 76 %, Rappel ≈ 0.95 | Accuracy ≈ 91 %, F1-score ≈ 0.91 |

**Conclusion rapide :**

* **CNN + ViT** : très performant sur données originales, rappel maximal.
* **CNN + Transformer Encoder** : plus stable avec augmentation, bon compromis performance/complexité.

---

## 🚀 Instructions

1. Cloner le dépôt :

```bash
git clone https://github.com/JBKOFFI/detection-d-incendie.git
cd detection-d-incendie
```

2. Télécharger le dataset et placer les fichiers dans `data/`.

3. Installer les dépendances :

```bash
pip install -r requirements.txt
```

4. Lancer le notebook :
   `projet_3_fire_recognition.ipynb`

---

## 📖 Références

* Fire Recognition Image Dataset : [https://data.mendeley.com/datasets/7jk6xh7h6w/1](https://data.mendeley.com/datasets/7jk6xh7h6w/1)

