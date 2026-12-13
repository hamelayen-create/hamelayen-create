# Rayane Hamel

Licence de mathématiques, Sorbonne Université. Passionné par le cerveau et les marchés.

**Mon fil rouge : les maths appliquées aux neurosciences et à la finance.** Les mêmes outils servent des deux côtés : équations différentielles, probabilités, statistiques et apprentissage automatique. Ils servent à modéliser un neurone, à décoder un signal cérébral ou à mesurer le risque d'un portefeuille.

### Projets

| Projet | Domaine | En bref |
|---|---|---|
| [**Hawkes : neurones et marchés**](https://github.com/hamelayen-create/hawkes-neurones-marches) | Probabilités · neurosciences · microstructure | Processus auto-excitant estimé par maximum de vraisemblance (codé à la main, en O(N)). Sur une heure de transactions BTC/USDT : mémoire à trois échelles (4 ms, 53 ms, 3 s) et taux de branchement 0,87. Sur 5 000 neurones simulés, ce taux passe de 0 à 0,83 selon le nombre de neurones observés. |
| [**Échecs : temps de réflexion et diffusion**](https://github.com/hamelayen-create/echecs-diffusion-decision) | Sciences cognitives · probabilités | Modèle de diffusion de Ratcliff ajusté sur 515 000 coups Lichess. Le niveau agit sur la vitesse d'accumulation (×3 entre moins de 1 200 et 1 800–2 100 Elo, à temps égal), la cadence sur le seuil de décision (×2 entre 1 et 10 minutes). |
| [**Cochlée et hauteur : de l'oreille à l'implant**](https://github.com/hamelayen-create/cochlee-hauteur) | Neurosciences computationnelles · signal | Modèle de cochlée (gammatone, cellules ciliées) en NumPy pur : il entend la fondamentale absente et retrouve seul la règle de de Boer (pente 0,128 contre 0,125). Plus robuste que YIN en bande téléphonique bruitée ; un implant simulé transmet le timbre des voyelles (90 %) mais perd la hauteur. |
| [**Pouvoir de vote : UE et collège électoral**](https://github.com/hamelayen-create/pouvoir-de-vote) | Théorie des jeux · probabilités | Indices de Banzhaf et de Shapley-Shubik exacts par programmation dynamique. Au Conseil de l'UE, un citoyen maltais pèse 2,6 fois plus qu'un citoyen belge ; le compromis de Jagellon (quota 61,5 %) égalise tout le monde à 0,2 % près. Aux États-Unis, qui pèse le plus s'inverse selon que les électeurs sont indépendants ou corrélés. |
| [**Football : Dixon-Coles contre les bookmakers**](https://github.com/hamelayen-create/football-dixon-coles) | Statistique · marchés de paris | Modèle de Poisson corrigé, prévu hors échantillon sur 5 254 matchs de Ligue 1 et de Premier League. Sans public (2020-2021), l'avantage du terrain disparaît. Le modèle est bien calibré mais moins précis que Pinnacle : il perd 6,5 % par pari, et le critère de Kelly mène à la ruine faute de miser une fraction. |
| [**Poker : équilibre de Nash et prix de l'exploitation**](https://github.com/hamelayen-create/poker-cfr) | Théorie des jeux · apprentissage en ligne | Minimisation du regret (CFR, CFR+, DCFR) codée à la main : solution exacte de Kuhn retrouvée, Leduc hold'em résolu à 0,005 millijeton près. Contre un adversaire connu, la réponse de Nash restreinte capture 70 % du gain maximal en ne risquant que 0,01 jeton par main. |
| [**Options exotiques par Monte-Carlo**](https://github.com/hamelayen-create/options-exotiques-monte-carlo) | Finance quantitative | Mémoire de 25 pages sur le call asiatique et le call down-and-out. La variable de contrôle de Kemna–Vorst divise la variance par 1 298 : un million de trajectoires suffisent là où le Monte-Carlo naïf en demanderait 1,3 milliard. |
| [**Simulation de neurones**](https://github.com/hamelayen-create/simulation-neurones) | Maths · neurosciences | Neurone de Hodgkin-Huxley : seuil de décharge à 6,26 µA/cm², saut direct à 49 Hz (type II). Réseau de 5 000 neurones à impulsions : la fréquence passe de 314 à 17 Hz quand l'inhibition augmente. |
| [**Maths appliquées L3/M1**](https://github.com/hamelayen-create/maths-appliquees-l3-m1) | Finance · physique · informatique | Neuf projets avec code, tests et figures : Black–Scholes, Markowitz, volatilité implicite, EDP, Schrödinger, PageRank. |

### En cours (janvier 2027)

- [**Décodeur EEG main gauche / main droite**](https://github.com/hamelayen-create/decodeur-eeg) : deviner à partir de l'EEG la main qu'une personne imagine bouger (CSP + LDA / SVM, données PhysioNet).
- [**Analyse de portefeuille**](https://github.com/hamelayen-create/analyse-portefeuille) : prolonge le projet Markowitz avec des données réelles, la VaR et la CVaR par Monte-Carlo, et une application Streamlit en ligne.

### Compétences

- **Python** : NumPy, SciPy, pandas, scikit-learn, Matplotlib, pytest
- **Probabilités et statistiques** : simulation de Monte-Carlo, réduction de variance, processus de Poisson et de Hawkes, maximum de vraisemblance
- **Finance quantitative** : Black–Scholes, volatilité implicite, options exotiques, Markowitz
- **Machine learning** : classification, validation croisée, apprentissage en ligne (minimisation du regret), théorie des jeux
- **Modélisation** : équations différentielles (EDO et EDP), méthodes numériques, optimisation
