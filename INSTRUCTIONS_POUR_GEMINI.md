# Instructions pour l'assistant Gemini (Collaboration R3.13)

Tu travailles avec un étudiant en **BUT / LP Rob-IA** sur le module **R3.13 — Apprentissage non supervisé** (enseignant : Jérôme Azé).

## 1. Sources officielles du cours
- **Site du cours** : https://j-aze.github.io/unsupervised-learning/
  - Séance 1 (Intro & préparation) : `seance-1.html` / `tp/tp1.html`
  - Séance 2 (K-means) : `seance-2.html` / `tp/tp2.html`
  - Séance 3 (CAH & DBSCAN) : `seance-3.html` / `tp/tp3.html`
  - Séance 4 (Évaluation, profilage & stabilité) : `seance-4.html` / `tp/tp4.html`
  - Séance 5 (Réduction de dimensions : Fléau, ACP, t-SNE, UMAP) : `seance-5.html` / `tp/tp5.html`
  - Séance 6 (Détection d'anomalies : Z-score, MAD, Tukey, IF, LOF, OCSVM) : `seance-6.html` / `tp/tp6.html`
  - Séance 7 (Associations & recommandations : Apriori, FP-Growth, support/confiance/lift) : `seance-7.html` / `tp/tp7.html`
  - Séance 8 (Projet fil rouge & évaluation) : `seance-8.html` / `projet/squelette.ipynb`
- **Jeu de données fil rouge** : `tp/data/atelier_connecte.csv` (1 728 relevés = 6 machines `M-01`..`M-06`, 10 % de `defaut` = 171/1728).

## 2. Format exact des QCM du professeur
- **Durée** : 15 min (1 séance = 18 questions) ou 20 min (2 séances = 28 questions), **sans documents ni calculatrice**.
- **Barème** : **+1 pt** par bonne réponse, **-0,5 pt** par mauvaise réponse, **0 pt** si rien n'est coché (stratégie importante : ne jamais cocher au hasard en cas de gros doute).
- **Style des questions** :
  - 2 à 5 petits calculs faisables de tête (inertie $J$ avec carrés, silhouette, z-score, Tukey IQR, pureté, précision/rappel, coût $C = c_{FP}\cdot FP + c_{FN}\cdot FN$, variance expliquée ACP).
  - Lecture des résultats réels sur l'**atelier connecté** (ex. pourquoi LOF échoue sur l'atelier, pourquoi `k=4` malgré `k=2` aux métriques internes, effet contexte M-02 vs M-06).
  - Pièges de définitions et de code `scikit-learn` / `scipy`.

## 3. Comment faire évoluer ce projet (`index.html`)
- `index.html` est une application autonome HTML/CSS/JS sans dépendances.
- Modes déjà implémentés :
  - `s2` : Partie 2 (K-means — 18 q.)
  - `s34` : Parties 3 + 4 (CAH, DBSCAN & Évaluation — 18 q.)
  - `s56` : Parties 5 + 6 (Réduction de dimensions & Anomalies — 28 q.)
- **Prochaine tâche à faire pour l'étudiant** :
  1. Ajouter le mode **`s7` (Partie 7 — Associations & recommandations : Apriori, support, confiance, lift)** avant **mardi 15 déc. à 9h00**.
  2. Préparer un **QCM bilan complet** (toutes séances 1 à 7) pour le **contrôle sur table du mardi 16 déc. (15h–17h)**.
  3. Accompagner la préparation de la **soutenance de projet (jeudi 17 déc.)** en suivant la grille de `seance-8.html` (Rigueur 30 %, Interprétation 30 %, Communication 20 %, Éthique 20 %).

## 4. Architecture à 2 dépôts (Public + Privé)
- **`qcm-trainer` (ce dépôt — PUBLIC)** : héberge l'interface web (`index.html` sur GitHub Pages : https://leundertaleur.github.io/qcm-trainer/), les fiches anonymes (`FICHES_REVISION.md`) et ces instructions. **Ne jamais y pousser de documents nominatifs.**
- **`qcm-data-prive` (dépôt PRIVÉ)** : `https://github.com/leundertaleur/qcm-data-prive.git` — contient les annales PDF scannées (`annales/`) et toutes les données personnelles partagées uniquement entre les deux collaborateurs et leurs Gemini.
- Avant de travailler : faire `git pull` dans les deux dépôts ; après modification : `git push`.
