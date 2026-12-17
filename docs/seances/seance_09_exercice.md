# Séance 9 — Rédiger l’article au format IMRaD

**Cours :** Langues de spécialité  
**Enseignant :** Francis Lareau  
**Échéance :** prochain cours

## Aperçu

Cette fiche applique la séance 9 à votre projet. Vous ne partez pas d’un article vide : vous disposez déjà d’une question, d’une chaîne de traitement, de résultats produits et validés, d’un dossier de résultats et d’un journal. Le travail consiste maintenant à transformer cet ensemble en un article scientifique lisible, cohérent et proportionné à ce que votre enquête permet de conclure.

L’article ne doit pas raconter le projet dans l’ordre chronologique de vos scripts. Il doit répondre à une question de recherche en organisant les éléments selon les besoins du lecteur : pourquoi la question mérite d’être étudiée, comment le phénomène a été rendu observable, quelles observations ont été produites, puis ce que ces observations permettent de conclure.

Le fil directeur est le suivant : les sections IMRaD ne sont pas une copie des dossiers de la chaîne. Elles redistribuent les mêmes décisions selon une logique argumentative. Les Méthodes expliquent comment la question a été rendue observable ; les Résultats présentent ce qui a été observé ; la Discussion évalue ce que ces observations permettent de soutenir.

## 1. Point de départ

Travaillez dans le dossier `article/` de votre dépôt et gardez ouverts les documents suivants :

- `article/README.md`, qui définit le contrat de l’article, ses sections et ses annexes ;
- `resultats/README.md`, qui définit la traçabilité des tableaux, figures, extraits et validations ;
- votre question de recherche et votre cadre conceptuel ;
- votre chaîne de traitement, de `chaine/01_question_et_cadre/` à `chaine/06_validation/` ;
- vos résultats validés, vos extraits contextualisés et vos analyses d’erreurs ;
- votre journal de bord et les décisions qui ont modifié la question, le corpus, l’analyse ou l’interprétation ;
- la fiche de la séance 8, en particulier votre discussion préliminaire, vos limites et vos explications concurrentes.

Le dépôt fournit des gabarits et des règles de méthode. Il ne contient pas de résultats d’étudiants à recopier. Les exemples du README ne sont pas vos résultats : ils montrent comment raisonner, pas ce que votre corpus démontre. Si un exemple vous aide, utilisez-le pour vérifier une distinction ou une structure, jamais pour remplacer vos données.

Avant de rédiger, faites un état des lieux simple :

| Élément | Présent ? | Version ou emplacement | Problème à résoudre |
|---|---|---|---|
| Question de recherche stabilisée |  |  |  |
| Corpus final décrit |  |  |  |
| Chaîne et paramètres documentés |  |  |  |
| Résultat principal validé |  |  |  |
| Tableaux et figures reliés à leurs sources |  |  |  |
| Discussion préliminaire |  |  |  |
| Bibliographie vérifiée |  |  |  |
| Journal à jour |  |  |  |

Ne commencez pas la rédaction si le résultat principal, sa procédure ou son contrôle ne sont pas identifiables. Un texte élégant ne compense pas une preuve introuvable.

## 2. Ce que vous devez produire

Les productions ci-dessous reprennent les fonctions décrites dans le README de l’article. Selon votre projet, certains éléments peuvent être intégrés dans un même fichier, mais les questions correspondantes doivent être traitées.

| Production | Contenu minimal | Renvoi attendu |
|---|---|---|
| `article/article_imrad.docx` | Version éditable de l’article avec titre, résumé, mots-clés, Introduction, Méthodes, Résultats, Discussion, bibliographie et annexes | Vers `resultats/`, `chaine/` et `journal/` |
| `article/article_imrad.pdf` | Version finale destinée à la remise | Doit correspondre au fichier éditable |
| `article/bibliographie.bib` | Références réellement consultées et citées | Vers les citations du texte |
| `article/tableaux/` | Tableaux intégrés, avec titre, légende, unités et source | Vers `resultats/tableaux/` |
| `article/figures/` | Figures intégrées, avec titre, légende, unités et source | Vers `resultats/figures/` |
| `article/annexes/checklist_remise.md` | Vérifications finales et décisions | Vers les fichiers concernés |
| `article/annexes/declaration_contributions.md` | Contributions effectives de chaque personne | Vers le travail réalisé |
| `article/annexes/declaration_outils_assistance.md` | Usages substantiels d’outils d’assistance, si pertinents | Vers le journal |

