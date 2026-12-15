# Séance 7 — Validation : vérifier les données, les résultats et leur sensibilité

Cours : Langues de spécialité — Enseignant : Francis Lareau

Ce septième travail comporte cinq volets : préparer un plan de validation, contrôler les données et les transformations, examiner les annotations ou les sorties automatiques lorsque votre méthode en produit, analyser les erreurs et les contre-exemples, puis vérifier la sensibilité et la reproductibilité du résultat principal.

Vous partez de votre travail de la séance 6 : question, corpus, préparation, plan d’analyse, code, configurations, sorties intermédiaires et extraits lus. La validation ne consiste pas à refaire toute l’enquête ni à produire une nouvelle analyse. Elle consiste à choisir les vérifications qui permettent de savoir ce que vos résultats peuvent réellement soutenir.

Le notebook `chaine/06_validation/exemple/validation_exemple.ipynb` est une démonstration. Il reprend quelques sorties du notebook d’analyse de la séance 6 et montre une démarche possible sur un résultat candidat. Il ne doit pas être présenté comme votre validation personnelle et ses seuils ne sont pas des règles universelles.

Échéance : prochain cours (séance 8).

## 1. Préparer votre travail

### Matériel de départ

- Le dossier `chaine/06_validation/` et son `README.md`.
- Votre `chaine/05_analyse/plan_analyse.md`, votre code, vos configurations et votre `journal_execution.csv`.
- Vos sorties intermédiaires, vos figures et les extraits que vous avez lus.
- Votre corpus préparé, votre inventaire, votre plan de métadonnées et la documentation de préparation.
- Le notebook de démonstration `validation_exemple.ipynb`.
- Votre journal de recherche et les fiches des analyses concernées.

### Productions attendues

| Élément | Travail demandé |
|---|---|
| `chaine/06_validation/plan_validation.md` | Relier le résultat principal aux risques, aux contrôles et aux critères de décision |
| `chaine/06_validation/verification_resultat_principal.md` | Synthétiser les contrôles du résultat qui répond le plus directement à la question |
| `chaine/06_validation/registre_controles.csv` | Consigner les contrôles réalisés, leur résultat, leur décision et leur preuve |
| `chaine/06_validation/controles_donnees/` | Vérifier la présence, les identifiants, les doublons, la provenance et les métadonnées pertinentes |
| `chaine/06_validation/controles_preparation/` | Vérifier les transformations qui peuvent affecter les résultats |
| `chaine/06_validation/controles_annotations/` | Vérifier les annotations ou les sorties automatiques, si votre méthode en produit |
| `chaine/06_validation/analyses_erreurs/` | Décrire les erreurs, les cas ambigus et les contre-exemples |
| `chaine/06_validation/tests_sensibilite/` | Comparer le résultat à des choix méthodologiques raisonnables alternatifs |
| `chaine/06_validation/reproductibilite/` | Documenter une reprise ou une vérification indépendante d’un résultat |
| `journal/journal_de_bord.md` | Consigner les erreurs, corrections, décisions et limites importantes |

Le `README.md` de l’étape 06 décrit un dossier complet. Tous les sous-dossiers ne sont pas obligatoires : retirez ceux qui ne correspondent pas à votre méthode. Si un contrôle normalement nécessaire à votre méthode est absent, expliquez pourquoi dans le plan ou le journal. Ne remplissez pas un contrôle pour décorer le dépôt.

Un contrôle non réalisé doit être présenté comme non réalisé. Une validation partielle, explicitement limitée, est plus utile qu’une affirmation de contrôle qui ne correspond à aucune vérification.

## 2. Comprendre ce que signifie valider

### Validation et preuve

La validation ne prouve pas automatiquement qu’une conclusion est vraie. Elle permet d’évaluer si les données, les procédures et les résultats sont suffisamment cohérents, traçables et contrôlés pour soutenir une interprétation prudente.

Un résultat peut être reproductible et rester fragile : un modèle peut redonner le même thème avec la même graine tout en changeant fortement avec une autre initialisation. Un résultat peut être stable et rester limité par un petit corpus. La validation ne remplace donc ni la réflexion conceptuelle ni l’interprétation.

