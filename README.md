
# KNN CIFAR-10 Cross‑Validation — Report

Ce rapport présente la reproduction de la courbe `Cross-validation on K` demandée dans le travail à rendre.  
L'entraînement a été effectué sur **Google Colab**, avec un **KNN + PCA** pour accélérer l'exécution.

---

## 📌 Méthodologie

- Dataset utilisé : **CIFAR‑10**
- Réduction de dimension : **PCA (50 composantes)**
- Modèle : **KNNClassifier (sklearn)**
- Validation croisée : **5‑fold cross‑validation**
- Valeurs de `K` testées : `[1, 2, 3, 5, 7, 10, 15, 20, 30, 50]`

---

## 📈 Résultat — Courbe obtenue

La figure suivante illustre la précision moyenne obtenue pour chaque valeur de **K**, ainsi que l'écart‑type sur les folds.

![Cross Validation Curve](./ee22f147-414e-4c67-ab55-dae35983aa41.png)

---

## 📝 Notes

- La courbe correspond bien à la tendance attendue :  
  - montée de précision pour K entre 1 et 10  
  - légère baisse pour K élevés  
- L’utilisation du PCA est acceptable pour améliorer la performance d’exécution.

---

## 👨‍💻 Auteur

**Nom : Abdellah**  
**Projet : Travail à rendre — KNN & Cross‑Validation CIFAR‑10**

---

## 📂 Structure

```
README.md
ee22f147-414e-4c67-ab55-dae35983aa41.png
```

---

## ✔️ Fin du rapport
