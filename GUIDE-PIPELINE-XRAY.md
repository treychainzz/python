# Guide — Pipeline CI/CD : Python → Artifactory → Scan Xray

Ce guide explique la pipeline `.gitlab-ci.yml` qui, à chaque dépôt de code,
publie automatiquement le package Python dans Artifactory et le fait scanner
par JFrog Xray à la recherche de vulnérabilités.

Il est organisé en deux parties :

- **Partie A — Configuration** (à faire **une seule fois**, par une personne technique/admin).
- **Partie B — Utilisation quotidienne** (pour la personne qui dépose le code, sans compétence technique requise).

---

## Vue d'ensemble

La pipeline enchaîne trois étapes automatiques :

La pipeline s'exécute **uniquement sur une seule branche** : celle qui contient
le code Python (paramètre `BRANCHE_CODE` en haut du `.gitlab-ci.yml`). Un dépôt
sur toute autre branche ne déclenche aucune pipeline.

| Étape | Rôle |
|-------|------|
| **audit** | Scanne les dépendances du projet (bibliothèques tierces) |
| **build_publish** | Attribue une version, construit le package et le dépose dans Artifactory |
| **build_scan** | Demande à Xray de scanner le package publié |

Résultat : la personne dépose son code, **tout le reste est automatique**. Si une
vulnérabilité bloquante est trouvée, la pipeline échoue et affiche une erreur.

---

## Partie A — Configuration (une seule fois)

### 1. Créer les dépôts dans Artifactory

Dans la console JFrog, créer trois dépôts PyPI :

| Dépôt | Type | Utilité |
|-------|------|---------|
| `pypi-local` | Local | Stocke **vos** packages publiés |
| `pypi-remote` | Remote (proxy de `pypi.org`) | Récupère les dépendances publiques |
| `pypi-virtual` | Virtual (agrège les deux) | Point d'entrée unique pour la résolution |

> Si vous utilisez d'autres noms, adaptez les variables `REPO_RESOLVE` et
> `REPO_DEPLOY` en haut du fichier `.gitlab-ci.yml`.

### 2. Enregistrer les identifiants dans GitLab

Dans **Settings → CI/CD → Variables**, ajouter :

| Variable | Valeur | Options |
|----------|--------|---------|
| `JF_URL` | `https://<votre-instance>.jfrog.io` | — |
| `JF_ACCESS_TOKEN` | Un *access token* JFrog | Cocher **Masked** et **Protected** |

> Un access token est préférable à un couple utilisateur/mot de passe.

Enfin, en haut du fichier `.gitlab-ci.yml`, renseigner le nom de la branche du
code Python :

```yaml
variables:
  BRANCHE_CODE: "main"   # <-- remplacer par le nom de votre branche
```

C'est le seul point à régler pour cibler la bonne branche.

### 3. Configurer une "watch" Xray (indispensable pour bloquer)

Le scan ne **bloque** la pipeline que si une règle le lui demande. Dans Xray :

1. Créer une **Policy** (ex. « bloquer les vulnérabilités critiques/hautes »).
2. Créer une **Watch** qui applique cette policy au dépôt `pypi-local`.

Sans watch, `build_scan` s'exécute mais ne fait échouer aucune build : les
vulnérabilités seront seulement listées dans Xray, jamais bloquantes.

### 4. Structure du projet Python

Le dépôt de code, sur la branche du code, doit ressembler à ceci :

```
mon-projet/                     (racine de la branche)
├── .gitlab-ci.yml              la pipeline (à ne pas modifier au quotidien)
├── pyproject.toml              définition du package (à configurer une fois)
├── requirements.txt            liste des librairies tierces (à maintenir)
└── src/
    └── mon_package/            le code Python
        ├── __init__.py
        └── ... (tes fichiers .py)
```

Rôle de chaque fichier :

- **`pyproject.toml`** — décrit le package. À configurer **une fois** : y mettre le
  `name` du package. Le champ `version` reste à `"0.0.0"` (la pipeline le réécrit à
  chaque build). Les dépendances sont lues automatiquement depuis `requirements.txt`,
  donc **ce fichier n'est plus à toucher** ensuite.
- **`requirements.txt`** — la liste des librairies tierces, **une par ligne avec sa
  version** (ex. `requests==2.32.3`). C'est le **seul** fichier de dépendances à
  maintenir, et celui que Xray lit pour le scan.
