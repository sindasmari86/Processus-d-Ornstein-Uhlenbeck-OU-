# Support d'Exposé Oral (10 min + 5 min de questions) — Processus d'Ornstein-Uhlenbeck

> **Fichier PowerPoint associé :** [Expose_Ornstein_Uhlenbeck.pptx](Expose_Ornstein_Uhlenbeck.pptx)  
> **Durée cible :** 10 minutes (~1 minute par diapositive) + 5 minutes de questions.

---

## Plan détaillé des 10 diapositives et discours conseillé

### Diapositive 1 — Introduction (~45 s)
- **Titre :** Processus d'Ornstein-Uhlenbeck : simulation, estimation et application
- **Points clés :**
  - Processus stochastique continu modélisant le **retour à la moyenne** (*mean reversion*).
  - Différence fondamentale avec le mouvement brownien géométrique : présence d'une force de rappel vers un équilibre $\mu$.
  - **Objectif de l'étude :** simuler le processus (A1), analyser la sensibilité à $\theta$ (A2), vérifier les formules théoriques (A3), estimer les paramètres par AR(1) (A4), appliquer à un spread financier réel (A5) et interpréter en termes de résilience géopolitique (Partie B).

### Diapositive 2 — Modèle mathématique (~1 min)
- **Équation :**
  $$dX_t = \theta(\mu - X_t)\,dt + \sigma\,dW_t$$
