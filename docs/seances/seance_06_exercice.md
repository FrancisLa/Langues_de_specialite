# Séance 6 — Analyse des données : choisir, mettre en œuvre, contrôler et documenter vos analyses

Cours : Langues de spécialité — Enseignant : Francis Lareau

Ce sixième travail comporte cinq étapes : écrire un plan d’analyse adapté à votre question, décrire votre corpus préparé, mettre en œuvre l’analyse principale sur le corpus prévu, compléter par une comparaison ou une visualisation lorsque votre question l’exige, puis retourner aux textes et documenter vos sorties.

Vous partez de votre corpus préparé à la séance 5. Le notebook du professeur est une démonstration : vous écrivez votre propre code, adapté à votre question, à votre unité d’analyse et à vos données.

**Vous n’avez pas à faire une analyse thématique ni une recherche d’information.** Ces méthodes sont présentées en classe parce qu’elles illustrent une démarche : choisir une méthode, la paramétrer, la contrôler et revenir aux textes. Vous retenez les analyses qui permettent de répondre à *votre* question.

Échéance : prochain cours (séance 7).

## 1. Préparer votre travail

### Matériel de départ

- Le dossier `chaine/05_analyse/` et son `README.md`.
- Vos fichiers des étapes précédentes : question et cadre, plan de corpus, plan de métadonnées et documentation de préparation.
- Votre corpus préparé, vos matrices ou autres représentations, avec leurs index et leur registre de transformations.
- Le notebook de démonstration `analyse_exemple.ipynb`.
- L’exemple de production `analyse_exemple.md` : un exemple construit de plan, de fiches, de configurations, de journaux et d’extraits. Il ne doit pas être présenté comme votre propre recherche.
- Votre environnement de travail, avec les bibliothèques et les modèles documentés à l’étape 04.

### Productions attendues

| Élément | Travail demandé |
|---|---|
| `chaine/05_analyse/plan_analyse.md` | Relier chaque analyse à une question, une unité, une méthode, des sorties, des contrôles et des limites |
| `chaine/05_analyse/code/` | Conserver vos notebooks, scripts ou protocoles manuels avec un README bref |
| `chaine/05_analyse/configurations/` | Versionner les paramètres qui influencent les résultats |
| `chaine/05_analyse/sorties_intermediaires/` | Enregistrer les sorties nommées, versionnées et reliées à leur analyse |
| `chaine/05_analyse/sorties_intermediaires/journal_execution.csv` | Tracer les exécutions importantes, sans leur donner le statut `valide` avant contrôle |
| `resultats/extraits/` | Conserver les passages que vous prévoyez de citer, avec leur origine |
| `journal/journal_de_bord.md` | Expliquer les décisions, essais, résultats inattendus et usages d’IA |

Les noms de fichiers, de colonnes, de variables et de configurations ne sont pas imposés. Documentez ceux que vous choisissez. Le README de l’étape 05 précise que tous les éléments ne sont pas obligatoires : retirez ou adaptez ceux qui ne correspondent pas à votre projet.

Les fichiers de la séance 5 et les sources ne sont pas modifiés. Chaque analyse produit une nouvelle sortie identifiable, reliée aux données qui l’ont produite.

## 2. Rédiger un plan d’analyse

### Partir de la question

1. Relisez votre question principale et vos sous-questions.
2. Pour chacune, notez l’observable qu’il faut examiner : fréquences, catégories, passages, groupes de documents, relations entre unités, similarités.
3. Associez à chaque observable une analyse possible, son unité et sa sortie.
4. Distinguez les analyses principales, secondaires, descriptives, diagnostiques et exploratoires.
5. Notez ce que chaque analyse ne permettra pas de conclure.

Le tableau suivant n’est pas une liste de méthodes obligatoires. Il montre que la méthode dépend de la question.