- **`src/mon_package/`** — le code Python. Le nom du dossier doit être un nom de
  module valide (minuscules, chiffres, underscores ; **pas de tiret ni d'espace**).
- **`.gitlab-ci.yml`** — la pipeline fournie, placée à la racine.

> Règle d'or : toute librairie `import`ée dans le code doit avoir une ligne
> correspondante dans `requirements.txt`. Sinon le build échoue
> (`ModuleNotFoundError`) et la librairie n'est pas scannée.

---

## Partie B — Utilisation quotidienne (personne non technique)

Une fois la configuration faite, le dépôt de code se résume à ceci :

1. Modifier / ajouter le code Python.
2. Déposer (commit + push) sur **la branche du code** (celle définie par `BRANCHE_CODE`).
3. Attendre : la pipeline démarre seule.

**Suivre le résultat :** dans GitLab, menu **Build → Pipelines**.

- ✅ **Pastille verte** → package publié dans Artifactory, aucun problème détecté.
- ❌ **Pastille rouge** → un problème est survenu (voir ci-dessous).

**Aucune action de versioning n'est requise.** Le numéro de version est attribué
automatiquement (`1.0.1`, `1.0.2`, `1.0.3`… il s'incrémente à chaque dépôt).

**Pour ajouter une nouvelle librairie au code :** ajouter la ligne correspondante
dans `requirements.txt` (ex. `pandas==2.2.2`) **avant** de déposer. C'est la seule
manipulation supplémentaire à connaître.

---

## Sur quelle branche s'exécute la pipeline ?

La pipeline est verrouillée sur **une seule branche** : celle indiquée par
`BRANCHE_CODE` en haut du `.gitlab-ci.yml`. Aucune branche dédiée « CI/CD »
n'est nécessaire — le fichier vit à la racine du dépôt, sur cette branche.

C'est le bloc `workflow:` du fichier qui impose ce verrou :

```yaml
workflow:
  rules:
    - if: '$CI_COMMIT_BRANCH == $BRANCHE_CODE'
```

**Conséquences :**

- Un dépôt sur la branche du code → la pipeline complète s'exécute (audit → build → scan).
- Un dépôt sur **toute autre branche** → **aucune** pipeline ne démarre. On peut
  donc travailler librement sur d'autres branches sans rien publier ni scanner.

Pour changer de branche cible, il suffit de modifier la valeur de `BRANCHE_CODE`.

---

## Que se passe-t-il si une vulnérabilité est trouvée ?

La pipeline s'arrête en **échec** (pastille rouge) et les logs indiquent le
package concerné et la gravité. Le package **n'est pas** considéré comme validé.

Deux cas :

- **Vulnérabilité dans une dépendance** (détectée par `audit` ou `build_scan`) :
  il faut mettre à jour la bibliothèque en cause vers une version corrigée
  (dans `requirements.txt` / `pyproject.toml`), puis redéposer.
- **Faux positif ou risque accepté** : un administrateur peut créer une
  **exception** (ignore rule) dans Xray. À réserver aux cas justifiés.

---

## Les anciennes versions sont-elles conservées ?

**Oui, automatiquement.** Artifactory accumule toutes les versions publiées ;
une nouvelle version ne remplace jamais l'ancienne. La version `1.0.5` en
production reste disponible pendant que `1.0.6` est publiée. Les utilisateurs du
package choisissent la version voulue (ex. `mon-package==1.0.5`). Rien n'est
supprimé sauf mise en place explicite d'une politique de rétention.

---

## Dépannage rapide

| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| Échec dès `.setup_jfrog` | `JF_URL` / `JF_ACCESS_TOKEN` absents ou erronés | Vérifier les variables GitLab (Partie A.2) |
| `no config file was found` | `jf pip-config` non exécuté avant `jf twine` | Déjà présent dans le fichier — vérifier qu'il n'a pas été retiré |
| `409 Conflict` à l'upload | Version déjà existante | Ne devrait pas arriver (version auto) ; vérifier que `sed` a bien modifié `pyproject.toml` |
| `build_scan` ne bloque jamais | Watch/policy Xray non configurée | Créer une watch sur `pypi-local` (Partie A.3) |
| Aucune pipeline ne démarre | Dépôt effectué sur une branche ≠ `BRANCHE_CODE` | Déposer sur la branche du code, ou corriger `BRANCHE_CODE` |

---

## Récapitulatif des fichiers

À placer à la racine de la branche du code :

- **`.gitlab-ci.yml`** — la pipeline CI/CD.
- **`pyproject.toml`** — définition du package (renseigner `name` une fois).
- **`requirements.txt`** — liste des librairies tierces à maintenir.
- **`src/mon_package/__init__.py`** — code Python (à remplacer par le vôtre).

Fourni à part, à conserver hors du dépôt si souhaité :

- **`GUIDE-PIPELINE-XRAY.md`** — ce guide.
