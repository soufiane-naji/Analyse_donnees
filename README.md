# Projet d'Analyse de Données : quels facteurs influencent la note en statistique ?

Université Hassan II · FSBM Casablanca · Module *Analyse de Données et classification* · Pr. CHEMLAL Yman · 2026-2027

Dans ce projet, j'analyse 300 étudiants (Biologie, Chimie, Informatique) avec trois méthodes : la **régression linéaire simple**, l'**ANOVA à un facteur** et le **test du khi-deux d'indépendance**. J'ai aussi fait les deux bonus de l'énoncé : la régression multiple et le test de Kruskal-Wallis.

Je me suis basé sur l'énoncé du projet (les zones TODO), le squelette `projet_etudiant.py` et le fichier `donnees_projet.csv`. Les données sont simulées. Je n'ai ni créé ni remplacé aucune donnée : le fichier original n'est jamais modifié.

## Contenu

| Fichier | À quoi il sert |
|---|---|
| `rapport_projet_statistique.docx` | Le rapport final (9 pages) |
| `projet_etudiant.ipynb` | Le notebook complet, déjà exécuté |
| `projet_etudiant.py` | Le même code en script, avec le squelette de l'énoncé complété |
| `donnees_projet.csv` | Les données originales, sans aucune modification |
| `donnees_projet_prepare.csv` | Les données originales + les colonnes `heures_etude_clean` et `valeur_aberrante_heures_etude` |
| `figures/` | Les 8 graphiques (PNG) |
| `resultats.json` | Les résultats importants, enregistrés par le script |
| `construire_notebook.py` | Reconstruit le notebook |
| `requirements.txt` | Les bibliothèques à installer |

## Comment l'exécuter

```bash
pip install -r requirements.txt        # Python 3.9 ou plus
python projet_etudiant.py              # lance toute l'analyse et recrée les figures, le CSV préparé et resultats.json
jupyter notebook projet_etudiant.ipynb # ou ouvrir le notebook puis faire Restart & Run All
```

Il faut mettre `donnees_projet.csv` dans le même dossier que le script. Il n'y a pas d'aléatoire, donc on obtient les mêmes résultats à chaque fois.

## Ma démarche

1. **Nettoyage** : il y a 6 valeurs manquantes dans `heures_etude` et 4 dans `heures_sommeil`. Je retire seulement les lignes concernées dans l'analyse qui utilise la variable, et je n'invente aucune valeur. Il y a aussi une valeur aberrante : l'étudiant n° 18 a écrit 95 h d'étude par semaine (Z ≈ 14). Je ne la corrige pas et je ne la supprime pas du fichier, je la mets de côté. Avec cette valeur, r = 0,40 ; sans elle, r = 0,68.
2. **Pour chaque test** : j'écris H0 et H1, je prends α = 0,05, je vérifie les conditions, je fais le calcul à la main, je le compare avec scipy (avec des `assert` dans le code), je décide (avec la valeur critique **et** la p-value) puis j'interprète.

## Résultats principaux

| Méthode | Résultat |
|---|---|
| Régression simple (n = 293) | note = 0,544 × heures + 6,20 ; r = 0,68 (relation modérée) ; R² = 0,46 ; la pente est significative (p < 0,0001), IC 95 % [0,48 ; 0,61] ; pour 10 h on prédit 11,65 ; pour 40 h on ne peut pas prédire (hors de la plage des données, et la note dépasserait 20) ; les résidus sont corrects (Shapiro p = 0,49) |
| Régression multiple (bonus) | avec la moyenne au bac en plus, R² = 0,51 |
| ANOVA (n = 300) | F(2 ; 297) = 29,8, plus grand que le F critique 3,03 ; p < 0,0001 ; η² = 0,17 ; Tukey : Informatique > Biologie > Chimie ; Kruskal-Wallis donne la même conclusion |
| Khi-2 logement × assiduité | χ² = 42,2 > 9,49 (ddl = 4) ; p < 0,0001 ; V = 0,27 → les deux variables sont liées |
| Khi-2 sexe × filière | χ² = 1,64 < 5,99 (ddl = 2) ; p = 0,44 ; V = 0,07 → on ne rejette pas H0 |

Ces résultats montrent des **liens** entre les variables, pas des causes. Les données sont simulées.

## À savoir

* Certains tests ne sont pas expliqués en détail dans les documents que j'avais, mais l'énoncé les demande, donc je les ai faits : le test de r et de la pente (statistique t de Student), l'intervalle de confiance de la pente, les tests de Shapiro-Wilk et de Levene, le test de Tukey, la condition E ≥ 5, le V de Cramér et le test de Kruskal-Wallis. Le notebook rappelle les formules utilisées.
