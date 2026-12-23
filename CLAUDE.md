# Portfolio JBR Development

Site vitrine d'un développeur indépendant : Next.js (App Router), Tailwind v4, next-intl (FR et EN), articles MDX, Vercel.
**Dépôt public.**

## Commandes

```bash
pnpm install --frozen-lockfile
pnpm dev                                  # http://localhost:3000
pnpm exec tsc --noEmit && pnpm lint && pnpm test && pnpm build
```

## Où lire

- Avant de déclarer une tâche finie : `.claude/skills/verify/SKILL.md`.
- Avant de concevoir : `docs/PRODUCT.md`, `docs/DESIGN.md`, `docs/SECURITY.md`.
- Articles : `docs/superpowers/content-engine/`.

## Pièges

- `main` est le site en ligne : travailler sur une branche.
- Français sans préfixe `/fr` ; anglais sous `/en`.
- JSON-LD en `<script>` native. Prix et coordonnées dans `src/data/siteConfig.ts`.
- Aucune faiblesse de sécurité écrite dans le dépôt, une issue ou une PR.

## Préférences

- Français avec accents, dans les textes, les commits et les PR.
- Commits sans aucune mention de Claude ni `Co-Authored-By`.
- PR rédigées à la première personne.
- Pas d'emojis dans le code ni dans l'interface.
