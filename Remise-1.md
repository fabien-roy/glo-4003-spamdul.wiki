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

TODO : Documentation C4 (C3)

# Design patterns

TODO

# API

Les routes disponibles dans nos [GitHub Pages](https://glo4003ul.github.io/a20-eq4/). Ces pages sont généré via une représentation de notre API REST en RAML.