| Si votre question porte sur… | Analyses possibles | Retour au texte nécessaire |
|---|---|---|
| Les thèmes d’un corpus | Modélisation thématique, spécificités, comparaison de groupes | Lire des articles et passages représentatifs |
| La formulation d’une recommandation | Concordances, annotation, proportions par catégorie | Lire toutes les occurrences ou un échantillon justifié |
| Les citations | Contextes de citation, catégories, comparaison par section ou genre | Lire les contextes et noter les cas ambigus |
| Les différences entre genres ou périodes | Comparaison de fréquences, tableaux croisés, spécificités | Vérifier que quelques documents ne dominent pas |
| La présence d’un phénomène dans des documents | Requête, score, recherche structurée | Lire les résultats classés et estimer l’erreur sur un échantillon |

Une méthode n’est pas choisie parce qu’elle est disponible dans un logiciel. Si vous utilisez une méthode du notebook, justifiez sa pertinence pour votre question. Si votre méthode n’y figure pas, décrivez-la avec la même précision.

### Rédiger le plan

Dans `plan_analyse.md`, indiquez : la version, la question, les sous-questions, les données utilisées, l’unité d’analyse, les méthodes prévues avec leur statut, les sorties attendues, les contrôles prévus et les limites attendues. La structure est donnée dans le README de l’étape 05 ; `analyse_exemple.md` en montre un exemple renseigné. Renvoyez aux fichiers des étapes précédentes plutôt que de les recopier.

Le plan peut être révisé après les premiers essais. Les révisions importantes sont datées et consignées dans le journal.

## 3. Décrire votre corpus préparé

Avant de chercher des régularités, décrivez ce que vous analysez. Cette description fixe les dénominateurs de toutes vos analyses.

### Ce qu’il faut faire

1. Chargez vos données préparées et vérifiez que les lignes, les identifiants et les index correspondent.
2. Comptez les documents ou les unités réellement disponibles pour l’analyse, ceux qui sont exclus et ceux dont une information manque.
3. Décrivez les variables utiles à votre question : numéro, période, auteur, genre, langue, source ou autre.
4. Décrivez la taille des textes ou des unités.
5. Repérez les groupes très petits, les documents très longs et les valeurs manquantes.
6. Enregistrez le tableau dans une sortie intermédiaire versionnée.

### Contrôle

- Le nombre d’unités analysées est-il égal à celui annoncé dans la préparation ?
- Un document absent ou vide est-il identifiable ?
- Les groupes que vous voulez comparer ont-ils des tailles compatibles ?
- Les unités sont-elles indépendantes ou existe-t-il des paires, doublons ou republications ?

Une comparaison de groupes sans effectifs ni dénominateurs n’est pas interprétable.

## 4. Mettre en œuvre l’analyse principale

### Paramétrer sans cacher les choix

1. Listez les paramètres qui influencent le résultat : filtres, seuils, nombre de groupes, taille de fenêtre, requête, graine aléatoire ou autre.
2. Justifiez chaque valeur par la question, par un test ou par une limite technique.
3. Placez ces paramètres dans une configuration versionnée ou dans un protocole explicite.
4. Ne modifiez pas silencieusement un seuil ou un filtre. Créez une nouvelle version de la sortie lorsque vous changez une valeur.

### Enregistrer les sorties

Utilisez la convention du README : analyse, identifiant, description et version. Une sortie est enregistrée dans `sorties_intermediaires/` et non directement dans `resultats/`. Un fichier final n’est copié ou généré dans `resultats/` qu’une fois son statut, sa procédure et ses contrôles établis.

### Cas particuliers selon votre méthode

**Si vous utilisez une modélisation thématique ou un regroupement.** Comparez plusieurs valeurs du nombre de groupes. Lisez les formes et les articles ou segments représentatifs de chaque groupe. Ne nommez pas un groupe avant d’avoir lu des passages. Vérifiez si quelques documents portent presque tout le poids d’un groupe. Testez la stabilité avec d’autres graines.