La longueur indicative prévue par le README est de 3 000 à 4 000 mots, hors résumé, bibliographie et annexes. Cette indication ne remplace pas les consignes de votre enseignant ou de la revue visée.

## 3. Cartographier la chaîne et l’article

Avant de rédiger une section, construisez un tableau de correspondance entre votre chaîne et l’article. Il ne s’agit pas d’affecter mécaniquement un dossier à une section, mais de montrer quelle décision doit être expliquée, dans quel but et avec quelle preuve.

| Élément de la chaîne | Question à laquelle il répond | Où le lecteur en a besoin | Preuve ou fichier | Ce qui ne doit pas être recopié |
|---|---|---|---|---|
| Question et cadre | Pourquoi cette question ? | Introduction, parfois Discussion |  |  |
| Conception du corpus | Quelles données peuvent répondre ? | Méthodes |  |  |
| Acquisition | Comment les documents ont-ils été obtenus ? | Méthodes |  |  |
| Préparation | Quelles transformations rendent l’analyse possible ? | Méthodes |  |  |
| Analyse | Quelle procédure produit les observations ? | Méthodes et Résultats |  |  |
| Validation | Qu’est-ce qui contrôle ou limite les résultats ? | Méthodes, Résultats et Discussion |  |  |
| Interprétation | Que permettent de conclure les résultats ? | Discussion |  |  |

Trois règles pour remplir ce tableau :

1. Reliez chaque élément à une fonction pour le lecteur, pas seulement à un dossier.
2. Indiquez ce qui doit rester dans le dépôt et ce qui doit être expliqué dans l’article.
3. Signalez les décisions qui ont changé en cours de route et qui affectent la lecture du résultat.

Un même élément peut alimenter plusieurs sections. Par exemple, la validation peut fournir une procédure dans les Méthodes, un contrôle dans les Résultats et une limite dans la Discussion. Inversement, une section peut mobiliser plusieurs étapes de la chaîne.

## 4. Rédiger l’Introduction

L’Introduction doit conduire d’un problème dans les langues ou discours de spécialité à une question de recherche précise. Elle ne doit pas se réduire à une présentation générale du domaine ni à une annonce d’outil.

### 4.1 Construire le problème

Rédigez quatre blocs, puis vérifiez qu’ils s’enchaînent :

- **phénomène** : quel objet langagier, discursif ou terminologique est étudié ?
- **pertinence** : pourquoi ce problème compte-t-il scientifiquement, professionnellement ou socialement ?
- **travaux antérieurs** : que permettent déjà de comprendre les références mobilisées ?
- **lacune** : qu’est-ce qui reste mal compris, non comparé ou non résolu ?

La lacune doit être assez précise pour que votre question en découle. Une formule comme « peu de travaux ont étudié ce phénomène » ne suffit pas si le lecteur ne sait pas ce qui manque exactement.

### 4.2 Formuler la question et la contribution

Écrivez la question principale dans une phrase distincte. Ajoutez, si nécessaire, une ou deux sous-questions. Annoncez ensuite la contribution réelle du projet, sans promettre plus que ce que les résultats soutiennent.

Vérifiez :

- la question peut être étudiée avec le corpus annoncé ;
- les références sont réellement consultées et pertinentes ;
- la contribution annoncée correspond aux résultats produits ;
- aucun résultat détaillé n’est présenté prématurément ;
- la question n’est pas seulement une reformulation de l’outil utilisé.

### 4.3 Test de cohérence

Relisez l’Introduction en cherchant la chaîne suivante :

> problème → travaux pertinents → lacune → question → contribution.

Si un maillon manque, le lecteur devra deviner pourquoi la question mérite d’être posée. Si plusieurs questions concurrentes apparaissent, choisissez celle que l’article traite réellement.

## 5. Rédiger les Méthodes

Les Méthodes expliquent comment la question a été rendue observable et étudiée. Elles doivent permettre à un lecteur de comprendre les données, les décisions et les contrôles sans lire tout le dépôt. Elles ne peuvent pas non plus se réduire à « le code est disponible sur GitHub ».

### 5.1 Décrire le design et le corpus

