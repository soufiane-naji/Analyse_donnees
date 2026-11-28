# Projet d'Analyse de Données : quels facteurs influencent la note en statistique ?

Université Hassan II · FSBM Casablanca · Module *Analyse de Données et classification* · Pr. CHEMLAL Yman · 2026-2027

Analyse de 300 étudiants (Biologie, Chimie, Informatique) avec les trois méthodes du cours : **régression linéaire simple**, **ANOVA à un facteur**, **khi-deux d'indépendance** (+ bonus de l'énoncé : régression multiple, Kruskal-Wallis).

**Sources utilisées, et elles seules** : l'énoncé du projet (zones TODO), le squelette `projet_etudiant.py`, `donnees_projet.csv` et les polycopiés de cours (parties 1 à 6). Notations et formules sont celles du cours (y = ax + b, SSbtw/SSwi, σ calculé avec division par n, force de r : faible 0–0,3 / modérée 0,3–0,7 / forte 0,7–1, etc.).
Les données sont simulées ; **aucune donnée n'a été générée ni remplacée** : le fichier original n'est jamais modifié.

## Contenu

| Fichier | Rôle |
|---|---|
| `rapport_projet_statistique.pdf` | Rapport (7 pages). **Compléter noms et groupe sur la page de garde.** |
| `projet_etudiant.ipynb` | Notebook complet, déjà exécuté |
| `projet_etudiant.py` | Même code en script (cellules `# %%`), squelette de l'énoncé complété |
| `donnees_projet.csv` | Données originales, intactes |
| `donnees_projet_prepare.csv` | Colonnes originales + `heures_etude_clean` + `valeur_aberrante_heures_etude` |
| `figures/` | 8 graphiques (PNG) |
| `resultats.json` | Résultats clés exportés par le script (source des chiffres du rapport) |
| `construire_notebook.py`, `generer_rapport.py` | Reconstruisent le notebook et le PDF |
| `requirements.txt` | Dépendances |

## Exécution

```bash
pip install -r requirements.txt        # Python >= 3.9
python projet_etudiant.py              # toute l'analyse ; régénère figures/, CSV préparé, resultats.json
jupyter notebook projet_etudiant.ipynb # ou ouvrir le notebook (Restart & Run All)

# Optionnel
python construire_notebook.py          # reconstruit le notebook exécuté
python generer_rapport.py              # reconstruit le PDF (police DejaVu, chemin Linux : adapter FD sous Windows/macOS)
```
`donnees_projet.csv` doit être dans le même dossier que le script. Aucun aléa : résultats identiques à chaque exécution.

## Démarche

1. **Nettoyage** (collecter → nettoyer → analyser → décider) : 6 valeurs manquantes (`heures_etude`) et 4 (`heures_sommeil`) → lignes retirées uniquement dans l'analyse qui utilise la variable, sans imputation. 1 valeur aberrante (étudiant n° 18 : 95 h/semaine, Z ≈ 14) → **isolée** (colonne indicatrice + `heures_etude_clean`), ni corrigée ni supprimée du fichier, conformément au conseil du cours (partie 2 : « isolez-les »). Effet mesuré : r = 0,40 avec, 0,68 sans.
2. **Pour chaque test** : H0/H1, α = 0,05, conditions, calcul à la main avec les formules du cours, comparaison avec scipy (`assert` dans le code), décision (valeur critique **et** p-value), interprétation.

## Résultats principaux

| Méthode | Résultat |
|---|---|
| Régression simple (n = 293) | note = 0,544 × heures + 6,20 ; r = 0,68 (modérée) ; R² = 0,46 ; pente significative (p < 0,0001), IC 95 % [0,48 ; 0,61] ; prédiction 10 h : 11,65 ; 40 h : impossible (hors plage, > 20) ; résidus OK (Shapiro p = 0,49) |
| Régression multiple (bonus) | + moyenne au bac : R² = 0,51 |
| ANOVA (n = 300) | F(2 ; 297) = 29,8 > F critique 3,03 ; p < 0,0001 ; η² = 0,17 ; Tukey : Informatique > Biologie > Chimie ; Kruskal-Wallis concordant |
| Khi-2 logement × assiduité | χ² = 42,2 > 9,49 (ddl 4) ; p < 0,0001 ; V = 0,27 → variables dépendantes |
| Khi-2 sexe × filière | χ² = 1,64 < 5,99 (ddl 2) ; p = 0,44 ; V = 0,07 → H0 non rejetée |

Ces résultats décrivent des **associations**, non des causalités (partie 3, ch. 14), sur des données simulées.

## Points à connaître

* **Demandés par l'énoncé mais non détaillés dans les polycopiés fournis** : test de r et test de la pente (statistique t de Student), intervalle de confiance de la pente, tests de Shapiro-Wilk et de Levene, Tukey HSD, condition E ≥ 5, V de Cramér, Kruskal-Wallis. Ils sont inclus parce que les TODO les exigent ; les formules utilisées sont rappelées dans le notebook.
* **Retiré par rapport à la première version** (car absent de l'énoncé et du cours) : corrélation de Spearman, courbe quadratique, distance de Cook, test de Levene sur les résidus, test de Welch sur les valeurs manquantes, ω², f de Cohen, ε², test de Bartlett, intervalles de prédiction, R² ajusté et tests F de la régression multiple, résidus standardisés du khi-2, graphique de Tukey, histogramme des résidus, seuils de Cohen pour η².