**Si vous utilisez une requête ou une recherche d’information.** Documentez la requête, les formes utilisées, le modèle de similarité ou de repérage, le seuil et le nombre de résultats. Lisez les résultats classés et conservez des exemples pertinents, non pertinents et ambigus. Un score ne mesure pas la pertinence sans lecture.

**Si vous utilisez des concordances ou une annotation.** Indiquez les formes ou règles de repérage, la taille du contexte, la sélection des cas lus, le guide d’annotation et la résolution des cas ambigus. Distinguez le repérage automatique de la décision d’interprétation.

**Si vous utilisez un classifieur, un modèle ou un LLM.** Documentez l’objectif, les entrées, la référence utilisée pour juger les sorties, le modèle et sa version, les paramètres, les exécutions, les erreurs et les limites. Pour un LLM, ajoutez les données transmises, le prompt ou son gabarit et la sortie conservée ou rejetée. Ne transmettez pas à un service externe des documents dont l’usage n’est pas autorisé. Une sortie générée n’est pas une observation du corpus sans contrôle.

**Si votre analyse est manuelle ou dans un logiciel à interface graphique.** Documentez la personne responsable, les unités examinées, les règles de lecture, les réglages, les décisions, les cas ambigus et les contrôles.

## 5. Comparer selon une variable ou compléter l’analyse

Une analyse secondaire est utile lorsque votre question suppose une comparaison ou lorsqu’elle éclaire le résultat principal. Elle n’est pas obligatoire.

### Choisir la variable

Choisissez la variable de comparaison à partir de votre question : numéro, période, auteur, genre, public, institution, langue ou autre. Vérifiez qu’elle a été extraite ou construite de façon traçable à l’étape 04.

### Avant de comparer

- Les groupes ont-ils des tailles comparables ? Notez l’effectif de chaque groupe.
- Les unités sont-elles comparables et indépendantes ?
- La variable est-elle confondue avec une autre ? Par exemple, deux auteurs peuvent avoir un même nom.
- Un document peut-il compter plusieurs fois, comme un article à plusieurs auteurs ?
- La différence est-elle répartie ou concentrée dans quelques documents ?
- Les mesures sont-elles des nombres bruts, des proportions, des moyennes ou des scores ? Choisissez-en une adaptée aux tailles.

Une moyenne calculée sur un seul document n’est pas une tendance.

### Formuler le résultat

Précisez l’unité, le nombre d’unités, le dénominateur, la période, le sous-corpus, les filtres, les valeurs manquantes et la mesure. Évitez d’attribuer une intention, une évolution ou une cause à partir d’une simple différence observée dans un corpus limité. `analyse_exemple.md` donne une formulation insuffisante et une formulation améliorée.

## 6. Visualiser vos données

Une figure sert à lire un tableau ou à repérer un problème. Elle n’est pas un résultat tant que ses données, ses paramètres et son interprétation ne sont pas contrôlés.

1. Choisissez une figure par question précise : répartition, comparaison, évolution, distribution, similarité ou concentration.
2. Nommez l’unité, la mesure, le groupe et l’effectif dans le titre, les axes ou la légende.
3. Conservez le tableau qui produit la figure.
4. Indiquez les valeurs manquantes et les groupes retirés.
5. Évitez les échelles ou les couleurs qui suggèrent une différence que les effectifs ne permettent pas de soutenir.
6. Pour une projection en deux dimensions, indiquez la méthode et la part de variation qu’elle représente, et n’interprétez pas la proximité visuelle comme une preuve de regroupement.

Enregistrez d’abord les figures dans les sorties intermédiaires. Copiez dans `resultats/figures/` seulement celles que vous gardez après contrôle.

## 7. Retourner aux textes

Les scores, fréquences, projections et classements orientent la lecture. Ils ne remplacent pas les contextes. Pour chaque résultat important :

