# Travail minimal attendu — Langues de spécialité

Ce document décrit le **minimum** à remettre pour l'évaluation du cours. Il ne remplace pas les exercices des séances : il indique ce qui doit absolument se trouver dans votre dépôt à la date de remise.

> **Remise : avant le 10 janvier 2027**, par courriel à l'enseignant, avec :
> - votre nom (ou les noms des membres de l'équipe) ;
> - l'URL de votre dépôt GitHub ;
> - si le dépôt est privé, une invitation envoyée au compte de l'enseignant.

---

## 1. Les trois livrables évalués

| Livrable | Emplacement dans le dépôt | Pondération |
|---|---|:---:|
| Texte structuré IMRaD | `article/` | 50 % |
| Dépôt GitHub (organisation, chaîne de traitement, traçabilité) | Ensemble du dépôt | 30 % |
| Journal de recherche | `journal/` | 20 % |

Le journal et le dépôt représentent la moitié de la note : ils sont évalués pour eux-mêmes, et non seulement comme support de l'article.

---

## 2. Structure minimale du dépôt

```text
mon_projet/
├── README.md
├── article/
│   └── article.md
├── journal/
│   └── journal_de_bord.md
├── chaine/
│   ├── 01_question_et_cadre/
│   │   └── README.md
│   ├── 02_conception_du_corpus/
│   │   └── README.md
│   ├── 03_acquisition/
│   │   ├── README.md
│   │   └── code/ ou protocole_acquisition.md
│   ├── 04_preparation/
│   │   ├── README.md
│   │   └── code/ ou protocole_preparation.md
│   ├── 05_analyse/
│   │   ├── README.md
│   │   ├── plan_analyse.md
│   │   └── code/ ou protocole_analyse.md
│   └── 06_validation/
│       └── README.md
├── donnees/
│   ├── inventaire.csv
│   └── README.md
└── .gitignore
```

Les noms de vos scripts, notebooks et fichiers intermédiaires sont libres. Les dossiers ci-dessus, eux, doivent exister et être documentés.

### `README.md` à la racine

Il présente le projet en quelques lignes :

- titre et question de recherche ;
- auteur(s) ;
- corpus étudié (source, périmètre, nombre de documents) ;
- plan du dépôt et ordre de lecture ;
- comment reproduire la chaîne (environnement, ordre d'exécution) ;
- statut des données : ce qui est dans le dépôt, ce qui ne l'est pas et pourquoi (droits, taille).

---

## 3. La chaîne de traitement (`chaine/`)

Chaque étape est un sous-dossier contenant **au minimum un `README.md`**, accompagné d'un **notebook ou script** et/ou d'un **protocole** lorsque l'étape comporte une procédure.

Un protocole manuel documenté est accepté à la place du code lorsque c'est la démarche appropriée (collecte manuelle, annotation, lecture qualitative).

| Étape | Question à laquelle elle répond | Contenu minimal |
|---|---|---|
| `01_question_et_cadre/` | Que cherche-t-on et pourquoi ? | `README.md` : question, sous-questions, phénomène observé, observables, hypothèses ou attentes |
| `02_conception_du_corpus/` | Quels documents faut-il, et pourquoi ceux-là ? | `README.md` : sources retenues, critères d'inclusion et d'exclusion, unité documentaire, métadonnées prévues, faisabilité et droits |
| `03_acquisition/` | Comment les documents ont-ils été obtenus ? | `README.md` + code ou protocole : conditions d'accès vérifiées (`robots.txt`, conditions d'utilisation), pilote, collecte complète, contrôle de couverture |
| `04_preparation/` | Comment les textes ont-ils été extraits et transformés ? | `README.md` + code ou protocole : extraction du texte et des métadonnées, nettoyage, annotation morphosyntaxique, choix des unités, représentation (ex. matrices) |
| `05_analyse/` | Quelles analyses répondent à la question ? | `README.md`, `plan_analyse.md` + code ou protocole : analyses descriptive, principale et secondaire, visualisations, retour aux textes |
| `06_validation/` | Les résultats tiennent-ils ? | `README.md` : contrôles effectués (stabilité, sensibilité aux paramètres, lecture de passages, contre-exemples), limites |

### Ce que chaque `README.md` d'étape doit indiquer

1. **Entrées** : fichiers utilisés et étape qui les a produits.
2. **Procédure** : ce qui est fait, dans quel ordre, avec quel code ou protocole.
3. **Décisions et paramètres** : choix faits et leur justification au regard de la question.
4. **Sorties** : fichiers produits et emplacement.
5. **Contrôles** : ce qui a été vérifié et le résultat.
6. **Limites** : ce qui reste incertain, incomplet ou à reprendre.

### Exigences transversales

- Les données sources ne sont jamais modifiées ; chaque transformation produit un nouveau fichier.
- Un identifiant stable relie chaque document de l'acquisition à l'analyse (`donnees/inventaire.csv`).
- Le code s'exécute dans l'ordre, depuis les données, sans manipulation cachée.
- Aucun mot de passe, clé d'API ou jeton dans le dépôt.
- Les documents non redistribuables ne sont pas déposés ; leur absence est expliquée.

---

## 4. Le journal de recherche (`journal/journal_de_bord.md`)

Le journal n'est pas un relevé d'actions : il explique **pourquoi** les choix ont été faits. Il est tenu tout au long du projet, avec des entrées datées.

### Structure d'une entrée

```markdown
## AAAA-MM-JJ — [Titre court de la décision]

### Observation
[Ce que vous avez constaté.]

### Options envisagées
1. [...]
2. [...]

### Décision
[L'option retenue.]

### Justification
[Pourquoi, au regard de la question de recherche.]

### Conséquences
[Ce que cela change pour le corpus, l'analyse ou l'article. Lien vers le fichier ou le commit concerné.]
```

### Minimum attendu

Au moins une entrée significative par étape de la chaîne, par exemple :

- formulation ou révision de la question ;
- choix ou abandon d'une source ;
- résultat du pilote et décision d'étendre la collecte ;
- règle de nettoyage ou d'exclusion (notes, références, langues) ;
- choix des unités d'observation et de la représentation ;
- choix de la méthode d'analyse et de ses paramètres ;
- retour aux textes qui confirme ou modifie une interprétation ;
- usage d'un outil d'IA (quoi, pour quelle tâche, comment le résultat a été vérifié).

---

## 5. Le texte structuré IMRaD (`article/`)

Un texte court, de type article scientifique, qui s'appuie sur la chaîne et renvoie au dépôt.

| Section | Contenu attendu |
|---|---|
| **Introduction** | Contexte, problème, question de recherche, intérêt pour l'étude des langues de spécialité |
| **Méthodes** | Corpus (source, périmètre, effectifs, conditions d'accès), acquisition, préparation, analyses et paramètres principaux, contrôles. Renvois aux dossiers de `chaine/` |
| **Résultats** | Résultats contrôlés uniquement, avec effectifs, figures ou tableaux légendés, et extraits de textes à l'appui |
| **Discussion** | Interprétation au regard de la question, limites du corpus et des méthodes, pistes |

Ajouter un titre, un court résumé et une liste de références.

### Exigences

- Toute affirmation chiffrée correspond à une sortie présente ou documentée dans le dépôt.
- Les figures et tableaux indiquent leur source (fichier ou étape).
- Les résultats exploratoires ou non validés sont présentés comme tels.
- Les citations de textes du corpus sont référencées par leur identifiant.

---

## 6. Checklist avant la remise

- [ ] Le dépôt est accessible (public, ou invitation envoyée à l'enseignant).
- [ ] Le `README.md` racine présente le projet et l'ordre de lecture.
- [ ] Les six dossiers de `chaine/` existent, chacun avec un `README.md`.
- [ ] Les étapes 03, 04 et 05 contiennent un notebook, un script ou un protocole.
- [ ] `donnees/inventaire.csv` relie les documents à leurs identifiants.
- [ ] Le dossier `journal/` contient `journal_de_bord.md`, avec des entrées datées et justifiées.
- [ ] Le dossier `article/` contient le texte IMRaD complet.
- [ ] Les résultats de l'article renvoient à des sorties du dépôt.
- [ ] Aucun secret ni document non redistribuable n'est déposé.
- [ ] Le dernier commit est poussé sur GitHub avant le 10 janvier 2027.
- [ ] Le courriel de remise indique le nom et l'URL du dépôt.
