# Fire & Smoke Detection — YOLO11 vs SSD vs RetinaNet

Détection précoce de feu et de fumée en temps réel par **détecteurs en une étape** : étude comparative de **YOLO11**, **SSD** et **RetinaNet**.

Mini-projet du module **DLSV — Architectures avancées de Deep Learning pour la Vision par ordinateur** (Pr. Aouatif AMINE), ENSA Kénitra, 2026-2027.

## Objectif

Entraîner, optimiser et comparer trois détecteurs en une étape sur un même dataset feu/fumée, puis démontrer le meilleur sur une vidéo en temps réel. Critères de comparaison : mAP@0.5, mAP@0.5:0.95, précision, rappel, FPS, nombre de paramètres, temps d'entraînement.

## Dataset

**D-Fire** — plus de 21 000 images, 2 classes (`smoke`, `fire`), dont environ 9 800 images sans feu ni fumée, annotations au format YOLO.

- Source : [gaiasd/DFireDataset](https://github.com/gaiasd/DFireDataset)
- Article : Venâncio, Lisboa & Barbosa, *An automatic fire detection system based on deep convolutional neural networks for low-power, resource-constrained devices*, Neural Computing and Applications, 2022.
- Copie utilisée : [version Kaggle](https://www.kaggle.com/datasets/sayedgamal99/smoke-fire-detection-yolo), liée depuis le dépôt officiel, téléchargée directement dans Colab.

Le dataset n'est pas versionné dans ce dépôt.

## Modèles

| Modèle | Idée clé | Implémentation |
| --- | --- | --- |
| YOLO11 | Grille + prédiction directe, sans ancres | Ultralytics |
| SSD300-VGG16 | Prédictions multi-échelles sur plusieurs cartes de features | torchvision |
| RetinaNet-ResNet50-FPN | FPN + perte focale | torchvision |

Les trois modèles partent de poids pré-entraînés sur COCO (transfer learning) et utilisent **le même split** (`results/split_seed42.json`, seed 42).

## Structure

```
notebooks/
  01_yolo11.ipynb       # données, split, EDA, baseline, évaluation, expériences A–D, démo vidéo
```

À venir : `02_ssd.ipynb`, `03_retinanet.ipynb`, `04_comparaison.ipynb`.

## Lancer un notebook

1. Ouvrir le notebook dans Google Colab, puis Runtime → Change runtime type → **T4 GPU**.
2. Le dossier Google Drive partagé `DLSV_FireSmoke` doit être dans « My Drive » (raccourci) : il reçoit les poids, les CSV de résultats et les figures.
3. Exécuter les cellules dans l'ordre indiqué en haut du notebook, une par une (pas « Run all »).

## Équipe

| Membre | Partie |
| --- | --- |
| Salma Jallam | YOLO11 / SSD |
| Mariem Sidi | YOLO11 / SSD |
| Troisième membre | RetinaNet |

## État du projet

- [x] Cahier des charges
- [x] Notebook YOLO11
- [ ] Notebook SSD
- [ ] Notebook RetinaNet
- [ ] Tableau comparatif et démo vidéo
- [ ] Rapport et présentation