- **Les 4 éléments :**
  - $\theta > 0$ : vitesse de rappel vers la moyenne.
  - $\mu$ : moyenne de long terme (niveau d'équilibre).
  - $\sigma > 0$ : volatilité (intensité des chocs aléatoires).
  - $W_t$ : mouvement brownien standard.
- **Propriété clé :** loi conditionnelle gaussienne et loi stationnaire $\mathcal{N}\!\left(\mu, \frac{\sigma^2}{2\theta}\right)$.

### Diapositive 3 — Simulation exacte : Partie A1 (~1 min)
- **Paramètres :** $X_0 = 30$, $\mu = 20$, $\theta = 0.5$, $\sigma = 2$, $T = 10$, $\Delta t = 0.01$, $M = 100$ trajectoires (`seed = 42`).
- **Choix méthodologique :** **discrétisation exacte** plutôt qu'Euler-Maruyama, car elle utilise la solution analytique de l'EDS et supprime toute erreur de discrétisation temporelle (même pour un pas $\Delta t$ large).
- **Visuel :** `figures/simulation.png` — toutes les trajectoires partent de $30$, convergent vers $\mu = 20$ et fluctuent dans la bande théorique à 95 %.

### Diapositive 4 — Sensibilité au paramètre $\theta$ : Partie A2 (~1 min)
- **Expérience :** $\theta \in \{0.1,\; 0.5,\; 2.0\}$ à $\mu, \sigma, X_0$ fixés (mêmes chocs browniens pour isoler l'effet pur de $\theta$).
- **Observation :**
  - $\theta = 0.1$ ($\tau = 10$) : retour lent, la trajectoire reste longtemps éloignée de $20$.
  - $\theta = 0.5$ ($\tau = 2$) : retour modéré.
  - $\theta = 2.0$ ($\tau = 0.5$) : retour très rapide et dispersion réduite.
- **Visuel :** `figures/sensibilite_theta.png`.

### Diapositive 5 — Vérification théorique : Partie A3 (~1 min)
- **Formules :**
  - Variance stationnaire : $\text{Var}_\infty(X) = \frac{\sigma^2}{2\theta} = \frac{4}{1} = 4$.
  - Temps de relaxation : $\tau = \frac{1}{\theta} = 2$ (à $t=\tau$, l'écart initial est multiplié par $e^{-1} \approx 36.8\%$).
- **Résultats Monte-Carlo ($M = 10\,000$ trajectoires à $T = 10$) :**
  - Espérance à $T=10$ : empirique `20.06729` vs théorique `20.06738`.
  - Variance à $T=10$ : empirique `3.92537` vs théorique `3.99982` (stationnaire : `4.00000`).
  - Ratio d'amortissement à $t = \tau = 2$ : empirique `0.36599` vs théorique `0.36788`.
- **Visuel :** `figures/variance.png`.

### Diapositive 6 — Estimation par régression AR(1) : Partie A4 (~1 min)
- **Principe :** un processus OU échantillonné à pas $\Delta t$ suit exactement un AR(1) : $X_t = a + b X_{t-1} + \epsilon_t$.
- **Formules d'inversion :**
  $$\hat{\theta} = -\frac{\ln(\hat{b})}{\Delta t}, \qquad \hat{\mu} = \frac{\hat{a}}{1-\hat{b}}, \qquad \hat{\sigma} = \sqrt{\frac{2\hat{\theta}\hat{s}_\epsilon^2}{1-\hat{b}^2}}$$
- **Résultats ($T = 100, \Delta t = 0.01, n = 10\,000$) :** $\hat{\theta} = 0.5124$ (vrai $0.5$), $\hat{\mu} = 19.9198$ (vrai $20.0$), $\hat{\sigma} = 2.0069$ (vrai $2.0$).
- **Effet de la longueur $n$ :** pour $n=100$ ($T=1 < \tau$), $\hat{\theta}=1.2995$ est très imprécis ; l'erreur diminue fortement quand $T = n\Delta t \gg \tau$.
- **Visuel :** `figures/estimation_ar1.png`.

### Diapositive 7 — Application à une série réelle : Partie A5 (~1 min 15)
- **Données :** spread de taux souverains US 10 ans – 2 ans (`T10Y2Y`, source FRED), du `1976-06-01` au `2026-12-11` ($12\,629$ observations valides après nettoyage des $555$ jours fériés).
- **Diagnostic :** test ADF sur 50 ans : $\text{stat} = -3.13$, $p = 0.0244 < 0.05$ (stationnaire globalement).
- **Paramètres estimés (AR(1), $R^2 = 0.99746$) :**
  - $\hat{b} = 0.99875$, $\hat{\mu} = 0.808\%$ (moyenne empirique $0.843\%$).
  - $\hat{\theta} = 0.00125\text{ jour}^{-1}$ soit $0.315\text{ an}^{-1}$ ($\tau \approx 800$ jours ouvrés $\approx 3.17$ ans).
  - $\hat{\sigma} = 0.0460\text{ jour}^{-1/2}$ soit $0.730\text{ an}^{-1/2}$.
  - Variance empirique ($0.8301$) très proche de la variance stationnaire OU ($0.8449$).
- **Visuels :** `figures/serie_reelle.png` et `figures/comparaison_reelle.png`.

### Diapositive 8 — Retour à la moyenne et résilience géopolitique : Partie B (~1 min)
- **Grille de lecture géopolitique / économique :**
  - **$\mu$ :** niveau d'équilibre normal (taux de croissance tendanciel, spread d'équilibre, niveau de stabilité).
  - **$\theta$ :** **résilience** du pays ou du système après une crise.
    - **Pays A ($\theta = 2$, $\tau = 0.5$) :** forte résilience, absorption rapide du choc.
    - **Pays B ($\theta = 0.1$, $\tau = 10$) :** crise persistante, retour très lent vers la normale.
  - **$\sigma$ :** intensité des chocs exogènes et incertitude géopolitique.

### Diapositive 9 — Limites du modèle et extensions (~1 min)
- **Limites mises en évidence sur `T10Y2Y` :**
  - Hypothèse de paramètres $(\theta, \mu, \sigma)$ constants dans le temps.
  - Preuves empiriques : sur `2015–2026`, le test ADF donne $p = 0.4203$ (non-stationnarité locale), $\hat{\theta}(t)$ varie fortement sur fenêtre glissante de 5 ans, et les résidus ont des queues très épaisses ($\text{kurtosis} = 12.89$).
- **Extensions :**
  - **Modèle à changement de régime (*Markov-switching*)** : régimes calme vs crise.
  - **Vitesse de rappel variable $\theta(t)$** ou dépendant de l'état.
  - **Modèle à deux vitesses** (composante conjoncturelle rapide + tendance structurelle lente).

### Diapositive 10 — Conclusion (~30 s)
- Le processus OU offre un cadre mathématique simple, interprétable et analytiquement tractable pour modéliser le retour à la moyenne.
- Les simulations (A1–A3) valident rigoureusement la discrétisation exacte et les formules théoriques, et la régression AR(1) (A4) permet de calibrer le modèle sur données réelles (A5).
- L'application au spread US 10Y–2Y confirme sa pertinence à long terme tout en illustrant la nécessité de modèles plus riches en période de rupture structurelle.

---

## Préparation aux 5 minutes de questions du jury

1. **Qu'est-ce que le processus d'Ornstein-Uhlenbeck ?**  
   C'est un processus stochastique continu gaussien et markovien caractérisé par un retour vers une moyenne de long terme $\mu$ à une vitesse $\theta$, perturbé par un bruit brownien d'intensité $\sigma$.
2. **Quel est le rôle de $\theta$ par rapport à $\sigma$ ?**  
   $\theta$ contrôle la vitesse de rappel (et donc le temps de relaxation $\tau = 1/\theta$), tandis que $\sigma$ contrôle l'intensité instantanée des fluctuations aléatoires. Les deux déterminent la variance stationnaire $\sigma^2/(2\theta)$.
3. **Pourquoi choisir la discrétisation exacte plutôt qu'Euler-Maruyama ?**  
   Parce que l'EDS d'OU admet une solution analytique fermée : sa loi de transition est exactement gaussienne. On évite donc tout biais d'approximation numérique, même si $\Delta t$ est grand.
4. **Pourquoi la régression AR(1) permet-elle d'estimer un modèle en temps continu ?**  
   Parce que la solution exacte échantillonnée à pas constant $\Delta t$ s'écrit $X_t = a + b X_{t-1} + \epsilon_t$ avec $b = e^{-\theta\Delta t}$. Il existe une bijection entre $(a, b, s_\epsilon^2)$ et $(\theta, \mu, \sigma)$ dès que $0 < b < 1$.
5. **Pourquoi $\hat{\theta}$ est-il moins précis sur un échantillon court ($n=100$) que $\hat{\sigma}$ ?**  
   $\sigma$ mesure la variance locale des incréments (bien estimée avec beaucoup de pas rapprochés), alors que $\theta$ et $\mu$ gouvernent la dynamique de long terme : il faut une durée totale $T = n\Delta t$ nettement supérieure au temps de relaxation $\tau = 1/\theta$ pour observer plusieurs retours vers la moyenne.
6. **Le spread `T10Y2Y` suit-il parfaitement un processus OU ?**  
   À l'échelle de 50 ans, oui en première approximation (ADF $p=0.0244$, variance empirique $0.830$ vs variance OU $0.845$). Mais localement (2015–2026) et sur les chocs extrêmes (kurtosis $=12.89$), l'hypothèse de paramètres constants et de bruit gaussien est trop restrictive.
7. **Que signifie $\theta$ dans l'analyse de la résilience géopolitique ?**  
   Il quantifie la capacité d'un système économique ou politique à absorber un choc et revenir vers son niveau d'équilibre $\mu$.
