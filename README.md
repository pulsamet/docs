# Documentation de Pulsamet

Ce dépôt contient la documentation de [Pulsamet](https://github.com/pulsamet/pulsamet), l'outil d'analytique web auto-hébergé. Les pages sont lues par le site de la documentation, et intégrées à l'interface de Pulsamet à chaque version (le dépôt y est monté en sous-module dans `resources/docs`).

- Chaque page est un fichier Markdown à la racine.
- `documentation.md` est le sommaire : il fixe les rubriques et l'ordre des pages dans la navigation.
- Les liens entre pages sont relatifs (`installation.md`, `operations.md#limites-connues`), pour fonctionner aussi sur GitHub.
- Les images vont dans `images/`.
- Chaque branche documente une version majeure : `0.x` pour la version actuelle. Une nouvelle branche sera créée quand une version cassera la compatibilité.

La documentation technique (architecture, développement, benchmarks) et le changelog restent dans le dépôt du code, car ils évoluent avec lui.
