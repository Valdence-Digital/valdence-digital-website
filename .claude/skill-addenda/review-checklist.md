# Addendum Valdence Digital — review-checklist

Complète le skill global `review-checklist` (dépôt `valdence-claude-skills`) : ce fichier nomme les chemins, les helpers et les règles du projet, et l'emporte sur le texte global partout où les deux diffèrent.

**JSDoc** : le projet n'en utilise pas, et le code neuf n'en ajoute pas (exception au skill global, décision du propriétaire du 2026-12-13). Les exemples du skill global se lisent sans leurs blocs JSDoc.

**Commentaires** : en français (décision du propriétaire du 2026-12-13), comme le site ; le code neuf s'y tient, les commentaires anglais existants ne sont pas réécrits au passage.

## Ce qui ne s'applique pas

- **Table de routes** : il n'y en a pas, les chemins s'écrivent tels quels (`/mentions-legales`, ancres `#services`…). Ne pas réclamer d'en créer une.
- **Session et rôles** : pas d'authentification ; une Server Action ne vérifie aucune session.
- **Traductions** : site en français seul ; les messages Zod sont des phrases, pas des clés.
- **`server-only`** : non installé ; aucun helper serveur ne l'importe aujourd'hui.

## Contrôles propres au projet

- [ ] `'use server'` seulement sous `src/app/actions/` (seul fichier : `contact.ts`)
- [ ] Un formulaire public porte le champ caché `website` ; l'action renvoie `{ success: true }` sans rien faire s'il est rempli, **avant** `safeParse`
- [ ] L'action reparse avec le schéma de `src/lib/<domaine>-validation.ts`, même si le client l'a fait
- [ ] Toute valeur du visiteur insérée dans un e-mail HTML passe par `esc` (`src/app/actions/contact.ts`)
- [ ] Secrets côté serveur seulement : `SMTP_*`, `GOOGLE_PLACES_API_KEY`, `GOOGLE_PLACE_ID` ; seule `NEXT_PUBLIC_SITE_URL` est publique
- [ ] Une ressource externe nouvelle (script, iframe, police, `fetch` navigateur, image distante) est ajoutée à la CSP et, pour une image, à `images.remotePatterns` de `next.config.ts`
- [ ] Les pages restent statiques : ni `headers()`, ni `cookies()`, ni `searchParams` (les avis sont en ISR, `revalidate: 86400`)
- [ ] Une page : titre complet `'<Titre> - Valdence Digital'` (pas de `title.template`) ; indexable → `description`, `alternates.canonical` propre (sinon elle hérite de celui de l'accueil) et entrée dans `public/sitemap.xml` ; sinon `robots: { index: false, follow: false }`
- [ ] Une section : dans `src/app/page.tsx`, `id` posé, `navLinks` de `Navbar.tsx` et ordre des sections du `CLAUDE.md` à jour
- [ ] Couleurs et polices depuis `src/app/globals.css` (`@theme inline`), pas depuis `tailwind.config.ts`, qui n'est pas chargé
- [ ] Aucun tiret demi-cadratin ni cadratin, dans aucun fichier
- [ ] Style : pas de point-virgule, apostrophes simples en TypeScript, guillemets doubles pour les attributs JSX ; pas de `clsx` (non installé)

## Gardes et commandes

- `__tests__/no-long-dashes.test.ts` : parcourt tous les fichiers texte du dépôt (hors `.git`, `.next`, `.claude`, `.gstack`, `.superpowers`, `node_modules`, `out`, `build`, `coverage`).
- `__tests__/structured-data.test.ts` : chaque service de `src/data/services.ts` a son nœud `Service` dans le JSON-LD.
- `__tests__/contact-validation.test.ts`, `__tests__/google-places.test.ts` : schéma de contact et mapping des avis.
- Pas de test de composant : Vitest en environnement `node`, `__tests__/**/*.test.ts` seulement.

```bash
pnpm lint
pnpm exec tsc --noEmit   # pas de script typecheck
pnpm test
```
