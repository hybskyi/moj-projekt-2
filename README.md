# Učím sa Git / GitHub
Tento repozitár obsahuje ukážkový projekt ktorý obsahuje dve vetvy:

| Vetva | Prostredie |
|---|---|
| `main` | produkcia |
| `test` | testovacie prostredie |

Projekt bude mať lineárnu históriu, pričom merge sa vykonáva cez Pull requesty v GitHube.

## Založenie projektu

### 1. inicializácia projektu a iniciálny commit

```bash
git init
git branch -M main
git add .
git commit -m "initial commit"
```

Vznikne iniciálna verzia projektu vo vetve main

### 2. Vytvorenie repozitára v GitHube

- nezakladať automaticky README
- nepridávať .gitignore
- nepridávať licenciu

### 3. prepojenie projektu s GitHubom

```bash
git remote add origin https://github...
git push -u origin main
```

### 4. Vytvorenie vetvy test

```bash
git switch -c test
git push -u origin test
```
Na GitHube sa teraz budú nachádzať dve vetvy:
- main
- test

## Nastavenie git-u pre aktuálny projekt

```bash
# git pull bude robiť rebase namiesto merge:
git config pull.rebase true

# pred rebase sa automaticky odložia neuložené zmeny a potom ich vráti:
git config rebase.autoStash true

# odstránia sa referencie na vetvy vymazané na GitHube
git config fetch.prune true
```

## Bežný vývoj projektu

Pri ďalšom vývoji sa nepoužívajú priamo vetvy main a test na tvorbu nových zmien.

Pre každú funkcionalitu alebo opravu vytvoríme samostatnú vývojovú vetvu.

### 1. Vytvorenie vývojovej vetvy

Vychádza sa z vetvy `test`

```bash
git switch test
git pull origin test

git switch -c feature/novy-modul
```

Vznikne nová vetva `feature/novy-modul`

### 2. Vývoj a ukladanie zmien

Prebieha lokálne a po dokončení sa vykoná commit:

```bash
git add .
git commit -m "add new module"
```

### 3. Odoslanie vývojovej vetvy na GitHub

```bash
git push -u origin feature/novy-modul
```

Vývojová vetva sa nachádza na GitHube ale ešte nemení testovaciu ani produkčnú vetvu.

### 4. Pull Request (PR) do vetvy test

GitHub -> Compare & pull request

base : test <- compare : feature/novy-modul

... Create pull request