1. identifiez la forme, la catégorie, le groupe ou le document saillant ;
2. extrayez les occurrences ou passages avec leur contexte ;
3. triez-les selon une propriété pertinente ;
4. lisez un échantillon ou l’ensemble, selon le volume ;
5. notez les usages, ambiguïtés et contre-exemples ;
6. conservez les extraits pertinents dans `resultats/extraits/` ;
7. écrivez ce que la lecture confirme, nuance ou contredit.

Indiquez comment vous avez sélectionné les passages lus. Si l’échantillon est choisi pour illustrer une thèse, dites-le : il ne représente pas le corpus.

## 8. Contrôler vos sorties avant la validation

L’étape 06 approfondira les contrôles. Ici, vous préparez les éléments nécessaires et réalisez les vérifications de base.

| Question | Ce que vous préparez ou vérifiez |
|---|---|
| Le résultat se reproduit-il ? | Configuration, version du code, graine, ordre d’exécution et fichiers d’entrée |
| Les unités analysées sont-elles les bonnes ? | Alignement des identifiants et liste des exclusions |
| Une erreur de préparation explique-t-elle le résultat ? | Lien avec le registre de transformations et les limites connues |
| Le résultat dépend-il d’un paramètre ? | Une ou plusieurs valeurs alternatives testées, ou justification de ne pas le faire |
| Quelques documents dominent-ils ? | Tableau par document ou par groupe |
| Les textes confirment-ils l’interprétation ? | Extraits et contre-exemples |
| La méthode répond-elle à la question ? | Plan d’analyse, limites et décisions de révision |

Distinguez les vérifications automatiques de la lecture réelle d’exemples. N’inscrivez pas un contrôle comme réalisé s’il ne l’est pas.

### Statut des analyses

Indiquez le statut de chaque analyse dans le plan et dans le journal d’exécution :

| Statut | Usage |
|---|---|
| Principale | Répond directement à la question, selon une procédure définie avant ou pendant les premiers essais |
| Secondaire | Éclaire une sous-question ou contextualise le résultat principal |
| Descriptive | Décrit le corpus ou les données |
| Diagnostique | Vérifie un problème technique ou méthodologique |
| Exploratoire | Génère des hypothèses ou explore une régularité inattendue |
| Provisoire | Essai non retenu ou sortie temporaire |

Un résultat exploratoire peut être utile, mais il doit être identifié comme tel.

## 9. Documenter vos analyses

Complétez les fichiers suivants sans recopier leurs contenus de l’un à l’autre :

- `plan_analyse.md` : analyses prévues, justifiées et révisées ;
- fiche ou README de chaque analyse : statut, question, données, unité, méthode, paramètres, procédure, sorties, contrôles, limites et lien vers le journal ;
- `configurations/` : paramètres versionnés ;
- `code/README.md` : données d’entrée, ordre d’exécution, cellules importantes, fichiers produits, sorties finales ou exploratoires et limites connues ;
- `journal_execution.csv` : date, analyse, entrée, configuration, version du code, sortie, statut, responsable et commentaire ;
- `journal/journal_de_bord.md` : décisions importantes.

Un notebook ne doit pas être le seul moyen de reproduire un résultat principal s’il dépend d’un ordre d’exécution caché, de variables créées ailleurs ou de fichiers locaux non documentés. Prévoyez un script, un protocole ou un notebook rédigé pour être exécuté dans l’ordre depuis les données d’entrée.

`analyse_exemple.md` montre le plan (§ 3), les fiches (§ 4), les configurations (§ 5), la documentation du code (§ 6), le journal d’exécution (§ 7), les extraits et la traçabilité (§ 8) et deux entrées de journal (§ 9). Ces exemples ne reprennent pas nécessairement vos méthodes.

## 10. Mettre à jour le dépôt et le journal

### Dépôt

