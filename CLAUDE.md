# mBot Challenge

> Contexte à lire si besoin (pas plus) : `../_claude/prof-techno.md`, `../_claude/regles-code.md`, `../_claude/verification.md` (avant de finir). Le README est un long historique : n'en lire que la section utile.

Outil du projet de 3e : les écuries (3-4 élèves) préparent le tournoi mBot ; le prof suit et note, puis anime le tournoi.

- Dépôt : Anlito/mbot-challenge ; en ligne : https://anlito.github.io/mbot-challenge/
- Site statique dans `site/` : `index.html` (élèves), `prof.html`, `regie.html` et `regie-light.html` (jour J), `ecran.html` (écran projeté), `fiches.html`, `presentation.html`.
- Réglages modifiables par le prof : `site/donnees/` (tournoi, malus, points, critères). Code professeur : le même que Labo Blocs.
- Plan et décisions : `docs/PLAN.md` ; recette : `docs/RECETTE.md` ; mode d'emploi prof : `LISEZ-MOI.md`.

## Commandes
`npm test` (node:test, télécharge d'abord les dépendances), `npm start` (serveur local), `npm run exemples` (écuries fictives), `npm run archive` (ZIP `dist/`).
