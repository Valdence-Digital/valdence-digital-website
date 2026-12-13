# Addendum Valdence Digital — frontend-dev

Complète l'agent global `frontend-dev` (dépôt `valdence-claude-skills`) : ce fichier nomme les chemins, les helpers et les règles du projet, et l'emporte sur le texte global partout où les deux diffèrent.

**JSDoc** : le projet n'en utilise pas, et le code neuf n'en ajoute pas (exception au skill global, décision du propriétaire du 2026-12-13). Les exemples du skill global se lisent sans leurs blocs JSDoc.

**Commentaires** : en français (décision du propriétaire du 2026-12-13), comme le site ; le code neuf s'y tient, les commentaires anglais existants ne sont pas réécrits au passage.

## Le projet

Site vitrine d'une seule page, en français, à la racine du dépôt (pas de dossier `frontend/`) : Next.js 16 (App Router, `output: 'standalone'`), React 19, TypeScript strict, Tailwind 4, Zod 4, `nodemailer`, Vitest, pnpm. Alias `@/` vers `src/`.

Ce que le projet **n'a pas**, et que l'agent ne doit pas inventer : table de routes, traductions, authentification et session, base de données, back end séparé, `clsx`, Radix ou autre bibliothèque d'overlay, Testing Library, thème sombre, `DESIGN.md`. Ajouter l'une de ces dépendances se demande au propriétaire.

## Les chemins

- `src/app/page.tsx` : la page unique, qui compose les sections ; `src/app/mentions-legales/`, `src/app/politique-de-confidentialite/`, `src/app/not-found.tsx` : les autres routes.
- `src/components/sections/` : les sections ; `src/components/ui/` : les primitives (`Button`, `SectionWrapper`…).
- `src/app/actions/` : les Server Actions (`contact.ts`).
- `src/lib/` : schémas Zod (`contact-validation.ts`), avis Google (`google-places.ts`, ISR 24 h), JSON-LD (`structured-data.ts`).
- `src/data/` : les contenus statiques (`services.ts`, `reviews.ts`, `social.ts`, `audit.ts`).
- `src/app/globals.css` (`@theme inline`) : les jetons Tailwind ; `tailwind.config.ts` n'est pas chargé.
- `next.config.ts` : CSP et en-têtes de sécurité ; toute ressource externe nouvelle s'y déclare.

Les skills `new-page`, `new-component`, `new-validation` et `email-template` ont chacun leur addendum dans ce dossier. `new-chart` et `db-schema` ne s'appliquent pas (ni Recharts, ni Prisma).

## Server Actions

Le modèle global s'adapte ainsi : pas de vérification de session (pas d'authentification) ; le honeypot `website` d'abord (`{ success: true }` silencieux s'il est rempli), puis `safeParse`, puis le travail. L'état est un type exporté du fichier de l'action (`ContactFormState = { success?: boolean; error?: string }`) et l'erreur une phrase française, pas une clé.

## Règles d'écriture

- Pas de point-virgule, apostrophes simples en TypeScript, guillemets doubles pour les attributs JSX ; classes conditionnelles en gabarit de chaîne.
- Texte visible en français, écrit dans le composant ou dans `src/data/`. Aucun tiret demi-cadratin ni cadratin, dans aucun fichier (`__tests__/no-long-dashes.test.ts`) : un trait d'union simple.
- Les pages restent statiques : ni `headers()`, ni `cookies()`, ni `searchParams`.
- `Button.tsx` n'a ni `focus-visible` ni `cursor-pointer` : ne pas le prendre pour modèle d'accessibilité.

## Tests et vérifications

Vitest en environnement `node`, `__tests__/**/*.test.ts` seulement, API importées depuis `vitest` : une logique à tester se sort en fonction pure sous `src/lib/`. Depuis la racine :

```bash
pnpm lint
pnpm exec tsc --noEmit
pnpm test
```
