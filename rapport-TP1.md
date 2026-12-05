# Rapport TP1 – Git en local

- Nom :
- Prénom :
- Groupe :
- Date :

Collez les sorties du terminal telles quelles dans les blocs ```` ```text ```` prévus. Pour les explications, quelques phrases avec vos propres mots suffisent.

Gardez ce fichier en dehors de vos dépôts Git.

## Exercice 0 – Configuration du poste

### Q0.1 – Version de Git et configuration finale

```text
(collez ici la sortie de git --version)
```

```text
(collez ici la sortie de git config --list --global)
```

### Q0.2 – À quoi servent le nom et l'e-mail configurés ? Où les retrouvera-t-on ? Pourquoi est-ce important en équipe ?

Réponse :

## Exercice 1 – Premier dépôt, commit et `.gitignore`

### Q1.1 – Dans quelle zone se trouve `hello.py` à l'étape 3 ?

```text
(collez ici la sortie de git status de l'étape 3)
```

Explication (à l'aide des trois zones) :

### Q1.2 – `git status` avant et après l'étape 6. Pourquoi faut-il commiter le `.gitignore` ?

Avant l'étape 6 :
```text

```

Après l'étape 6 :
```text

```

Explication :

## Exercice 1b – Observer, annuler, corriger

### Q1b.1 – `git diff` et `git diff --staged` après le `add`

`git diff` :
```text

```

`git diff --staged` :
```text

```

Quelle différence entre les deux commandes ?

### Q1b.2 – Quelle version de `hello.py` est enregistrée dans le commit de l'étape 5 ?

`git show HEAD:hello.py` :
```text

```

`git status` :
```text

```

Explication :

## Exercice 2 – Créer et changer de branche

### Q2.1 – Contenu de `hello.py` sur `main` à l'étape 3. Que fait `git switch` à vos fichiers ?

```text
(collez ici le contenu de hello.py)
```

Explication :

## Exercice 3 – Fusionner des branches

### Q3.1 – Le fichier `lib.py` existe-t-il sur la branche `pays` ? Pourquoi ?

Réponse :

### Q3.2 – Graphe final et repérage des deux fusions

```text
(collez ici la sortie de git log --oneline --graph --all)
```

Où sont les deux fusions dans le graphe ?

## Exercice 4 – Gérer un conflit

### Q4.1 – Contenu de `equipe.txt` pendant le conflit

```text
(collez ici le contenu de equipe.txt avec les marqueurs)
```

Quelle ligne est en conflit ? Pourquoi la ligne 5 n'en provoque-t-elle pas ?

### Q4.2 – Graphe final

```text

```

## Exercice 4b – Tag et notebook

### Q4b.1 – Où se trouve le tag après le nouveau commit ? Différence entre un tag et une branche

```text
(collez ici la sortie de git log --oneline --graph --all)
```

Explication :

### Q4b.2 – Le notebook apparaît-il modifié ? Pourquoi est-ce gênant à plusieurs ?

```text
(collez ici un extrait de git diff)
```

Explication :

## Exercice 5 – Sans recette

### Q5.1 – Toutes les commandes Git utilisées, dans l'ordre

```text

```

### Q5.2 – Graphe final. Y a-t-il eu un conflit ? Pourquoi ?

```text

```

Explication :

### Q5.3 – `git status` final. Comment vérifiez-vous que `data/` n'est pas versionné ?

```text

```

Explication :
