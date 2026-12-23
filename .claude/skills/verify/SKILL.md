---
name: verify
description: Lancer et prouver qu'un changement marche sur le portfolio (installation, typage, lint, tests, build, parcours local). À utiliser avant de déclarer une tâche finie, avant de pousser ou pour relire un article.
---

# Vérifier un changement

Node 24 (comme la CI), pnpm 10.33.0. Aucun secret pour les contrôles, le build et les pages. Tout marche sous Linux dans le
cloud ; aucun Mac n'est nécessaire.

## Installer

```bash
pnpm install --frozen-lockfile     # pnpm, pas npm, malgré le README
```

## Choisir selon ce qui a changé

| Changement | À lancer |
| --- | --- |
| Documentation seule | rien |
| Article `content/conseils` | `pnpm test && pnpm build`, puis lire la page |
| Textes `src/messages` | contrôles et build ; vérifier FR et EN |
| Code | contrôles, build, parcours local |
| Route, redirection, i18n, en-têtes | parcours local au `curl`, codes compris |

## Contrôles

```bash
pnpm exec tsc --noEmit
pnpm lint
pnpm test
pnpm build
```

C'est exactement le job de `.github/workflows/ci.yml`.

## Lancer et contrôler

```bash
pnpm dev            # http://localhost:3000
pnpm build && pnpm start
```

| Adresse | Attendu |
| --- | --- |
| `/`, `/en`, `/services`, `/tarifs`, `/brief`, `/a-propos`, `/conseils` | 200 |
| `/fr`, `/fr/tarifs` | 308 vers l'adresse sans préfixe |
| `/en/conseils` | 308 vers `/conseils` |
| `/sitemap.xml`, `/robots.txt` | 200 |
| `/conseils/exemple-brouillon` (build de production) | 404 |
| `/docs` | 404 |

Contrôler les codes avec `curl -s -o /dev/null -w '%{http_code} %{redirect_url}'`, et le JSON-LD dans le HTML servi.

Pour un changement visible : thèmes sombre et clair, 390 px et grand écran, clavier, mouvement réduit.

## Cas limites propres au projet

- Le français n'a jamais de préfixe `/fr`, y compris dans les liens des articles. Ne pas passer `locale` au `Link` sans
  vouloir changer de langue.
- `/conseils` n'existe qu'en français.
- Un article : frontmatter complet, au moins 800 mots, 4 titres H2, liens vers `/tarifs` et `/brief`, aucun montant hors de la
  liste du dépôt, ni tiret long ni emoji. Ne jamais modifier le test de conformité pour le faire passer.
- Formulaire de brief : étapes, envoi de fichiers (type, taille), résumé. L'API ne répond qu'aux origines autorisées.

## Ce qui ne se vérifie pas ici

- Envoi réel du contact et du brief (`RESEND_API_KEY`) et stockage de fichiers (`BLOB_READ_WRITE_TOKEN`) : sans secret, ces
  envois échouent. Ne pas lire ni copier de fichier `.env`.
- Indexation, Search Console, mesure d'audience : sur le site en ligne seulement.

## Pièges

- Sous Windows, un test de `structured-data.test.ts` échoue à cause des séparateurs de chemin ; il passe sous Linux.
- JSON-LD en balise `<script>` native, jamais `next/script`.
- Une marge ou un remplissage en raccourci dans une classe hors `@layer` écrase les utilitaires Tailwind.
- `getLocale()` dans un layout racine rend toutes les routes dynamiques : la racine est `src/app/[locale]/layout.tsx`.
