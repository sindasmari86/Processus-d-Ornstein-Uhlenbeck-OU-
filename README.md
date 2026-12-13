# Projet 2 — Processus d'Ornstein-Uhlenbeck (Master 1 Data Science)

Ce dépôt contient l'intégralité du mini-projet universitaire sur le **processus d'Ornstein-Uhlenbeck (OU)** : simulation stochastique exacte, analyse de sensibilité, vérification théorique par Monte-Carlo, estimation des paramètres par régression AR(1), application à une série financière réelle issue de la FRED, ainsi que les supports de présentation orale.

## Structure du projet

```text
projet proba/
├── data/
│   └── serie_reelle.csv                  # Spread de taux US 10Y-2Y (FRED : T10Y2Y, 1976–2026)
├── notebooks/
│   └── Projet_OU.ipynb                   # Notebook principal complet et exécuté (A1 à A5 + B)
├── figures/
│   ├── simulation.png                    # A1 : 100 trajectoires simulées (discrétisation exacte)
│   ├── sensibilite_theta.png             # A2 : Influence de θ ∈ {0.1, 0.5, 2.0}
│   ├── variance.png                      # A3 : Distribution finale et convergence de la variance
│   ├── estimation_ar1.png                # A4 : Convergence des estimateurs AR(1) selon n
│   ├── serie_reelle.png                  # A5 : Série réelle T10Y2Y (1976–2026)
│   └── comparaison_reelle.png            # A5 : Simulation calibrée, résidus et θ̂(t) glissant
├── presentation/
│   ├── Expose_Ornstein_Uhlenbeck.pptx    # Diaporama PowerPoint (10 diapositives)
│   └── expose_OU.md                      # Script d'exposé oral (10 min) + réponses aux questions
├── requirements.txt                      # Dépendances Python
└── README.md
```

## Contenu du projet

- **Théorie & A1 (Simulation exacte)** : modélisation par l'EDS $dX_t = \theta(\mu - X_t)\,dt + \sigma\,dW_t$, justification de la discrétisation exacte par rapport au schéma d'Euler-Maruyama, simulation de 100 trajectoires (`seed = 42`).
- **A2 (Sensibilité à $\theta$)** : comparaison de $\theta \in \{0.1, 0.5, 2.0\}$ à chocs aléatoires communs.
- **A3 (Vérification théorique)** : validation Monte-Carlo ($10\,000$ trajectoires) de la variance stationnaire $\sigma^2/(2\theta) = 4$ et du temps de relaxation $\tau = 1/\theta = 2$.
- **A4 (Estimation AR(1))** : inversion exacte du modèle autorégressif $X_t = a + b X_{t-1} + \epsilon_t$ pour retrouver $(\hat{\theta}, \hat{\mu}, \hat{\sigma})$ et étude de convergence selon la taille d'échantillon ($n \in \{100, \dots, 10\,000\}$).
- **A5 (Application réelle)** : analyse du spread souverain américain 10 ans – 2 ans (`T10Y2Y`, $12\,629$ observations quotidiennes valides du `1976-06-01` au `2026-12-11`), test de stationnarité ADF ($p = 0.0244$ sur 50 ans vs $p = 0.4203$ sur 2015–2026), estimation AR(1) et analyse critique des limites (non-constance de $\theta(t)$, queues épaisses avec excès de kurtosis $= 12.89$).
- **Partie B (Exposé & Résilience géopolitique)** : diaporama PowerPoint et support oral de 10 minutes + préparation aux 5 minutes de questions.

## Exécution

Un environnement virtuel `.venv` prêt à l'emploi a été configuré à la racine du projet. Pour ouvrir ou ré-exécuter le notebook :

```powershell
.\.venv\Scripts\python.exe -m jupyter notebook notebooks\Projet_OU.ipynb
```

Ou pour installer les dépendances dans un autre environnement Python :

```powershell
pip install -r requirements.txt
```
