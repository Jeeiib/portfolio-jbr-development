# Interface

## Couleurs

Jetons dans `src/app/globals.css`. Les couleurs sont à conserver lors d'une refonte.

| Jeton | Sombre (défaut) | Clair |
| --- | --- | --- |
| `--background` | `#1a1a1a` | `#ffffff` |
| `--background-secondary` / `--background-card` | `#232323` / `#2a2a2a` | `#f8f9fa` / `#ffffff` |
| `--foreground` | `#f5f5f5` | `#1a1a1a` |
| `--accent` | `#34d399` | `#047857` |

Toujours passer par les jetons (`bg-background`, `text-accent`), jamais une couleur en dur. Exception : les gabarits de mail
dans `src/app/api`, qui reprennent la palette sombre.

## Typographie

Space Grotesk pour les textes et les titres, JetBrains Mono pour les annotations. Pas de police supplémentaire sans raison.

## Composants

- `src/components/sections` (page d'accueil), `ui` (navigation, formulaire, thème, langue), `brief` (questionnaire),
  `conseils`, `tarifs`, `hero`, `about`, `landing`.
- Tailwind v4, animations GSAP (`Reveal`, `ChantierScene`), icônes `react-icons`, jamais d'emoji comme icône.
- Thème par `data-theme`, posé avant le rendu par `public/scripts/theme-init.js`.

## Ton et langue

Première personne du singulier (je), vouvoiement du visiteur, direct, sans jargon. Pas de tirets longs dans les articles. Textes d'interface dans
`src/messages/fr.json` et `en.json`, à tenir ensemble.

## Accessibilité

- Contraste AA, vérifié à la main sur les deux thèmes.
- `:focus-visible` défini.
- `prefers-reduced-motion` respecté en CSS et dans les animations : toute nouvelle animation doit le faire.

## À confirmer par JB

- Les mails de confirmation contiennent un emoji alors que le site n'en veut pas : à retirer ?
