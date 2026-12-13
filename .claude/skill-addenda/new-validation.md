# Addendum Valdence Digital — new-validation

Complète le skill global `new-validation` (dépôt `valdence-claude-skills`) : ce fichier nomme les chemins, les helpers et les règles du projet, et l'emporte sur le texte global partout où les deux diffèrent.

**JSDoc** : le projet n'en utilise pas, et le code neuf n'en ajoute pas (exception au skill global, décision du propriétaire du 2026-12-13). Les exemples du skill global se lisent sans leurs blocs JSDoc.

## Où vit le schéma

- Un fichier plat par domaine sous `src/lib/`, nommé `<domaine>-validation.ts` : seul exemple, `src/lib/contact-validation.ts` (`contactSchema`). Pas de dossier `lib/validation/`, pas de fichier de schémas partagés, pas de fichier de clés d'erreur.
- Le fichier est pur (aucun effet de bord, aucun import serveur) : le composant client (`src/components/sections/Contact.tsx`) et la Server Action (`src/app/actions/contact.ts`) l'importent tous deux.
- Le type inféré s'exporte à côté (`ContactFormData`).

## Messages d'erreur : des phrases, pas des clés

Le site n'a pas de traductions : un message est une **phrase française lisible**, écrite dans le schéma et affichée telle quelle (`issue.message`), jamais une clé de traduction. Le « seul endroit par domaine » du skill global est le fichier du schéma lui-même. Pas de tiret demi-cadratin ni cadratin dans un message (`__tests__/no-long-dashes.test.ts`).

## Zod 4

Le projet est en Zod 4 (`zod` `^4.4.3`) : l'adresse s'écrit `z.email('…')`, pas `z.string().email()`.

## Les champs propres au formulaire de contact

- Le honeypot `website` figure dans le schéma (`z.string().optional().default('')`) ; l'action le teste **avant** `safeParse` et renvoie `{ success: true }` sans rien faire s'il est rempli. Le client parse avec `website: ''`.
- La case RGPD vaut `'on'` quand elle est cochée (`rgpd: z.string().refine((v) => v === 'on', …)`).
- Le téléphone suit un format français (`+33`, `0033` ou `0`, espaces, points, tirets et parenthèses retirés avant le test).

## L'usage côté client

`Contact.tsx` parse les valeurs à chaque rendu, n'affiche l'erreur d'un champ qu'après son `blur` (état `dirty`), et à l'envoi marque tous les champs requis et bloque l'envoi (`preventDefault`) si le schéma refuse. L'action reparse et renvoie `{ error: result.error.issues[0].message }`.

## Tests

Un schéma neuf a son fichier `__tests__/<domaine>-validation.test.ts` (modèle : `__tests__/contact-validation.test.ts`), API de test importées explicitement depuis `vitest`.

## Vérifier

```bash
pnpm lint
pnpm exec tsc --noEmit
pnpm test
```