### Notions à connaître

| Notion | Définition utile |
|---|---|
| Risque | Erreur, ambiguïté ou choix méthodologique qui pourrait changer la lecture du résultat |
| Contrôle | Opération qui examine un risque et produit un résultat vérifiable |
| Critère de décision | Condition fixée pour décider si le contrôle valide, corrige, limite ou reprend le résultat |
| Échantillon | Sous-ensemble d’unités examinées ; il faut indiquer la population, la méthode de sélection et la taille |
| Preuve ou trace | Fichier, tableau, extrait, version ou note permettant de retrouver ce qui a été contrôlé |
| Contre-exemple | Cas qui contredit, nuance ou complique une tendance ou une catégorie |
| Test de sensibilité | Reprise d’un résultat avec un choix raisonnable alternatif pour observer son effet |
| Reproductibilité | Capacité d’une autre personne à retrouver un résultat à partir des données, du code et des documents disponibles |
| Vérification par un pair | Reprise ou contrôle indépendant d’un résultat par une autre personne |
| Registre des contrôles | Tableau qui conserve les contrôles effectués, leurs résultats et leurs conséquences |
| Dénominateur | Nombre d’unités réellement analysées ; il doit être connu avant d’interpréter une proportion ou une moyenne |

### Dimensions de validation

Le README de validation distingue plusieurs dimensions. Elles ne sont pas toutes obligatoires dans chaque projet.

| Dimension | Question de contrôle |
|---|---|
| Conceptuelle | Les catégories représentent-elles raisonnablement le concept étudié ? |
| Corpus | Les documents retenus correspondent-ils aux critères annoncés ? |
| Provenance | Les sources, dates et conditions d’accès sont-elles traçables ? |
| Préparation | Les transformations préservent-elles les informations nécessaires ? |
| Annotation | Les règles sont-elles appliquées de manière cohérente ? |
| Analytique | Les calculs, filtres, unités et dénominateurs produisent-ils des résultats cohérents ? |
| Reproductibilité | Une autre personne peut-elle reprendre un résultat important ? |
| Interprétative | Les résultats et les extraits soutiennent-ils réellement la conclusion ? |

Une bonne performance d’annotation ou de classification ne garantit pas à elle seule la validité conceptuelle, la représentativité du corpus ou la portée d’une conclusion.

## 3. Écrire le plan de validation

Le fichier `plan_validation.md` est le point de départ de l’étape. Il doit être préparé avant l’interprétation finale.

### Ce qu’il faut faire

1. Relisez votre question principale et votre `plan_analyse.md`.
2. Identifiez le résultat qui répond le plus directement à la question ou qui soutient la conclusion principale.
3. Décrivez ce résultat sans l’interpréter : analyse, unité, données, mesure et sortie concernée.
4. Listez les risques méthodologiques qui pourraient l’affecter : corpus, doublons, extraction, segmentation, annotation, paramètre, modèle, effectif, comparaison ou accès aux données.
5. Choisissez les contrôles proportionnés aux risques les plus importants.
6. Fixez pour chaque contrôle un critère de décision avant de connaître son résultat.
7. Notez les limites non résolues et les contrôles impossibles, trop coûteux ou non pertinents.
8. Datez les révisions importantes et consignez-les dans le journal.

Le plan n’est pas une liste de toutes les vérifications imaginables. Il doit montrer pourquoi les contrôles retenus sont pertinents pour votre question et pour votre méthode.

### Questions directrices

- Quel résultat sera interprété dans l’article ?
- Quelle erreur ou quel choix pourrait le modifier le plus ?
- Quel contrôle permettrait de détecter ce problème ?
- Quel résultat du contrôle serait suffisant pour continuer, corriger ou limiter l’interprétation ?
- Quel contrôle est impossible avec les données ou les droits disponibles, et quelle limite cela impose-t-il ?

## 4. Contrôler les données et les transformations

### Contrôle des données

Vérifiez ce qui relie le corpus analysé au corpus annoncé :