Précisez le type d’approche, puis décrivez le corpus : domaine, genres, langues, période, sources, taille, unités et sous-corpus pertinents. Donnez les critères d’inclusion et d’exclusion qui changent réellement la composition du corpus.

### 5.2 Décrire les opérations

Présentez les opérations qui ont une conséquence sur les résultats :

- sélection et acquisition ;
- extraction, nettoyage, segmentation ;
- annotation ou représentation ;
- catégories, variables et observables ;
- méthodes et paramètres d’analyse ;
- contrôles, analyses d’erreurs et tests de sensibilité ;
- accès aux ressources et limites de reproduction.

Ne recopiez pas les scripts. Expliquez leur fonction, leurs entrées, leurs sorties et les choix qui pourraient affecter l’interprétation. Renvoyez au dépôt pour les détails techniques.

### 5.3 Rendre la procédure vérifiable

Pour chaque décision importante, demandez-vous :

- un lecteur sait-il quelle donnée a été utilisée ?
- l’unité d’analyse est-elle définie ?
- les catégories sont-elles opérationnalisées ?
- les paramètres qui changent le résultat sont-ils indiqués ?
- les contrôles sont-ils mentionnés ?
- les limites de reproduction sont-elles signalées honnêtement ?

### 5.4 Test de cohérence

Surlignez dans les Méthodes chaque opération qui produit un résultat présenté plus loin. Puis, dans les Résultats, vérifiez que chaque résultat important renvoie à une opération identifiable. Si une observation apparaît sans procédure, il manque une explication méthodologique.

## 6. Rédiger les Résultats

Les Résultats présentent les observations qui répondent à la question. Ils ne doivent pas interpréter longuement, expliquer les intentions des auteurs ni répéter la revue de littérature.

### 6.1 Choisir les résultats

Classez vos résultats en quatre catégories :

- résultat principal, qui répond directement à la question ;
- résultats secondaires nécessaires à la compréhension ;
- résultats de validation ou de contrôle ;
- résultats exploratoires, clairement identifiés comme tels.

Les résultats non retenus ne sont pas niés : ils ne portent simplement pas la réponse principale. Indiquez pourquoi vous ne les mobilisez pas si leur absence pourrait surprendre.

### 6.2 Décrire avant d’interpréter

Pour chaque résultat, donnez :

- l’unité d’analyse et le dénominateur ;
- l’effectif ou la mesure pertinente ;
- la procédure qui l’a produit ;
- le contrôle ou la limite qui permet de l’apprécier ;
- le tableau, la figure ou l’extrait qui le documente.

Une phrase de résultat doit rester une observation. Une phrase comme « cela montre que les auteurs veulent… » appartient à la Discussion, et seulement si les données permettent de l’étayer.

### 6.3 Construire le tableau des preuves

Remplissez le tableau suivant pour chaque résultat important :

| Résultat | Question associée | Unité et dénominateur | Procédure | Contrôle ou limite | Tableau, figure ou extrait | Section de l’article |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

Si une ligne ne peut pas être remplie, le résultat n’est probablement pas prêt à entrer dans l’article. Si plusieurs résultats renvoient au même tableau, vérifiez qu’ils ne répètent pas la même information sous des formes différentes.

### 6.4 Test de cohérence

Relisez les Résultats en posant trois questions :

1. Chaque résultat répond-il à la question ou rend-il son interprétation possible ?
2. Les unités, effectifs et dénominateurs sont-ils explicites ?
3. Aucun résultat non produit par le dépôt n’est-il présenté comme résultat du projet ?

## 7. Coordonner les tableaux, figures et légendes

Un tableau ou une figure n’est pas une conclusion en soi. Il doit être relié à une question, des données, une procédure, un contrôle et une interprétation.

### 7.1 Vérifier la source

Pour chaque tableau ou figure intégré à l’article, indiquez :

- le fichier source dans `resultats/` ;
- la procédure ou le script qui l’a produit ;
- la version des données ou du dépôt ;
- les unités et les effectifs ;
- le contrôle dont il dépend.

Ne modifiez pas manuellement une valeur dans un tableau ou une figure après production sans documenter la modification.

### 7.2 Écrire un titre et une légende utiles

Le titre doit être informatif et, lorsque c’est possible, communiquer ce que le lecteur doit retenir. La légende doit expliquer ce qui est montré, les unités, les abréviations nécessaires et la procédure. Le texte doit commenter ce que le tableau ou la figure apporte à l’argument, sans répéter toutes les cellules.

