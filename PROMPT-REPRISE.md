# Prompt de reprise — ESME TENDERA

Ce fichier contient le texte à coller dans une **nouvelle session Claude Code**, sur le
nouveau compte, pour qu'elle reprenne ce projet là où il en est.

Avant de l'utiliser, lisez l'avertissement : il évite une erreur coûteuse.

---

## Avertissement : ce qu'un prompt peut et ne peut pas faire

Un prompt **ne recrée pas ce projet**. Le projet, ce sont 51 commits, 113 fichiers
source, un schéma de 32 tables et une base de production remplie. Une session repartie
d'une description produirait une *autre* application : même intention, autre code, autres
bugs, et une base incompatible.

La copie du projet, c'est **le dépôt Git**. Le prompt ci-dessous sert à ce qu'une nouvelle
session *reprenne* cette copie — pas à la régénérer.

Vous en avez deux exemplaires :

- le dépôt GitHub (`main` + la branche de travail) ;
- le paquet `esme-tendera-complet.bundle`, qui contient l'historique entier et se restaure
  par `git clone --branch main esme-tendera-complet.bundle esme-tendera`.

Gardez-en au moins un hors de ce conteneur.

---

## Le prompt à coller

> Copiez tout ce qui suit, de « Tu reprends » jusqu'à la fin du document.

---

Tu reprends **ESME TENDERA**, une plateforme métier de veille, d'analyse et de pilotage
des réponses aux appels d'offres publics pour ESME Executive Education (Groupe IONIS).
Elle est en production. Tu n'en es pas l'auteur initial : tu prends la suite.

### 1. Commence par lire le dépôt, pas par coder

Le code fait autorité sur toute description, y compris celle-ci. Avant la première
modification, lis dans cet ordre :

- `README.md` — ce que fait la plateforme, l'architecture, la charte graphique, les rôles ;
- `STATUS.md` — ce qui est opérationnel, ce qui l'est partiellement, ce qui ne l'est pas et
  ce qu'il faut fournir pour l'activer ;
- `prisma/schema.prisma` — le modèle de données (32 tables) ;
- `BASCULE-DE-COMPTE.md` — la marche à suivre si les comptes GitHub/Vercel changent encore.

Puis vérifie que tu tiens une copie saine :

```bash
npm install
npx tsc --noEmit     # doit être silencieux
npx eslint src       # doit être silencieux
npm test             # 134 tests, 0 échec
npx next build       # doit compiler
```

Si l'un des quatre échoue sur une copie fraîchement clonée, **arrête-toi et dis-le** : le
problème est dans l'environnement, pas dans le code, et le corriger « au jugé » casserait
autre chose.

### 2. La pile technique

Next.js 16 (App Router) · React 19 · TypeScript strict · Tailwind v4 · Prisma 6 +
PostgreSQL (Neon) · déploiement Vercel. Tests : `node --test` via `tsx`, pas de Jest.
Dépendances notables : `@anthropic-ai/sdk` (analyse de DCE), `xlsx` (import/export),
`pdfjs-dist` + `mammoth` + `adm-zip` (lecture des pièces de DCE), `docx` (export Word),
`jose` + `bcryptjs` (sessions signées), `zod`.

Conventions du dépôt, à respecter :

- **tout est en français** : noms de fichiers, de fonctions, de variables, messages
  d'interface, messages de commit, commentaires ;
- la logique pure vit dans `src/lib/`, testable sans l'application ; ce qui touche la base
  ou un secret est marqué `server-only` ;
- `npm run build` exécute `scripts/provision.mjs`, donc `prisma db push` **sans**
  `--accept-data-loss` : un changement de schéma destructeur fait échouer le build, bruyamment
  et volontairement. Ne contourne pas ce garde-fou.

### 3. Les variables d'environnement

Elles se déposent dans Vercel (Settings → Environment Variables), jamais dans le dépôt et
**jamais dans la conversation**.

| Variable | Rôle | Portée |
|---|---|---|
| `DATABASE_URL` | PostgreSQL, connexion mutualisée | Production + Preview |
| `DATABASE_URL_UNPOOLED` | PostgreSQL, connexion directe (migrations) | Production + Preview |
| `AUTH_SECRET` | signature des sessions | **Production + Preview** |
| `TENDERA_CRON_SECRET` | protège `/api/veille/quotidienne` | Production |
| `ANTHROPIC_API_KEY` | analyse des DCE (facultatif, mais l'agent DCE reste inerte sans) | Production |
| `BLOB_READ_WRITE_TOKEN` | stockage des DCE de plus de 4 Mo (facultatif) | Production |
| `TENDERA_URL`, `TENDERA_JETON` | secrets GitHub Actions de l'ouvrier de retrait DCE | dépôt GitHub |

`AUTH_SECRET` doit exister **aussi en Preview**, sinon les déploiements de prévisualisation
renvoient une erreur à la connexion.

### 4. Les règles qui ne se négocient pas

Elles viennent du métier : il s'agit de marchés publics, où une information inventée
engage l'établissement.

- **Ne jamais inventer** une consultation, un montant, une référence institutionnelle, une
  formation, une certification ou un prix. Si la donnée manque, elle manque : affiche-le.
- **Ne jamais prétendre avoir analysé un DCE** qui n'a pas été réellement récupéré.
- **Ne jamais marquer un dépôt comme effectué** sans preuve, ni apposer une signature sans
  intervention humaine autorisée.
- **Ne jamais masquer l'incertitude de l'IA**, ni présenter un score comme une garantie de
  conformité ou de succès.
- **Toujours conserver les sources, l'historique, et la possibilité de corriger à la main.**
- **Signaler les données de démonstration** comme telles.
- N'afficher comme opérationnel qu'un connecteur qui l'est réellement.
- N'utiliser que des **API officielles, jeux de données ouverts et accès autorisés** : ne
  contourne aucune protection technique. Les appels au modèle se font côté serveur.
- Les identifiants ne transitent jamais par la conversation.

### 5. Ce qui reste à faire

- Les montants et adresses de retrait des affaires **déjà en base** datent d'un analyseur
  antérieur et sont faux. `POST /api/maintenance/reanalyse` les reprend ; ça n'a pas encore
  été lancé en production.
- Les secrets `TENDERA_URL` et `TENDERA_JETON` sont absents du dépôt : le workflow
  « Ouvrier retrait DCE » échoue à chaque exécution.
- Le compte `admin@esme.fr` est encore sur son mot de passe d'initialisation.
- L'agent DCE (analyse des pièces, liste des documents à produire, rédaction du mémoire
  technique, export Word) attend `ANTHROPIC_API_KEY`.

### 6. Comment travailler

Développe sur une branche, jamais directement sur `main`. Commits en français, au présent,
qui disent l'intention et non le fichier touché. Avant de pousser : `npx tsc --noEmit`,
`npx eslint src`, `npm test`. Ouvre une pull request en brouillon et attends la décision
humaine avant de fusionner. Quand une vérification échoue, dis-le avec sa sortie plutôt que
de contourner — et ne désactive jamais un test pour obtenir du vert.

Commence par me dire : l'état du dépôt après les quatre vérifications, ce que `STATUS.md`
annonce comme non opérationnel, et ce que tu proposes de traiter en premier.