- les fichiers attendus sont-ils présents ?
- chaque document a-t-il un identifiant unique et stable ?
- les doublons, republications ou documents associés sont-ils identifiés ?
- la provenance, la date, la langue, le genre et le sous-corpus sont-ils correctement attribués ?
- les documents associés à une paire ou à un groupe sont-ils réellement liés ?
- les conditions d’accès et de réutilisation sont-elles documentées ?
- les unités analysées correspondent-elles au nombre annoncé dans la préparation ?

Un contrôle peut être exhaustif ou porter sur un échantillon. Dans ce cas, précisez la population, la méthode de sélection, la taille et les dimensions vérifiées. Un échantillon raisonné centré sur les cas à risque est acceptable s’il est justifié ; il ne représente toutefois pas tout le corpus.

Conservez les erreurs et les corrections dans un tableau ou un fichier de contrôle. Ne corrigez pas silencieusement une donnée sans conserver la trace de la version antérieure et de la décision.

### Contrôle de la préparation

Les transformations de la préparation peuvent produire des résultats plausibles mais faux. Contrôlez ce qui est pertinent pour votre méthode :

| Transformation | Question de contrôle |
|---|---|
| Extraction | Le texte extrait correspond-il au document source ? |
| Nettoyage | Les éléments supprimés ou conservés respectent-ils les règles annoncées ? |
| Encodage | Les accents, caractères et symboles sont-ils lisibles ? |
| Déduplication | Les doublons ont-ils été correctement identifiés ? |
| Segmentation | Les frontières de phrases, sections ou unités sont-elles correctes ? |
| Annotation linguistique | Les lemmes, catégories morphosyntaxiques ou entités sont-ils plausibles ? |
| Représentation | Les filtres, unités, matrices et variables correspondent-ils au protocole ? |

Pour chaque contrôle, indiquez la version des données, la version du code ou du protocole, l’échantillon, la méthode, les résultats et la décision. Une erreur détectée peut conduire à valider avec une réserve, corriger quelques cas, réviser le protocole, reprendre la transformation ou limiter l’interprétation.

### Annotation manuelle

Si votre projet utilise une annotation manuelle, documentez l’unité annotée, les catégories, le guide, les exemples, les personnes responsables, les conditions d’annotation et les règles de résolution.

L’accord entre annotateurs mesure la cohérence avec laquelle le guide est appliqué. Il ne prouve pas à lui seul que les catégories sont conceptuellement valides.

| Mesure | Ce qu’elle indique | Limite |
|---|---|---|
| Accord brut | Proportion de décisions identiques | Ne tient pas compte de l’accord attendu par hasard |
| Kappa de Cohen | Accord corrigé pour le hasard entre deux annotateurs | Dépend de la distribution des catégories |
| Alpha de Krippendorff | Accord pour plusieurs annotateurs ou des données incomplètes | Demande des choix de configuration explicites |
| Accord intra-annotateur | Stabilité d’un même annotateur dans le temps | Ne mesure pas l’accord entre personnes |

Présentez les désaccords, leur analyse et la décision finale. Un score d’accord élevé ne dispense pas de discuter les cas ambigus et la définition des catégories.

### Annotation automatique ou LLM

Si un outil automatique, un modèle ou un LLM produit des annotations ou des classifications, évaluez ses sorties sur un échantillon de référence ou par un contrôle humain approprié. Documentez le modèle et sa version, les données d’entrée, les prompts ou paramètres, l’échantillon contrôlé, la référence utilisée et les erreurs observées.

Lorsqu’un LLM intervient dans l’acquisition, la préparation, l’analyse ou l’évaluation, la validation doit porter sur ses sorties, pas seulement sur le fait qu’il a été utilisé. Documentez aussi les données transmises, les limites de confidentialité et de reproductibilité, les changements entre versions, puis consignez l’usage dans le journal et dans la déclaration d’outils d’assistance prévue par le dépôt.

Pour une classification catégorielle, précisez les métriques pertinentes : précision, rappel, F1 ou accord. Une accuracy seule peut tromper lorsque les classes sont déséquilibrées. La décision d’usage doit être explicite : aide exploratoire, préannotation à vérifier, classification finale ou sortie rejetée.

## 5. Analyser les erreurs et les contre-exemples