### 7.3 Vérifier l’accord entre texte et figure

Remplissez ce contrôle :

| Élément | Ce que le texte affirme | Ce que le tableau ou la figure montre | Accord ? | Correction |
|---|---|---|---|---|
| Tableau ou figure 1 |  |  |  |  |
| Tableau ou figure 2 |  |  |  |  |
| Extrait contextualisé |  |  |  |  |

Un titre, une légende et une phrase du texte qui ne disent pas la même chose créent une contradiction pour le lecteur. Corrigez la formulation ou la figure, mais ne masquez pas le désaccord.

## 8. Rédiger la Discussion

La Discussion répond à la question et délimite la portée des résultats. Elle ne répète pas les Résultats et ne transforme pas une association observée en preuve d’une intention, d’une causalité ou d’une généralisation non étudiée.

### 8.1 Répondre avant de discuter

Commencez par une réponse explicite à la question principale, avec la prudence que le corpus et les contrôles imposent. Ajoutez ensuite les résultats qui soutiennent cette réponse. La réponse doit pouvoir être reliée aux tableaux, figures ou extraits présentés plus haut.

### 8.2 Organiser la discussion

Utilisez les mouvements suivants, en adaptant l’ordre à votre projet :

1. réponse à la question ;
2. interprétation des résultats ;
3. mise en relation avec les travaux antérieurs ;
4. explications concurrentes ;
5. forces et limites du corpus et des méthodes ;
6. portée réelle des conclusions ;
7. perspectives reliées à une limite ou à une question ouverte.

Chaque limite doit dire ce qu’elle change pour la conclusion. « Le corpus est limité » est une phrase générale ; « le corpus ne couvre qu’une période et un genre, ce qui empêche de conclure à une évolution générale » indique un effet réel.

### 8.3 Distinguer implications et perspectives

Une implication indique ce que le résultat change pour la réflexion, la méthode ou la pratique, dans la portée du corpus. Une perspective indique ce qu’il faudrait faire pour aller plus loin. Une perspective ne doit pas annoncer une conclusion absente.

### 8.4 Test de cohérence

Vérifiez que :

- la Discussion répond réellement à la question ;
- les conclusions sont proportionnées au corpus ;
- les limites sont précises et non purement formelles ;
- les explications concurrentes sont examinées ;
- les intentions ou causalités non observées ne sont pas affirmées ;
- aucun résultat nouveau n’est introduit dans la Discussion.

## 9. Rédiger le titre, le résumé et les mots-clés

Le titre, le résumé et les mots-clés sont rédigés après stabilisation du texte principal. Ils doivent pouvoir être compris sans consulter le dépôt.

### 9.1 Titre

Le titre doit annoncer le phénomène, le corpus ou la comparaison centrale, sans promettre plus que l’étude ne démontre. Il peut prendre une forme comme :

- `[Phénomène] dans [type de discours] : une analyse de corpus de [documents]`
- `De [genre A] à [genre B] : étude des [phénomène] dans un corpus [domaine]`
- `[Phénomène] et [fonction discursive] dans [corpus] : une enquête exploratoire`

Ces formes sont des gabarits, pas des titres à reprendre sans adaptation. Évitez les titres qui annoncent seulement l’outil ou une appréciation générale.

### 9.2 Résumé

Le résumé doit présenter, en continuité :

- le contexte et le problème ;
- l’objectif ou la question ;
- le corpus, la méthode et les contrôles principaux ;
- le résultat principal ;
- la conclusion ou la discussion, avec une limite importante.

Chaque élément doit rester cohérent avec le corps de l’article. Un résultat absent des Résultats ne doit pas apparaître dans le résumé.

### 9.3 Mots-clés

Prévoyez trois à cinq mots-clés : langues de spécialité, analyse de corpus, phénomène étudié, domaine et, si pertinent, méthode. Évitez les mots-clés trop généraux qui ne distinguent pas votre travail.

## 10. Vérifier la cohérence avec le dépôt

L’article doit rester cohérent avec les fichiers qui l’accompagnent. Construisez un tableau de correspondance :

