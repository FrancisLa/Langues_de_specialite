# Langages et mini-langages du cours

Ce document présente les langages et les notations dont vous pourriez avoir besoin dans le cours, de la collecte du corpus à la rédaction de l'article. Pour chacun, il donne une explication très brève, un texte de référence et une vidéo.

Vous n'avez pas à tout maîtriser. Lisez les sections utiles à votre projet, au moment où vous en avez besoin.

| Niveau | Signification |
|---|---|
| Essentiel | Utilisé par tous les projets du cours |
| Utile | Utilisé selon la source, la méthode ou l'outil choisi |
| Pour aller plus loin | Facultatif |

Les vidéos sont en anglais : sous-titres et traduction automatique disponibles sur YouTube. Les textes sont en français quand une bonne référence existe.

---

## 1. Rédiger et documenter

### Markdown — essentiel

Syntaxe légère pour écrire du texte structuré : titres (`#`), listes (`-`), liens, tableaux, blocs de code. Les README, le journal de recherche et les exercices du cours sont écrits en Markdown, et GitHub les affiche directement.

- Texte : [Markdown Guide, syntaxe de base](https://www.markdownguide.org/basic-syntax/)
- Vidéo : [Markdown Crash Course, Traversy Media](https://www.youtube.com/watch?v=HUBNt18RFbo)

### Git et GitHub — essentiel

Git conserve l'historique des versions de vos fichiers. GitHub héberge le dépôt en ligne. Dans le cours, on utilise surtout GitHub Desktop : commit (enregistrer une version), push (envoyer), pull (récupérer). Ce n'est pas un langage, mais un vocabulaire à connaître.

- Texte : [Pro Git, en français](https://git-scm.com/book/fr/v2) ; pour débuter : [GitHub Docs, Hello World](https://docs.github.com/fr/get-started/start-your-journey/hello-world)
- Vidéo : [Git and GitHub for Beginners, freeCodeCamp](https://www.youtube.com/watch?v=RGOj5yH7evk)

---

## 2. Programmer

### Python — essentiel

Langage principal des notebooks du cours. On utilise un style simple : variables, listes, boucles `for`, conditions `if`, et quelques bibliothèques.

- Texte : [Tutoriel Python officiel, en français](https://docs.python.org/fr/3/tutorial/index.html)
- Vidéo : [Learn Python, Full Course for Beginners, freeCodeCamp](https://www.youtube.com/watch?v=rfscVS0vtbw)

### Notebooks Jupyter et Colab — essentiel

Un notebook (`.ipynb`) alterne cellules de texte (Markdown) et cellules de code (Python). L'ordre d'exécution des cellules compte : relancez tout depuis le début avant de conclure.

- Texte : [Documentation Jupyter](https://docs.jupyter.org/en/latest/)
- Vidéo : [Jupyter Notebook Tutorial, Corey Schafer](https://www.youtube.com/watch?v=HW29067qVWk)

### pandas — essentiel

Bibliothèque Python pour les tableaux (`DataFrame`) : lire un CSV, sélectionner des colonnes, filtrer des lignes, compter. Elle sert à l'inventaire, aux métadonnées et aux résultats.

- Texte : [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html)
- Vidéo : [Python Pandas Tutorial, Part 1, Corey Schafer](https://www.youtube.com/watch?v=ZyhVh-qRZPA)

### spaCy — utile

Bibliothèque de traitement automatique des langues : tokenisation, lemmes, catégories grammaticales, dépendances. Ses annotations sont des prédictions à vérifier.

- Texte : [spaCy 101](https://spacy.io/usage/spacy-101)
- Vidéo : [Natural Language Processing with spaCy & Python, Course for Beginners](https://www.youtube.com/watch?v=dIUTsFT2MeQ)

### Terminal (bash) — pour aller plus loin

Interface en lignes de commande : se déplacer dans les dossiers (`cd`, `ls`), installer un paquet. Dans le cours, seules quelques commandes d'installation apparaissent (`pip install`). Le terminal devient utile si vous travaillez en local.

- Texte : [The Unix Shell, Software Carpentry](https://swcarpentry.github.io/shell-novice/)
- Vidéo : [Linux/Mac Terminal Tutorial, Corey Schafer](https://www.youtube.com/watch?v=j6vKLJxAKfw)

---

## 3. Lire le Web

### HTML — essentiel

Langage de balisage des pages Web. Une balise (`<p>`) encadre un contenu ; un attribut (`class="texte"`) la qualifie. Le texte d'un article et ses métadonnées (`<meta name="citation_title">`) se trouvent dans le HTML.

- Texte : [MDN, syntaxe de base du HTML, en français](https://developer.mozilla.org/fr/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)
- Vidéo : [HTML Full Course, freeCodeCamp](https://www.youtube.com/watch?v=pQN-pnXPaVg) (longue ; la première heure suffit)

### XPath — essentiel

Mini-langage pour désigner des éléments dans un document HTML ou XML. `//p` trouve tous les paragraphes ; `//meta[@name="citation_title"]/@content` récupère la valeur d'un attribut.

- Texte : [MDN, XPath](https://developer.mozilla.org/en-US/docs/Web/XML/XPath)
- Vidéo : [XPath Tutorial for Beginners, Software and Testing Training](https://www.youtube.com/watch?v=ags-f80bne0) (exemples tirés des tests logiciels, mais la syntaxe est la même)

### robots.txt — essentiel si vous moissonnez

Fichier texte placé à la racine d'un site. Il indique aux robots les chemins à ne pas parcourir (`User-agent`, `Disallow`, `Allow`). Il ne constitue pas une autorisation juridique de collecte ou de redistribution.

- Texte : [Google, introduction au robots.txt, en français](https://developers.google.com/search/docs/crawling-indexing/robots/intro?hl=fr) ; norme : [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html)
- Vidéo : [What can you actually put in a robots.txt?, Google Search Central](https://www.youtube.com/watch?v=-jHONLQgE-s)

---

## 4. Manipuler le texte

### ASCII, Unicode et UTF-8 — essentiel

ASCII code 128 caractères, sans accents. Unicode attribue un numéro à chaque caractère de toutes les écritures ; UTF-8 est la façon la plus courante de l'enregistrer en octets. Pour vous, cela explique les accents cassés (`Ã©`), les apostrophes droites ou courbes, les espaces insécables et la normalisation (NFC). Enregistrez toujours vos fichiers en UTF-8.

- Texte : [Guide Unicode de Python, en français](https://docs.python.org/fr/3/howto/unicode.html)
- Vidéo : [Characters, Symbols and the Unicode Miracle, Computerphile](https://www.youtube.com/watch?v=MijmeoH9LT4)

### Expressions régulières (regex) — essentiel

Mini-langage pour décrire des motifs de texte : `\d{4}` (quatre chiffres), `\s+` (un ou plusieurs espaces), `|` (ou). En Python, le module `re` les applique (`re.findall`, `re.sub`). Testez-les toujours sur des exemples avant de les appliquer au corpus.

- Texte : [Guide des expressions régulières de Python, en français](https://docs.python.org/fr/3/howto/regex.html)
- Vidéo : [Python Tutorial: re Module, Corey Schafer](https://www.youtube.com/watch?v=K8L6KVGG-7o)

---

## 5. Enregistrer les données et les paramètres

### CSV — essentiel

Tableau en texte brut : une ligne par enregistrement, colonnes séparées par une virgule ou un point-virgule. L'inventaire, les métadonnées et les résultats du cours sont en CSV. Attention au séparateur et à l'encodage à l'ouverture dans un tableur.

- Texte : [RFC 4180, format CSV](https://www.rfc-editor.org/rfc/rfc4180)
- Vidéo : voir la vidéo pandas ci-dessus, qui montre la lecture d'un CSV.

### JSON — utile

Format de données structurées en paires clé-valeur et en listes, entre accolades. On le rencontre dans les API, les métadonnées et les exports de plateformes.

- Texte : [Présentation de JSON, en français](https://www.json.org/json-fr.html)
- Vidéo : [Learn JSON in 10 Minutes, Web Dev Simplified](https://www.youtube.com/watch?v=iiADhChRriM)

### YAML — utile

Format lisible pour écrire des paramètres (`nombre_themes: 5`), utilisé pour les fichiers de configuration des analyses. L'indentation en espaces y a un sens.

- Texte : [Learn YAML in Y minutes](https://learnxinyminutes.com/yaml/)
- Vidéo : [YAML Tutorial, TechWorld with Nana](https://www.youtube.com/watch?v=1uFVr15xDGg)

### Pickle et matrices `.npz` — utile

Formats binaires propres à Python : Pickle enregistre un objet entier (par exemple un tableau contenant les HTML), `.npz` enregistre une matrice creuse. N'ouvrez un fichier Pickle que s'il provient d'une source de confiance : sa lecture peut exécuter du code.

- Texte : [Documentation du module pickle](https://docs.python.org/fr/3/library/pickle.html)

---

## Par où commencer

1. Markdown et GitHub, pour tenir votre dépôt et votre journal.
2. Python, les notebooks et pandas, pour suivre les démonstrations.
3. HTML, XPath et robots.txt, avant la collecte.
4. Unicode et regex, avant la préparation.
5. CSV, YAML et JSON, au fur et à mesure.
