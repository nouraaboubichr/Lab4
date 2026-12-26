# Maîtriser l'intégration continue avec GitHub Actions

Mini-projet Node.js qui implémente une addition et une multiplication avec des tests automatisés et un workflow CI.

## Prérequis

- Git
- Node.js 18 ou supérieur et npm
- Un compte GitHub

## Structure du projet

```text
ci-lab-nodejs/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── index.js
├── index.test.js
├── package.json
├── package-lock.json
└── README.md
```

Le projet ne nécessite aucune dépendance externe. Le fichier package-lock.json est inclus pour permettre le cache npm dans le workflow.

## 1. Exécuter l'application et les tests

Dans le répertoire extrait :

```bash
npm install
node -e "const {add,multiply}=require('./index'); console.log(add(2,3),multiply(4,5))"
npm run lint
npm test
```

Le calcul affiche `5 20`, puis le contrôle de syntaxe réussit et les deux tests unitaires doivent passer (2 réussis, 0 échec).

## 2. Comprendre le workflow CI

Le fichier `.github/workflows/ci.yml` définit :
- **push** sur main : exécute la CI au moment du push.
- **pull_request** vers main : valide les changements proposés.
- **workflow_dispatch** : lancement manuel.
- **build** : job exécuté sur ubuntu-latest.

Étapes du job, dans l'ordre :

1. Checkout du code (`actions/checkout@v4`).
2. Configuration de Node.js et du cache npm (`actions/setup-node@v4`).
3. Installation des dépendances (`npm install`).
4. Vérification de la syntaxe (`npm run lint`).
5. Exécution des tests (`npm test`).

La version Node.js 18 et les actions @v4 reprennent le sujet de TP. Pour un projet de production, choisir des versions maintenues. Une étape qui retourne un code d'erreur fait échouer le job et les étapes suivantes ordinaires ne s'exécutent pas.

## 3. Déclencher le pipeline sur GitHub

Créer sur GitHub un dépôt **ci-lab-nodejs**, vide (sans README automatique), puis exécuter dans le dossier extrait les commandes suivantes. Remplacer VOTRE-USERNAME par votre identifiant.

```bash
git init -b main
git add .
git commit -m "feat: application Node.js et workflow CI"
git remote add origin https://github.com/VOTRE-USERNAME/ci-lab-nodejs.git
git push -u origin main
```

Ouvrir le dépôt GitHub, puis l'onglet **Actions**. Sélectionner **CI Pipeline**, puis l'exécution et le job **build** pour consulter chaque étape. Une exécution réussie apparaît en vert.

Si le dépôt existe déjà avec un README, le cloner dans un autre dossier, y copier les fichiers du ZIP (y compris .github), puis effectuer git add, git commit et git push, sans réinitialiser le dépôt.

## 4. Tester volontairement un échec sur une Pull Request

Créer une branche :

```bash
git checkout -b feature/test-ci
```

Modifier temporairement la fonction add dans index.js : remplacer `return a + b;` par `return a - b;`.

```bash
npm test
git add index.js
git commit -m "test: simuler un échec de la CI"
git push -u origin feature/test-ci
```

Sur GitHub, créer une Pull Request de feature/test-ci vers main. Le test de add échouera car le résultat obtenu est -1 au lieu de 5. Consulter le job dans Actions.

Corriger index.js en rétablissant `return a + b;` :

```bash
npm test
git add index.js
git commit -m "fix: corriger la fonction add"
git push
```

La CI se relance sur la PR. Vérifier que les deux tests passent avant de fusionner.

<img width="484" height="367" alt="image" src="https://github.com/user-attachments/assets/dca38733-77db-41fc-9115-a40246d2201d" />
<img width="466" height="292" alt="image" src="https://github.com/user-attachments/assets/4f1d1a65-3634-4adb-9b4a-6726ed96abe0" />
<img width="354" height="406" alt="image" src="https://github.com/user-attachments/assets/a264924e-c58c-44da-8fa8-706b505e55f5" />



