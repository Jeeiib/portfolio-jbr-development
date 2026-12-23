# Sécurité : modèle de menace

Dépôt public : ce document ne décrit aucune faiblesse. Un problème trouvé se signale à JB en privé, jamais dans une issue,
une PR ou un fichier du dépôt.

## Ce qu'on protège

- Les coordonnées et fichiers envoyés par les visiteurs (contact, brief).
- La réputation du domaine et de l'adresse d'envoi.
- Les secrets : clé d'envoi de mail, jeton de stockage.
- L'intégrité du site publié et son référencement.

## Qui peut attaquer

Des robots de spam et d'abus sur les formulaires, des envois de fichiers hostiles, une dépendance compromise, une
contribution malveillante sur le dépôt.

## Frontières de confiance

- Navigateur vers routes `src/app/api` : toute entrée est validée côté serveur.
- Serveur vers services externes (envoi de mail, stockage de fichiers) : secrets en variables d'environnement seulement.
- GitHub vers la mise en ligne : la CI autorise la publication des articles ; les majeures et les dépendances sensibles
  attendent une relecture.
- En-têtes de sécurité et CSP : `next.config.ts`.

## Règles

- Aucun secret, donnée de visiteur, nom de client non public ni prix non publié dans le dépôt.
- Échapper toute saisie placée dans un mail ; ne rien assouplir sur la validation, l'origine ou la limitation de débit.
- Ne pas envoyer de mail réel pendant un essai.

## Exige l'accord de JB

Fusion sur `main` hors articles de la routine, secret ou variable d'environnement, DNS, mise en ligne manuelle, envoi de mail,
assouplissement d'un en-tête ou d'une validation.

## À confirmer par JB

- Combien de temps les briefs et fichiers reçus doivent-ils être conservés ?