L’analyse d’erreurs ne consiste pas seulement à compter des erreurs. Elle cherche à comprendre quelles erreurs se produisent, dans quelles conditions et avec quelles conséquences pour l’interprétation.

Examinez les erreurs pertinentes pour votre méthode : faux positifs, faux négatifs, erreurs d’extraction, de segmentation, de métadonnée, de catégorie, de pairage ou de représentation. Ajoutez les cas ambigus et les contre-exemples.

Pour chaque erreur importante, indiquez le document ou l’unité, la sortie produite, la valeur attendue ou l’interprétation corrigée, l’explication et la conséquence méthodologique. Si l’erreur vient d’une règle ou d’un guide, précisez si celui-ci doit être révisé.

Les contre-exemples sont particulièrement importants pour éviter de sélectionner uniquement les cas favorables à une hypothèse. Un contre-exemple peut remettre en cause une généralisation, révéler une variable non contrôlée, montrer qu’une catégorie est insuffisante ou imposer une formulation plus prudente.

## 6. Tester la sensibilité

Un test de sensibilité vérifie si un résultat change fortement lorsqu’un choix méthodologique raisonnable varie. Il ne s’agit pas de multiplier les essais sans justification.

Choisissez une variation liée à un choix qui pourrait affecter le résultat :

- un seuil ou un filtre ;
- une règle de nettoyage ;
- une unité d’analyse ;
- une période ou un sous-corpus ;
- un nombre de groupes ou de thèmes ;
- une graine aléatoire ;
- un modèle ou une représentation ;
- une stratégie de sélection ou d’échantillonnage.

Modifiez un choix à la fois lorsque possible, conservez les autres paramètres et comparez les résultats avec la configuration initiale. Indiquez l’écart, la direction du changement et la conséquence pour l’interprétation.

Un résultat sensible n’est pas nécessairement inutilisable. Il doit être présenté comme sensible et la conclusion doit être ajustée. Un résultat robuste n’est pas non plus une preuve de validité conceptuelle : il peut rester limité par le corpus, la catégorie ou la méthode.

Lorsque la méthode est qualitative ou manuelle, la sensibilité peut porter sur un second codage, un autre échantillon, une autre lecture ou une révision du guide. Le principe reste le même : rendre visible ce qui dépend d’un choix et ce qui résiste à une variation raisonnable.

## 7. Vérifier la reproductibilité et le résultat principal

### Reproductibilité

Pour qu’un résultat puisse être repris, une autre personne doit pouvoir identifier les données, l’environnement, le code ou le protocole, les paramètres et les sorties. Précisez la version du corpus, la version du dépôt ou du code, la configuration et les éventuelles limites d’accès.

La reproductibilité peut être limitée par les droits sur les données, les dépendances logicielles, les modèles externes, les coûts d’API, les opérations manuelles ou les services qui changent avec le temps. Ces limites doivent être documentées, pas dissimulées.

Au moins un résultat central doit être repris ou vérifié par une autre personne, un pair, l’enseignant ou une procédure indépendante documentée. La vérification doit permettre de signaler les écarts, les blocages et les ambiguïtés.

### Vérification du résultat principal

Le fichier `verification_resultat_principal.md` est obligatoire. Il synthétise les contrôles du résultat qui répond le plus directement à la question : données utilisées, version, unité, taille, procédure de production, contrôles effectués, erreurs, contre-exemples, sensibilité, reprise ou vérification et conclusion de validation.

La conclusion de validation ne doit pas répéter le résultat comme s’il était déjà prouvé. Elle indique ce que le résultat permet de soutenir et les limites qui devront être rappelées dans l’article.

### Registre des contrôles

Le fichier `registre_controles.csv` conserve la trace des vérifications. Les colonnes peuvent être adaptées, mais le registre doit permettre de retrouver :

- l’identifiant et l’objet du contrôle ;
- le risque traité ;
- les données et la version concernées ;
- la procédure ou la preuve ;
- le résultat obtenu ;
- le critère de décision ;
- la décision prise ;
- la personne responsable et la date.

Le registre ne remplace pas les fiches détaillées. Il permet de savoir quels contrôles ont été faits, lesquels restent à faire et quelles conséquences en ont été tirées.

## 8. Utiliser le notebook de démonstration

