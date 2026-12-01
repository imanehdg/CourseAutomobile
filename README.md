# CourseAutomobile

Application Java de simulation de courses automobiles (mini-projet L3 MIAGE, Université Paris Nanterre).

## Membres
- Imane Haddag
- Yasmine Boulil
## Fonctionnalités
- Gestion des voitures (ajout, liste, recherche, modification, suppression)
- Configuration d'une course (distance, voitures participantes)
- Simulation séquentielle tour par tour et classement
- Simulation concurrente (threads, ExecutorService)
- Tests automatisés, pipeline Jenkins, conteneur Docker

## Structure
- `src/` : code Java
- `test/` : tests automatisés
- `docs/` : diagrammes UML
- `Jenkinsfile` : pipeline CI/CD

## Compiler et lancer
    javac -d out src/*.java
    java -cp out Menu          # mode interactif
    java -cp out Menu --auto   # mode automatique (sans saisie)

## Tests
    javac -d out src/*.java test/TestsCourse.java
    java -cp out TestsCourse

## Branches
- `main` : versions stables
- `develop` : intégration
- `feature/*` : fonctionnalités

