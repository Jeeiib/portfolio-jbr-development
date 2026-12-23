# Produit

## Pour qui

Les TPE et PME, d'abord autour de Lille, qui cherchent un développeur indépendant. Le visiteur n'est pas technicien.

## Problème

Comprendre ce que coûte et apporte un site ou une application, faire confiance, et prendre contact sans effort.

## Ce que fait le site

- Présente les services, les tarifs, des réalisations et le parcours, en français et en anglais.
- Formulaire de contact et questionnaire de brief (avec pièces jointes et PDF récapitulatif).
- Articles de conseil en français (`/conseils`), rédigés par une routine hebdomadaire et contrôlés par des tests.
- Référencement local : pages de service, données structurées, plan du site.

Détails : `docs/superpowers/specs/2026-07-27-portfolio-redesign-seo-design.md` et `docs/superpowers/content-engine/`.

## Ce qu'il refuse

- Le jargon et le décor « développeur » qui parle mal à la cible.
- Les chiffres, références ou avis inventés ; les avis auto-déclarés dans les données structurées.
- L'achat de liens et les promesses de référencement invérifiables.
- Citer un client au-delà de ce qui est déjà public sur le site.

## Principes de décision

1. Clair pour un commerçant ou un artisan avant d'être impressionnant.
2. Honnête, y compris quand la bonne réponse n'est pas d'acheter une prestation.
3. Une seule source pour les prix et coordonnées (`src/data/siteConfig.ts`).
4. Ne pas perdre le référencement acquis : toute adresse changée reçoit une redirection permanente.
5. Vérifier un constat d'audit externe sur le HTML servi avant d'agir.

## À confirmer par JB

- La publication automatique d'un article sans relecture reste-t-elle voulue ?
- Toutes les offres affichées sont-elles encore proposées ?