1. Au début du travail, vérifiez le bon dépôt dans GitHub Desktop, puis faites *Fetch origin* et *Pull origin* si nécessaire.
2. Enregistrez votre code, vos configurations, vos fiches et vos sorties partageables dans votre copie locale.
3. Avant chaque commit, examinez les fichiers et les sorties de notebook. Les affichages peuvent contenir des textes complets, des chemins personnels ou du contenu non partageable.
4. Faites un commit avec un message précis, par exemple :

```text
Ajoute le plan d’analyse et la description du corpus préparé
```

Puis, après l’analyse principale :

```text
Documente l’analyse principale, ses paramètres et ses sorties intermédiaires
```

5. Faites *Push origin*, puis vérifiez les fichiers sur GitHub.

Les sorties qui contiennent des extraits, des textes ou des données dérivées peuvent exposer le contenu des sources. Ne les versez pas dans Git sans vérifier le droit de redistribution ; documentez leur emplacement et les contrôles effectués.

### Journal de recherche

Ajoutez une entrée pour les décisions importantes, notamment :

- le choix d’une méthode ou son abandon ;
- la révision d’un paramètre, d’un seuil, d’un filtre ou d’une unité ;
- un résultat inattendu ;
- un problème de comparaison ou d’effectif ;
- un retour au texte qui modifie une interprétation ;
- un contre-exemple ;
- un retour à la préparation ;
- un usage substantiel d’une IA.

Décrivez l’observation, les options, la décision, sa justification, le contrôle et la conséquence. Liez l’entrée au plan, à la configuration, à la sortie ou à la version du code concernée. Si vous utilisez une IA, indiquez l’outil, la tâche, les données transmises, la sortie gardée ou rejetée et vos vérifications. Vous devez pouvoir expliquer chaque analyse retenue.

## 11. Checklist

- [ ] J’ai relu le README d’analyse, ma question, mon plan de corpus et la documentation de préparation.
- [ ] Mon plan d’analyse relie chaque analyse à une question ou sous-question.
- [ ] Mes analyses sont choisies selon ma question, pas parce qu’elles apparaissent dans le notebook.
- [ ] J’ai décrit mon corpus préparé avec ses dénominateurs, ses exclusions et ses valeurs manquantes.
- [ ] J’ai appliqué l’analyse au corpus prévu, ou documenté ce qui manque et pourquoi.
- [ ] Mes paramètres sont justifiés et versionnés.
- [ ] Mes sorties intermédiaires sont nommées avec leur analyse et leur version.
- [ ] Mes comparaisons de groupes indiquent les effectifs et vérifient la concentration.
- [ ] Mes figures nomment l’unité, la mesure et l’effectif, et conservent leur tableau source.
- [ ] J’ai lu des passages pour confronter mes résultats aux textes et conservé les extraits utiles.
- [ ] Les résultats principaux, secondaires, descriptifs, diagnostiques et exploratoires sont distingués.
- [ ] Mon journal d’exécution n’indique pas `valide` avant un contrôle humain.
- [ ] Je peux reproduire ou refaire mon résultat principal depuis les données d’entrée.
- [ ] Les décisions, essais, résultats inattendus et usages d’IA sont consignés dans le journal.
- [ ] Les fichiers contenant des textes ou des dérivés ne vont pas dans Git sans droit de redistribution.
- [ ] Je n’ai présenté aucun résultat du notebook du professeur comme le mien.

## 12. Pour le prochain cours

Apportez votre plan d’analyse, votre code, vos configurations, vos sorties intermédiaires, votre journal d’exécution et quelques extraits que vous avez lus. Préparez trois ou quatre cas à discuter : un résultat surprenant, un groupe très petit, un paramètre qui change beaucoup le résultat, un contre-exemple ou une interprétation qui vous semble trop forte.

L’étape suivante de la chaîne est la validation. Elle examinera si vos résultats se reproduisent, s’ils dépendent d’un paramètre, si les textes confirment l’interprétation et si la méthode répond à la question. Si une analyse reste bloquée, apportez le message exact, la configuration et la sortie concernées.
