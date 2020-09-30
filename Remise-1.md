La première remise est le 1er octobre 2020.

Durant cette remise que nous avons : 

 - Déterminé notre architecture de base
 - Construit nos pipelines de CI et CD
 - Documenté notre API avec RAML
 - Remis une documentation C4
 - Complété les récits 1 à 4 de l'aventure 1

# Récits

Notre remise 1 comporte les [récits 1 à 4 de l'aventure 1](Récits-utilisateurs). Tous ces récits sont complétés.

# Burndown chart

TODO

# Architecture logicielle

Notre logiciel possède une architecture hexagonale (Port and adapter). Nos couches externes (les ports) sont les couches `api`, les ressources REST, et `infrastructure`, notre persistence. Notre domaine (services, assembleurs, exceptions et objets de domaine) est au centre de cette architecture.

Un problème de notre architecture en date de la remise 1 est le manque de séparation dans les concepts. Par exemple, la gestion de courriel doit être un autre port, `smtp`. Ce qui utilise les fichiers disponible sur le système doit aussi être un autre port, `filesystem`. De plus, il serait important de séparé `domain`, `services`, `assemblers` et `exceptions`. Ces problèmes seront réglés directement après la remise 1, puisque cela n'empêche pas le fonctionnement de l'application. [Une tâche](https://github.com/GLO4003UL/a20-eq4/issues/69) a été créée à cet effet.

Aussi, notre structure de fichier est composée d'abord en couche (`api`, `domain`, ...) puis en module (`account`, `parking`, ...). Nous allons inverser cela à la remise 2.

## Documentation C4

TODO

# Design patterns

## Utilisés dans le logiciel

 - `Service layer` : Afin d'orchestrer les opérations dans notre domaine, nous utilisons des classes de service. Celles-ci s'occupe simplement d'administrer qui fait quoi et quand. Ces classes s'occupent de l'ordre logique des choses, plutôt que des algorithmes agissant directement sur les données.
 - `Repository` : Pour accéder à notre persistance depuis le domaine, nous utilisons un interface de `Repository` injecté dans nos services. Notre persistance actuelle est simplement sauvegardé dans la mémoire vive.
 - `Assembler` : Pour faire le pont entre nos objets de domaines et nos DTOs, nous utilisons des classes permettant d'assembler un objet d'une couche à une autre.
 - `Factory` : Afin de construire un objet de domaine valide, nous utilisons des classes de création. Ces classes permettent de construire un objet en fonction de certain paramètres et/ou de lui donner un identifiant unique (`id`, `code`, ...).
 - `Object Mother` : Nos tests utilisent des valeurs aléatoires. Ces dernières doivent être valides selon nos règles d'affaire. Pour cela nous utilisons des classes possédant des méthodes statiques de création pour différents attributs de nos objets de domaine.
 - `Builder` : Afin de construire des objet de domaines avec des valeurs aléatoires toujours valides selon nos règles d'affaire, nos tests utilisent des classes de construction. Nous jumelons ce concept à celui d'`Object Mother`. Au sein de nos tests, on peut retrouver un objet de domaine avec `Object Mother` et sans `Builder`, mais jamais l'opposé.
 - `Dependency Injection` : Nous utilisons des classes d'injection pour chaque module de notre application. Les ressources de notre API REST sont donc enregistrées dans la configuration des ressources de notre serveur avec tous les objets nécessaires au démarrage et au fonctionnement de l'application.

## Considérés, mais pas encore implantés

 - `Strategy` : Pour le calcul du montant dû à cause d'infractions, nous avons pensé injecter une stratégie de calcul à l'objet de domaine `Bill`. Ceci est une amélioration prévue pour la remise 2.
 - `Bridge` : Afin d'obtenir le bon fichier, nous avons pensé utiliser le patron de conception `Bridge`, qui permettrait d'injecter dans nos classes de calcul une classe permettant de lire un fichier et d'en ressortir les données. Nous n'aurions ainsi pas lier le concept de type de fichier à classe qui ne sert qu'à calculer. Ceci est un changement à venir.

## Considérés, mais pas retenus

 - TODO

# API

Les routes disponibles dans nos [GitHub Pages](https://glo4003ul.github.io/a20-eq4/). Ces pages sont généré via une représentation de notre API REST en RAML.