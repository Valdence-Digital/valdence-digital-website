# Addendum Valdence Digital — new-page

Complète le skill global `new-page` (dépôt `valdence-claude-skills`) : ce fichier nomme les chemins, les helpers et les règles du projet, et l'emporte sur le texte global partout où les deux diffèrent.

**JSDoc** : le projet n'en utilise pas, et le code neuf n'en ajoute pas (exception au skill global, décision du propriétaire du 2026-12-13). Les exemples du skill global se lisent sans leurs blocs JSDoc.

**Commentaires** : en français (décision du propriétaire du 2026-12-13), comme le site ; le code neuf s'y tient, les commentaires anglais existants ne sont pas réécrits au passage.

## Une page ou une section ?

Le site est une page unique : `src/app/page.tsx` compose les sections dans l'ordre `Navbar → Hero → Services → WhyUs → Portfolio → About → Reviews → Contact → Footer`. Une demande de « nouvelle partie du site » est le plus souvent une **section** de cette page, pas une route : suivre alors `new-component` (dossier `src/components/sections/`) et son addendum.

Les seules autres routes sont `src/app/mentions-legales/page.tsx`, `src/app/politique-de-confidentialite/page.tsx` et `src/app/not-found.tsx`.

## Ce que le projet n'a pas

- **Aucune table de routes** : les chemins s'écrivent tels quels (`<a href="/mentions-legales">` dans `src/components/sections/Footer.tsx`). N'en créer aucune ; un lien vers la nouvelle page s'ajoute à la main là où il doit paraître (la `nav` « Liens légaux » du Footer pour une page légale).
- **Aucune zone protégée** : pas d'authentification, pas de `proxy.ts` ni de `middleware.ts`, pas de groupe de routes. Une page protégée serait un nouveau chantier : demander au propriétaire.
- **Aucune traduction** : site en français seul (`<html lang="fr">` dans `src/app/layout.tsx`), le texte s'écrit dans le composant ; l'étape « Translations » du skill global ne s'applique pas.
- **Aucune route de détail** (`[id]`) et un seul `not-found.tsx`, à la racine.

## Écrire la page

- Le layout racine ne rend que `{children}` : chaque page rend elle-même `<main>`, puis `<Navbar />`, son contenu dans `SectionWrapper` (`src/components/ui/SectionWrapper.tsx`), puis `<Footer />` (modèle : `src/app/mentions-legales/page.tsx`). Hors de l'accueil, `Navbar` préfixe ses ancres par `/` (`usePathname`), ses liens mènent donc à `/#services`, etc.
- Export statique `metadata` (une seule langue). Le layout racine n'a **pas** de `title.template` : la page écrit son titre complet, `'<Titre> - Valdence Digital'`, avec un trait d'union simple. Jamais de tiret demi-cadratin ni cadratin, dans aucun fichier : `__tests__/no-long-dashes.test.ts` échoue.
- Le layout racine pose `metadataBase` (depuis `NEXT_PUBLIC_SITE_URL`) et `alternates.canonical: 'https://digital.valdence.com'`, hérité par toute page qui ne le redéfinit pas. Une page indexable déclare donc sa `description` et `alternates: { canonical: '/le-chemin' }`. Une page qui ne doit pas être indexée (légale, 404) pose `robots: { index: false, follow: false }`.
- Le plan du site est statique : `public/sitemap.xml` (seul l'accueil y figure). Une page indexable s'y ajoute à la main. Le JSON-LD (`src/lib/structured-data.ts`) ne décrit que l'accueil.
- La page reste statique : ne lire ni `headers()`, ni `cookies()`, ni `searchParams`. Les avis Google sont en ISR (`revalidate: 86400`, `src/lib/google-places.ts`) et la CSP de `next.config.ts` est sans nonce pour cette raison.
- Une ressource externe (iframe, script, police, appel réseau depuis le navigateur) exige d'étendre la CSP de `next.config.ts`.

## Un formulaire sur la page

- La Server Action va dans `src/app/actions/` (seul exemple : `src/app/actions/contact.ts`), pas dans `src/lib/actions/`. Pas de session à vérifier.
- Le honeypot n'est pas un composant : un champ caché `website` écrit dans le formulaire (voir `src/components/sections/Contact.tsx`), et l'action renvoie `{ success: true }` sans rien faire s'il est rempli, avant toute validation.
- Le schéma Zod suit l'addendum `new-validation` ; l'état renvoyé est un type exporté du fichier de l'action (`ContactFormState`).

## Vérifier

Depuis la racine du dépôt (pas de dossier `frontend/`), sans script `typecheck` :

```bash
pnpm lint
pnpm exec tsc --noEmit
pnpm test
```

Puis ouvrir la page avec `pnpm dev` (pas de thème sombre à vérifier).
