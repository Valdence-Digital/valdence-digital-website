# Addendum Valdence Digital — new-component

Complète le skill global `new-component` (dépôt `valdence-claude-skills`) : ce fichier nomme les chemins, les helpers et les règles du projet, et l'emporte sur le texte global partout où les deux diffèrent.

**JSDoc** : le projet n'en utilise pas, et le code neuf n'en ajoute pas (exception au skill global, décision du propriétaire du 2026-12-13). Les exemples du skill global se lisent sans leurs blocs JSDoc.

**Commentaires** : en français (décision du propriétaire du 2026-12-13), comme le site ; le code neuf s'y tient, les commentaires anglais existants ne sont pas réécrits au passage.

## Où il va

- `src/components/sections/` : les sections pleine largeur de la page unique (`Hero.tsx`, `Services.tsx`…). Serveur par défaut ; seuls `Navbar` et `Contact` sont `'use client'`.
- `src/components/ui/` : les primitives partagées (`Button`, `SectionWrapper`, `BackToTop`, `ReviewCard`, `SocialLinks`, `ExpandableText`, `LogoDark` / `LogoLight`, `IconCSharp` / `IconOpenAI`).
- Fichiers en PascalCase (`ReviewCard.tsx`). Pas de dossier `components/` colocalisé sous `src/app/`.
- Les contenus (listes de services, avis de secours, liens sociaux, audit offert) vivent dans `src/data/` (`services.ts`, `reviews.ts`, `social.ts`, `audit.ts`), pas dans le composant.

## Une nouvelle section

- Elle s'enveloppe dans `SectionWrapper` avec un `id` (padding `py-12 md:py-20 px-4 md:px-8`, conteneur `max-w-6xl mx-auto`).
- Elle s'insère à sa place dans `src/app/page.tsx` ; si elle doit figurer dans le menu, son ancre s'ajoute au tableau `navLinks` de `src/components/sections/Navbar.tsx`. Mettre à jour l'ordre des sections et la liste des `id` du `CLAUDE.md`.
- Un service ajouté à `src/data/services.ts` passe aussi dans le JSON-LD : `__tests__/structured-data.test.ts` le vérifie.

## Écarts au skill global

- **Pas de `clsx`** (non installé) : les classes conditionnelles s'écrivent en gabarit de chaîne (`Button.tsx`, `Navbar.tsx`). Ne pas ajouter la dépendance sans demander.
- **Pas de bibliothèque d'overlay** (pas de Radix) : le menu mobile de `Navbar` est un `div` conditionnel. Une modale ou un tiroir neuf : demander avant d'ajouter une dépendance.
- **Pas de traductions** : texte français écrit dans le composant. Pas de tiret demi-cadratin ni cadratin (`__tests__/no-long-dashes.test.ts`) ; le code écrit `&apos;` dans le texte JSX.
- **Pas de thème sombre** et pas de `DESIGN.md`.
- Props : `type XProps = { … }` (la plupart) ou `interface` (`SocialLinks`), toujours dans le fichier du composant.
- Style du code : pas de point-virgule, apostrophes simples en TypeScript, guillemets doubles pour les attributs JSX.

## Jetons de design

Tailwind 4 : les jetons sont dans `src/app/globals.css` (`@theme inline`) : couleurs `background`, `foreground`, `muted`, `teal`, `teal-dark`, polices `font-sora` (titres) et `font-dm-sans` (texte), chargées par `next/font/google` dans `src/app/layout.tsx`. `tailwind.config.ts` n'est pas chargé (aucun `@config` dans `globals.css`) et son `background` (`#f5f7f6`) diffère du vrai (`--background: #eaeceb`) : lire `globals.css`. Motifs récurrents : `rounded-sm`, `bg-teal text-white hover:bg-teal/90`.

## Icônes et images

- Icônes : `lucide-react`. Logos de marques : `simple-icons` (chaque icône exporte `{ path, hex }`, rendue en SVG inline, voir `About.tsx`, `SocialLinks.tsx`). Une icône absente des deux : un composant `src/components/ui/Icon<Nom>.tsx`.
- Images : `next/image`, fichiers locaux en `.webp` sous `public/` ; seul domaine distant autorisé : `lh3.googleusercontent.com` (`next.config.ts`). Toute autre ressource externe exige d'étendre la CSP de `next.config.ts`.

## Accessibilité : ne pas copier l'existant

`src/components/ui/Button.tsx` n'a ni anneau `focus-visible`, ni `cursor-pointer`, et le bouton d'envoi de `Contact.tsx` utilise `disabled`. Les règles du skill global s'appliquent au nouveau code ; ces écarts ne sont pas un modèle.

## Tests

Vitest tourne en environnement `node` et ne lit que `__tests__/**/*.test.ts` (`vitest.config.mts`) : ni jsdom, ni Testing Library, ni test `.tsx`. La logique d'un composant qui mérite un test se sort en fonction pure sous `src/lib/`, testée dans `__tests__/`. Un vrai test de composant demande d'abord de l'outillage : demander.

## Vérifier

```bash
pnpm lint
pnpm exec tsc --noEmit
pnpm test
```
