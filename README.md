# 🧠 Projet GNN — Prédiction de liens  
### Projet réalisé *dans un cadre universitaire* à l’Université Claude Bernard Lyon 1  
### Travail mené à deux : **Corroller Nathan** & **ABIDA Youssef**

## 🎓 Contexte
Ce projet a été réalisé **à deux**, dans le cadre du cursus universitaire à l’**Université Claude Bernard Lyon 1**.  
Il s’inscrit dans une démarche d’exploration de méthodes basées sur les **Graph Neural Networks (GNN)** appliquées à un graphe d’aéroports enrichi (coordonnées, population, connectivité).

---

## 🎯 Objectif du projet
L’objectif principal était d’évaluer la capacité de modèles GNN à **prédire des liens manquants** entre aéroports, en se basant sur :

- la structure du graphe,
- les attributs numériques des nœuds (longitude, latitude, population),
- et différents choix de modèles, encodeurs et prétraitements.

La tâche est évaluée avec les métriques classiques :  
**AUC (Area Under Curve)** et **AP (Average Precision)**.

---

## 📊 Données & Prétraitement
- Graphe : **3363 nœuds**, **13547 arêtes**.  
- Attributs utilisés : longitude, latitude, population.  
- Prétraitement :
  - centrage & réduction via *StandardScaler*,  
  - version avec population et sans population,  
  - division du graphe en train / validation / test (85% / 5% / 10%).

Reproductibilité garantie via un *set_seed(42)*.

---

## 🧩 Modèles testés
Nous avons comparé **4 modèles** :

| Modèle | Encodeur | Type |
|--------|----------|-------|
| GCN-GAE | GCNConv | Autoencodeur |
| GCN-VGAE | GCNConv | Autoencodeur variationnel |
| GAT-GAE | GATConv | Attention multi-têtes |
| GAT-VGAE | GATConv | Variationnel avec attention |

Les architectures variationnelles ajoutent un terme de **divergence KL**.

---

## 🔧 Optimisation des hyperparamètres
Nous avons utilisé **Optuna (optimisation bayésienne)** afin de maximiser simultanément :

- **AUC**  
- **Average Precision**

Hyperparamètres explorés :  
- taille des couches,  
- learning rate,  
- type d’optimiseur (Adam, AdamW, RMSprop, SGD),  
- hidden size (GAT),  
- nombre d’époques (200–500).

Pareto-front utilisé pour sélectionner les modèles offrant les meilleurs compromis.

---

## 🏆 Résultats principaux
Les meilleurs scores obtenus sont :

| Modèle | AUC (test) | AP (test) |
|--------|------------|-----------|
| **GCN-GAE** | **0.9754** | **0.9773** |
| GCN-VGAE | 0.9694 | 0.9708 |
| GAT-GAE | 0.9226 | 0.9014 |
| GAT-VGAE | 0.9160 | 0.8950 |

**Le modèle GCN-GAE est celui qui performe le mieux**, grâce à sa capacité à capturer efficacement la structure du graphe.

---

## 🧪 Étude d’ablation
Trois variantes du GCN-GAE ont été testées :

| Variante | Description | AUC | AP |
|----------|-------------|-----|-----|
| 1 couche | Moins profond | 0.892 | 0.895 |
| Sans ReLU | Pas de non-linéarité | 0.922 | 0.923 |
| LeakyReLU | Activation modifiée | **0.972** | **0.974** |

📝 Conclusions de l’ablation :  
- La profondeur du modèle est importante.  
- La non-linéarité améliore largement les performances.  
- LeakyReLU offre un léger avantage sur ReLU.

---

## 🧭 Conclusion
Ce projet, **réalisé à deux dans un cadre universitaire**, a permis de :

- comparer plusieurs architectures GNN (GCN, GAT, GAE, VGAE),  
- optimiser leurs hyperparamètres via Optuna,  
- montrer que **GCN-GAE obtient les meilleures performances** pour la prédiction de liens,  
- valider l’importance de la normalisation et de la profondeur du modèle.

Ce travail met en évidence l’efficacité des GCN pour des graphes géographiques peu denses et à faible nombre d’attributs.

---

## 👥 Auteurs
- **Corroller Nathan** — p2208035  
- **ABIDA Youssef** — p2024398 (M2 IA)  
Projet réalisé à l’Université Claude Bernard Lyon 1.