| Élément de l’article | Fichier ou dossier source | Version | Vérification effectuée |
|---|---|---|---|
| Question et cadre |  |  |  |
| Description du corpus |  |  |  |
| Méthodes et paramètres |  |  |  |
| Tableau 1 |  |  |  |
| Figure 1 |  |  |  |
| Extrait contextualisé |  |  |  |
| Résultat de validation |  |  |  |
| Discussion et limites |  |  |  |

Vérifiez particulièrement :

- les chiffres et les unités repris dans le texte ;
- les titres et légendes des tableaux et figures ;
- la version du dépôt indiquée dans l’article ;
- les références bibliographiques réellement consultées ;
- les déclarations de contributions et d’outils d’assistance ;
- l’absence de données personnelles ou non partageables.

Le README de l’article décrit les fichiers attendus. Si un fichier n’existe pas encore dans votre dépôt, créez-le ou documentez clairement pourquoi il n’est pas pertinent. Ne présentez pas un gabarit comme un résultat produit.

## 11. Mettre à jour le journal

Le journal doit garder la trace des décisions qui expliquent la version finale de l’article. Ajoutez notamment :

- les changements de question ou de cadre ;
- les décisions de corpus et de préparation qui affectent la lecture ;
- les résultats abandonnés ou reclassés ;
- les corrections apportées après validation ;
- les choix de tableaux et de figures ;
- les formulations de Discussion abandonnées et la raison ;
- les retours de supervision ou les désaccords importants ;
- les usages substantiels d’outils d’assistance et les vérifications humaines.

Une entrée utile peut suivre cette chaîne :

> décision → raison → preuve ou fichier consulté → effet sur l’article → vérification effectuée.

Le journal ne remplace pas l’article ni les fichiers de résultats. Il permet de comprendre pourquoi la version finale a pris cette forme.

## 12. Checklist avant remise

### Contenu scientifique

- [ ] Le titre décrit le phénomène et le corpus avec précision.
- [ ] Le résumé présente la question, la méthode, le résultat et la limite principale.
- [ ] L’Introduction mène à une question étudiable.
- [ ] Les Méthodes rendent le corpus et les choix analytiques compréhensibles.
- [ ] Les Résultats présentent les observations sans surinterprétation.
- [ ] Les tableaux, figures et extraits sont reliés aux fichiers du dépôt.
- [ ] La Discussion répond à la question et délimite la portée des conclusions.
- [ ] Les limites et explications concurrentes sont explicites.
- [ ] Aucun résultat nouveau n’apparaît dans la Discussion.

### Traçabilité

- [ ] La version du dépôt est indiquée.
- [ ] Les scripts ou protocoles de production sont accessibles.
- [ ] Les données et conditions d’accès sont documentées.
- [ ] Les résultats peuvent être reliés à leur procédure de production.
- [ ] Les fichiers de l’article correspondent aux résultats finaux.
- [ ] Les tableaux et figures correspondent à leurs sources.
- [ ] Les références sont vérifiées et réellement consultées.

### Rédaction et éthique

- [ ] Les contributions sont déclarées.
- [ ] Les usages substantiels d’outils d’assistance sont déclarés.
- [ ] Aucun texte protégé, renseignement personnel ou donnée non partageable n’est inclus sans autorisation.
- [ ] Les règles institutionnelles et les consignes de remise sont respectées.
- [ ] Le fichier éditable et le PDF final correspondent.
- [ ] Les exemples du README ne sont pas présentés comme des résultats du projet.

## 13. Pour le prochain cours

Apportez :

- votre tableau de correspondance entre la chaîne et l’article ;
- une version rédigée de l’Introduction et des Méthodes ;
- votre tableau des preuves pour les résultats principaux ;
- un tableau ou une figure avec son titre, sa légende et le contrôle de cohérence avec le texte ;
- une version rédigée de la Discussion, avec limites et explications concurrentes ;
- un titre, un résumé et trois à cinq mots-clés ;
- la liste des corrections à faire dans le dépôt et dans le journal.

Préparez aussi un exemple de décision méthodologique que vous avez choisi de ne pas détailler dans l’article parce qu’elle relève du dépôt, et un exemple de décision que vous avez au contraire dû expliquer parce qu’elle change la lecture du résultat.

Le prochain cours partira de ces productions. Un article cohérent n’est pas celui qui dit tout : c’est celui dont chaque affirmation peut être reliée à une question, une procédure, un résultat ou une limite identifiable.
