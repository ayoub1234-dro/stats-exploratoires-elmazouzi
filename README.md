# Test de Bechdel, budget et recettes des films

**Équipe :** Ayoub Elmazouzi (seul) · Statistiques exploratoires · 17 décembre 2026

**Jeu de données :** bechdel ([fiche](catalogue/bechdel/FICHE.md))

## Question

Les films qui réussissent le test de Bechdel ont-ils un budget différent ? Les films à gros budget font-ils plus de recettes dans le monde ? La part de films qui réussissent a-t-elle augmenté depuis 1970 ?

## Jeu de données

Données FiveThirtyEight (BechdelTest.com et The-Numbers.com), licence CC BY 4.0. Une ligne = un film sorti entre 1970 et 2013. 1 783 films gardés sur 1 794.

## Reproduire l'analyse

```bash
git clone https://github.com/ayoub1234-dro/stats-exploratoires-elmazouzi.git
cd stats-exploratoires-elmazouzi
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. Les films qui ratent le test ont un budget médian plus élevé : 44,9 M$ contre 31,7 M$ (p = 6,2 × 10⁻¹¹, effet plutôt faible).
2. Budget et recettes mondiales montent ensemble (Spearman = 0,699).
3. La réussite passe de 26,4 % (années 1970) à 48,6 % (années 2000), puis 44,8 % (années 2010).

![Budget selon la réussite au test](figures/budget_selon_test.png)

*Le budget médian est plus élevé pour les films qui ratent le test, mais les deux groupes se chevauchent beaucoup.*

## Limites

- Films ajoutés par des volontaires : échantillon non aléatoire.
- Un lien ne prouve pas une cause, et le genre du film manque dans les données.

## Répartition du travail

Projet réalisé seul.

## Usage de l'IA

J'ai utilisé Claude tout au long du projet : choix du jeu et des questions, code des parties 1 à 5, explication des notions, aide pour Git. Il a aussi reformuler une grande partie des textes et des interprétations, souvent à partir de mes réponses, ainsi que ce README. J'ai exécuté le notebook. Claude a aussi relu le dépôt, puis fait le nettoyage final et la dernière exécution.

## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code : modèle du cours et Claude (parties 1 à 5).