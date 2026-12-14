# Fiches de révision R3.13 — Apprentissage non supervisé

## Planning des évaluations
- **Séance 2 (K-means)** : QCM 18 questions
- **Séances 3 + 4 (CAH, DBSCAN & Évaluation)** : QCM 28 questions
- **Séances 5 + 6 (Réduction de dimensions & Anomalies)** : QCM 28 questions (mercredi 9 déc. 16h30)
- **Séance 7 (Associations & recommandations)** : QCM mardi 15 déc. 9h00
- **Contrôle sur table** : mardi 16 déc. 15h00–17h00
- **Soutenance de projet** : jeudi 17 déc.

---

## Séance 2 : K-means & Distances
- **Inertie intra-classe** : $J = \sum_{j=1}^k \sum_{x_i \in C_j} \|x_i - \mu_j\|_2^2$ (ne pas oublier les carrés !).
- **Algorithme** : alterner Affectation ($\arg\min$) et Mise à jour (moyenne $\mu_j$). $J$ diminue toujours quand $k$ augmente ($J = 0$ si $k = n$).
- **Silhouette** : $s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))} \in [-1, 1]$. Proche de 1 = bien classé ; 0 = frontière ; $<0$ = mal affecté.
- **Limites K-means** : sensible aux outliers, à l'échelle (`StandardScaler` obligatoire), à l'initialisation (`n_init`, `random_state`), échoue sur formes non convexes (anneaux, lunes).
- **Variantes** : `K-means++` (probabilité $\propto D^2$), `K-medoids` (point réel, robuste aux outliers).
- **Distances** : Euclidienne ($L_2$, cercle), Manhattan ($L_1$, taxi/losange), Tchebychev ($L_\infty$, roi aux échecs/carré), Minkowski ($L_p$, $p<1$ viole l'inégalité triangulaire), Cosinus (angle), Mahalanobis (covariance/ellipse).

---

## Séances 3 + 4 : CAH, DBSCAN, Évaluation & Stabilité
- **CAH** : part de $n$ singletons, fusionne les plus proches $\rightarrow$ dendrogramme.
  - `single` (min $\rightarrow$ effet de chaîne), `complete` (max), `average` (moyenne), `ward` (minimise l'augmentation d'inertie).
  - Couper bas = plus de groupes ; couper haut = moins de groupes.
- **DBSCAN** : `eps` ($\varepsilon$) + `min_samples`.
  - **Cœur** ($\ge$ `min_samples` voisins), **Frontière** ($<$ `min_samples` mais touche un cœur), **Bruit** (`-1`).
  - Choix de `eps` : coude de la courbe des $k$-distances. Échoue sur densités très différentes. Silhouette calculée **hors bruit** (`~bruit`).
- **Métriques internes** : Silhouette ($\nearrow$), **Davies-Bouldin ($\searrow$ minimiser !)**, Calinski-Harabasz ($\nearrow$).
- **Métriques externes** (`regime_reference` uniquement pour évaluer, jamais pour entraîner) :
  - **ARI** ($\nearrow$, corrige le hasard, 1=parfait, ~0=hasard, peut être $<0$), **AMI** ($\nearrow$, préférable à NMI quand $k$ varie), **Pureté** (piège : monte à 1 quand $k=n$).
- **Profilage & Stabilité** : revenir aux unités d'origine (médianes, écart au global %), nom prudent, recommandation testable. Stabilité par ARI (graines, sous-échantillons 80 %, période ; seuil prudence $< 0{,}8$).

---

## Séances 5 + 6 : Réduction de dimensions & Anomalies
- **Fléau de la dimension** : concentration des distances ; expérience de l'orange $1 - (1 - 0{,}05)^d$ ($d=3 \to 14{,}3\%$, $d=10 \to 40{,}1\%$, $d=100 \to 99{,}4\%$).
- **ACP** : centrée (covariance) vs standardisée (corrélations).
  - En ACP normée, $\sum \lambda_j = p$. Règle de Kaiser : $\lambda_j > 1$. Signes des axes arbitraires.
  - Cercle des corrélations : flèche courte = mal représentée (ne rien conclure) ; $0^\circ$ = $+$, $90^\circ$ = $0$, $180^\circ$ = $-$.
  - Atelier : PC1 = 73,7 %, PC2 = 14,8 % (cumul 88,5 %, Kaiser = 2 axes, 90 % = 3 axes).
- **t-SNE** : voisinages locaux (`trustworthiness` 0,98 vs 0,94 ACP), noyau Student-$t$ (évite entassement), minimise KL, `perplexity`, pas de `.transform()`, distances entre amas fausses ($r=0{,}74$ vs ACP $r=0{,}99$).
- **UMAP** : graphe pondéré, `n_neighbors`, `min_dist`, possède `.transform()`.
- **Anomalies** : Ponctuelle / Contextuelle / Collective ; Outlier (`fit_predict`) vs Novelty (`fit` puis `predict`, `novelty=True` pour LOF).
  - Z-score $|z|>3$ ; Z-score robuste $z_{\text{rob}} = \frac{x-m}{1{,}4826 \cdot \text{MAD}}$ (attention si $\text{MAD}=0$) ; Tukey $\text{IQR} = Q_3 - Q_1$, clôtures $Q_1 - 1{,}5\cdot\text{IQR}$ et $Q_3 + 1{,}5\cdot\text{IQR}$.
  - **Isolation Forest** : chemin moyen court = anormal ; `score_samples` plus négatif = plus anormal ; `predict` $\to -1$ / $+1$.
  - **LOF** : échoue sur l'atelier (`0,17 / 0,13`) car les pannes forment des régions entières denses entre elles.
  - **One-Class SVM** : `kernel='rbf'`, `nu`, `gamma`.
  - **Évaluation** : accuracy trompeuse (90 % si 10 % défauts) $\to$ Précision, Rappel, $F_1$, Coût $C = c_{FP}\cdot FP + c_{FN}\cdot FN$ sous contrainte de capacité.

---

## Séance 7 : Associations & Recommandations
- **Transaction $T_i$** : relevé/ticket ; **Règle** $X \Rightarrow Y$ ($X \cap Y = \emptyset$). **Co-occurrence $\neq$ causalité**.
- **Support** : $\text{supp}(X) = \frac{|\{T : X \subseteq T\}|}{N}$
- **Confiance** : $\text{conf}(X \Rightarrow Y) = \frac{\text{supp}(X \cup Y)}{\text{supp}(X)}$ (piège : flatte les items $Y$ déjà fréquents).
- **Lift** : $\text{lift}(X \Rightarrow Y) = \frac{\text{conf}(X \Rightarrow Y)}{\text{supp}(Y)} = \frac{\text{supp}(X \cup Y)}{\text{supp}(X)\cdot\text{supp}(Y)}$ ($>1$ associés, $=1$ indépendants, $<1$ s'excluent).
- **Apriori vs FP-Growth** : anti-monotonie du support ; Apriori génère des candidats niveau par niveau, FP-Growth compresse en FP-tree (plus rapide). **Mêmes itemsets fréquents !**
- **Atelier connecté** : `alarme_temperature ⇒ defaut` a un lift global de `2,7` mais seulement `1,4` sur `M-06` (recalculer par machine !).
- **Recommandeur** : *Content-based* (attributs) vs *Collaboratif item-based* (cosinus sur matrice tickets × pièces).
  - **3 pièges** : **Sparsité** (23 % dans l'atelier), **Cold start** (pièce neuve = similarité nulle), **Biais de popularité** (`graisse` dans 51/112 tickets).

---

## Séance 8 : Projet fil rouge & Soutenance (Jeudi 17 déc.)
- **Pondération cours** : 30 % évaluations sur table + 70 % projet fil rouge & soutenance.
- **Livrables** : Notebook reproductible (`seed = 42`), 2–3 visuels lisibles, fiche des segments/anomalies, **oral 10 min**.
- **Grille de soutenance** : **Rigueur (30 %)** | **Interprétation (30 %)** | **Communication (20 %)** | **Éthique (20 %)**.