Le notebook `validation_exemple.ipynb` montre une démarche simple à partir de sorties du notebook d’analyse de la séance 6. Il reprend notamment la description du corpus, la concentration des thèmes et leur stabilité selon plusieurs graines.

Il ne réalise pas une nouvelle analyse et ne valide pas un projet réel. Les valeurs sont recopiées des sorties de l’exemple ; elles ne doivent pas être présentées comme vos résultats. Les seuils utilisés sont illustratifs et doivent être justifiés dans votre propre plan.

Le notebook montre surtout qu’un résultat peut être examiné sous plusieurs angles :

- le dénominateur est-il cohérent ?
- un thème est-il porté par quelques documents seulement ?
- le résultat change-t-il avec une autre initialisation ?
- quelles lectures ou vérifications restent nécessaires avant de conclure ?

Il ne remplace ni le contrôle des sources, ni la lecture des textes, ni la vérification par un pair. Utilisez-le pour comprendre la démarche, puis appliquez vos propres contrôles à vos propres sorties.

## 9. Mettre à jour le dépôt et le journal

### Dépôt

1. Vérifiez le bon dépôt dans GitHub Desktop, puis faites un Fetch et un Pull si nécessaire.
2. Enregistrez le plan, le registre, les fiches de contrôle, les tests et la vérification du résultat principal.
3. Vérifiez que les fichiers de validation renvoient aux bonnes versions des données, du code et des sorties.
4. Examinez les sorties avant le commit : elles peuvent contenir des textes, des chemins personnels ou des données non partageables.
5. Faites un commit précis, par exemple :

```text
Ajoute le plan de validation et le contrôle du résultat principal
```

6. Faites un Push, puis vérifiez les fichiers sur GitHub.

### Journal de recherche

Ajoutez une ou plusieurs entrées pour les décisions importantes : contrôles ajoutés ou abandonnés, erreurs détectées, corrections de données, désaccords d’annotation, changement de guide, résultat inattendu, test de sensibilité, problème de reprise ou révision d’une conclusion.

Décrivez l’observation, les options, la décision, la justification, le contrôle et la conséquence. Liez l’entrée au plan, à la sortie, à la configuration ou à la version du code concernée.

## 10. Checklist

- [ ] J’ai relu le README de validation, mon plan d’analyse et mes sorties de la séance 6.
- [ ] J’ai identifié le résultat principal à contrôler.
- [ ] Mon plan de validation relie les risques, les contrôles et les critères de décision.
- [ ] J’ai vérifié les identifiants, les doublons, les métadonnées et le dénominateur pertinents.
- [ ] J’ai contrôlé les transformations de préparation qui peuvent affecter mon résultat.
- [ ] J’ai contrôlé les annotations ou les sorties automatiques si ma méthode en produit.
- [ ] J’ai examiné les erreurs, les cas ambigus et les contre-exemples importants.
- [ ] J’ai testé la sensibilité des choix méthodologiques pertinents.
- [ ] J’ai documenté une reprise ou une vérification indépendante d’un résultat.
- [ ] Mon `verification_resultat_principal.md` est rempli et relié aux preuves.
- [ ] Mon `registre_controles.csv` distingue les contrôles réalisés et ceux qui restent à faire.
- [ ] Les limites non résolues sont explicites.
- [ ] Les décisions et corrections importantes sont dans le journal.
- [ ] Aucun résultat du notebook de démonstration n’est présenté comme mon résultat.
- [ ] Je peux expliquer ce que mon résultat permet de soutenir et ce qu’il ne permet pas de conclure.

## 11. Pour le prochain cours

Apportez votre plan de validation, votre registre, la vérification du résultat principal, les analyses d’erreurs, les tests de sensibilité et les preuves de reprise ou de vérification. Préparez trois ou quatre cas à discuter : une erreur qui a changé une décision, un contre-exemple, un résultat sensible à un paramètre, une vérification impossible ou une conclusion que les contrôles obligent à reformuler.

L’étape suivante de la chaîne est l’interprétation. Elle transformera les résultats validés en réponse prudente à la question, en discutant les limites, les explications concurrentes et la portée réelle des observations.
