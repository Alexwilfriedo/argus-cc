# Argus — plugin QA/QE pour Claude Code

**Argus** est un agent QA/QE invocable par `/argus` dans Claude Code. Il dialogue, puis :
- **installe un harness `@playwright/test` de non-régression** dans ton projet (régression visuelle,
  accessibilité axe/WCAG, Core Web Vitals, liens, console/réseau, sécurité DAST/SCA/headers/authz,
  rapports JSON/JUnit/HTML, CI GitHub Actions) ;
- ou mène un **audit live** d'une app web (mode EXPLORE), avec une couche **démo vidéo** optionnelle (DEMO).

Trois modes : **EXPLORE** (audit), **DEMO** (capture YouTube), **REGRESS** (suite déterministe, gating CI).

---

## Nouveautés de la 1.2

> **Déjà installé ?** Le parcours de mise à jour est décrit plus bas : [Déjà installé ?](#déjà-installé-)

Depuis la 1.1.x, Argus ne se contente plus de remettre un rapport à la fin : il mène la recette comme une campagne que l’on suit de bout en bout. Exemple sur une application d’inscription à un atelier (application factice fournie avec les tests de ce dépôt, données synthétiques) :

> « Explore l’application de recette, montre-moi ton plan, puis teste le formulaire d’inscription. »

**1. Découverte, puis plan avant toute exécution.** Argus parcourt l’application en lecture seule, relève écrans, rôles, formulaires et champs, puis propose son plan : ici 4 écrans, 2 formulaires, 27 cas. Rien n’est lancé avant que le plan soit montré. Une fois figé, le plan se conserve et une découverte tardive s’y ajoute avec son motif.

![Page « Plan » du tableau de bord : Argus a exploré l’application et propose 27 cas, rangés par fonction](docs/images/plan.png)

*Le plan proposé après l’exploration, fonction par fonction.*

**2. Formulaires vérifiés sur leur effet.** Les cas d’un formulaire sont dérivés de l’inventaire : valeurs valides, champs vides, bornes, formats, champs liés, refus du navigateur puis du serveur, double soumission, modification, relecture après rechargement. Chaque cas vérifie l’effet (la valeur relue, ou son absence après un refus), pas seulement l’affichage.

**3. Suivi en direct.** Le tableau de bord local s’ouvre dès le plan, à une adresse `http://127.0.0.1:8787` qui ne change pas (port au choix). La même page montre l’exploration, le plan, puis chaque cas qui passe par « en cours » avant de recevoir son résultat. Six états sont distingués et un succès sans vidéo lisible n’est jamais affiché en vert.

![Accueil de la campagne de démonstration : 24 cas réussis, 2 échoués, 1 bloqué, avec la couverture par fonction et par rôle](docs/images/campagne.png)

*La campagne de démonstration à sa clôture : 24 réussis, 2 échoués, 1 bloqué.*

**4. Tentatives, vidéo et captures de chaque défaut.** Chaque cas a un lien stable. On y lit les étapes et leur durée, l’attendu et l’observé, la vidéo du test avec un repère par étape, la capture prise au moment de l’échec et toutes les tentatives : une relance s’ajoute aux précédentes, le premier échec reste visible.

![Page d’un cas en échec : étapes, attendu et observé, vidéo avec ses repères et capture de l’écran au moment de l’échec](docs/images/cas-en-echec.png)

*Un défaut de l’application de démonstration : deux validations rapprochées créent deux inscriptions.*

**5. Bilan PDF.** À la clôture, la campagne produit un PDF lisible hors ligne à partir du même plan et des mêmes résultats, y compris quand des cas restent non vérifiés.

**6. Affichage adaptatif.** Le tableau de bord se lit du téléphone au grand écran, sans défilement horizontal ni mot coupé (contrôlé de 390 à 1440 px).

<img src="docs/images/telephone-cas.png" alt="Le même cas en échec sur un écran de téléphone : la vidéo passe avant les étapes" width="300">

*Le même cas sur téléphone : la preuve d’abord, les étapes ensuite.*

**7. Plus rapide.** Le PDF s’exporte avec le navigateur que Playwright a déjà installé, chaque résultat n’est lu qu’une fois et les tests se lancent sans passer par `npx`. Sur la démonstration, la campagne dure environ 14 % de moins et l’export du PDF passe de 0,7 s à 0,3 s.

Détail du parcours : [Parcours de campagne](skills/argus/references/campaign.md) · [Génération du PDF](skills/argus/references/pdf.md)

## Android, iOS et rapport PDF

Demander à Argus de tester un binaire local, par exemple « Vérifie le refus des périodes inversées sur Android et iOS et remets le rapport PDF ». Argus prépare les cas métier, exécute les flows Maestro sur chaque appareil et rapproche le plan des résultats observés. Un produit mixte peut réunir les résultats Playwright, Maestro et les contrôles exploratoires dans le même PDF.

[Guide Maestro](skills/argus/references/mobile.md) · [Génération du PDF](skills/argus/references/pdf.md)

## Campagne suivie et tableau de bord local

Demander par exemple « Explore l’application de recette, montre-moi ton plan, puis teste les formulaires ». Argus explore sans rien modifier, présente son plan avant d’exécuter, puis tient à jour un tableau de bord local : progression, couverture par fonction et par rôle, un lien stable par cas, la vidéo de chaque test exécuté, les captures de chaque problème, les tentatives et les durées. Six états sont distingués (prévu, en cours, réussi, échoué, bloqué, non exécuté) et un succès sans vidéo lisible n’est jamais affiché en vert. Le dossier de campagne reste sur la machine, ignoré par Git.

[Parcours de campagne](skills/argus/references/campaign.md)

Le tableau de bord embarque la police JetBrains Mono, distribuée sous licence SIL Open Font License 1.1 (`skills/argus/assets/dashboard/JetBrainsMono-OFL.txt`).

## Déjà installé ?

Les commandes `claude plugin …` se tapent dans un terminal. Elles ne demandent pas de session ouverte.

### 1. Reconnaître son installation et sa version

```bash
claude plugin list
```

| Ce que l’on voit | Installation | Version |
|---|---|---|
| `argus@alexwilfriedo`, sans ligne `Read from` | plugin installé depuis la place de marché GitHub | ligne `Version` |
| `argus@alexwilfriedo` avec `Read from: <dossier>` | plugin lu depuis un clone local | ligne `Version`, celle du clone |
| rien, mais le dossier `~/.claude/skills/argus/` existe | copie manuelle du skill | pas de numéro : comparer avec un clone (voir plus bas) |

### 2. Savoir quelle version on va recevoir

La place de marché GitHub suit la branche par défaut du dépôt, `main`. Une version encore en pull request n’y est pas : tant que la 1.2.2 n’est pas fusionnée dans `main`, les commandes de mise à jour répondent « already at the latest version » et laissent la version en place. Pour lire la version publiée :

```bash
curl -fsS https://raw.githubusercontent.com/Alexwilfriedo/argus-cc/main/.claude-plugin/plugin.json | grep '"version"'
```

Pour essayer une version avant sa fusion, nommer la branche qui la contient, dans une installation neuve ou après `claude plugin marketplace remove alexwilfriedo` :

```bash
claude plugin marketplace add 'https://github.com/Alexwilfriedo/argus-cc.git#<branche>'
claude plugin install argus@alexwilfriedo
```

### 3. Mettre à jour

**Plugin installé depuis GitHub**

```bash
claude plugin marketplace update alexwilfriedo
claude plugin update argus@alexwilfriedo
claude plugin list
```

**Plugin lu depuis un clone local**

```bash
git -C /chemin/vers/argus-cc pull
claude plugin list
```

Le plugin est lu dans le dossier : il suit le clone, sans autre commande.

**Copie manuelle du skill**

```bash
git -C /chemin/vers/argus-cc pull
grep '"version"' /chemin/vers/argus-cc/.claude-plugin/plugin.json
cp -R ~/.claude/skills/argus ~/argus-skill-avant-maj
diff -rq /chemin/vers/argus-cc/skills/argus ~/.claude/skills/argus
rsync -a /chemin/vers/argus-cc/skills/argus/ ~/.claude/skills/argus/
```

`cp` garde l’ancienne copie pour le retour arrière, `diff -rq` liste ce qui va changer, retouches personnelles comprises, et `rsync` pose la nouvelle version. Une retouche faite dans un fichier se reporte ensuite dans le nouveau fichier, à partir de `diff -u ~/argus-skill-avant-maj/SKILL.md ~/.claude/skills/argus/SKILL.md` : garder l’ancien fichier priverait Argus des nouvelles consignes.

Dans tous les cas, la nouvelle version se charge à la prochaine session, ou tout de suite avec `/reload-plugins` dans une session ouverte.

### Ce que la mise à jour ne touche pas

- **Les campagnes.** Un dossier de campagne vit dans le projet testé, pas dans Argus : plan, résultats, vidéos et captures restent en place. Le tableau de bord d’une campagne existante prend la nouvelle présentation au prochain `dashboard.py serve` ou `dashboard.py build`.
- **Le harness d’un projet déjà équipé.** `install.sh` n’écrase jamais un fichier existant. Le relancer dans le projet ajoute les fichiers de campagne et conserve `argus.config.ts` et le reste. Un `playwright.config.ts` posé en 1.1.x doit recevoir à la main les trois ajouts de campagne (vérification préalable, rapporteur, vidéo de chaque cas), que montre :

  ```bash
  diff "$SKILL_DIR/assets/scaffold/playwright.config.ts" playwright.config.ts
  ```

  `SKILL_DIR` est le dossier du skill installé.

### Vérifier, puis ouvrir un premier suivi

`claude plugin list` affiche `Version: 1.2.2` (pour une copie manuelle, `diff -rq` ne signale plus que les retouches personnelles). Dans une nouvelle session, demander par exemple « Explore l’application de recette, montre-moi ton plan » : Argus donne l’adresse du tableau de bord dès le plan.

### Revenir en arrière

- **Plugin** : installer depuis un clone placé sur l’ancienne version.

  ```bash
  git -C /chemin/vers/argus-cc checkout <commit ou branche de l’ancienne version>
  claude plugin marketplace remove alexwilfriedo
  claude plugin marketplace add /chemin/vers/argus-cc
  claude plugin install argus@alexwilfriedo
  ```

- **Copie manuelle** : remettre la sauvegarde.

  ```bash
  mv ~/.claude/skills/argus ~/argus-skill-nouvelle-version
  cp -R ~/argus-skill-avant-maj ~/.claude/skills/argus
  ```

## Première installation

### Option A — Plugin (recommandé)
Dans Claude Code :
```
/plugin marketplace add https://github.com/Alexwilfriedo/argus-cc
/plugin install argus@alexwilfriedo
```
> En local sans Git : `/plugin marketplace add /chemin/vers/argus`.

Puis, dans n'importe quel projet :
```
/argus
```

### Option B — Copie manuelle du skill
```bash
cp -R argus/skills/argus ~/.claude/skills/argus
```
Le skill `/argus` est alors disponible dans toutes tes sessions.

---

## Utilisation

1. Tape `/argus`. Il te demande l'objectif (installer le harness ou lancer un audit), l'URL,
   l'environnement, l'auth, etc.
2. Pour le harness : il copie le scaffold, tu édites **`argus.config.ts`** (URL, routes, breakpoints,
   navigateurs, seuils), puis :
   ```bash
   npm install
   npx playwright install --with-deps chromium
   npm run argus:test        # suite complète (smoke, visual, a11y, links, security, authz)
   npm run argus:report      # rapport HTML Argus
   ```

## Prérequis
- **Node ≥ 18**, npm. Playwright s'installe à l'usage (`npx playwright install`).
- Docker (optionnel) pour le DAST OWASP ZAP (`npm run argus:zap`).

## Garde-fous
Argus est **lecture seule par défaut en prod** ; écritures uniquement en staging/local avec données
jetables ; secrets via variables d'environnement. Détails : `skills/argus/references/methodology.md`.

## Mises à jour
Bumper `version` dans `.claude-plugin/plugin.json` **et** `.claude-plugin/marketplace.json`, puis
commit/push. Côté utilisateur, le parcours est décrit dans [Déjà installé ?](#déjà-installé-).

## Contenu
```
.claude-plugin/{plugin.json, marketplace.json}
skills/argus/
  ├── SKILL.md                 # orchestrateur interactif
  ├── references/              # méthodologie, mode démo, format de rapport
  ├── scripts/install.sh       # copie idempotente du scaffold
  ├── scripts/campaign.py      # plan, tentatives et états d’une campagne
  ├── scripts/forms.py         # scénarios de formulaires dérivés de l’inventaire
  ├── scripts/dashboard.py     # tableau de bord local de la campagne
  └── assets/scaffold/         # le harness @playwright/test réel
```

*Plugin perso · v1.2.2 · MIT*
