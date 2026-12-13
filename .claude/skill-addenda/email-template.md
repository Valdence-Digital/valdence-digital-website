# Addendum Valdence Digital — email-template

Complète le skill global `email-template` (dépôt `valdence-claude-skills`) : ce fichier nomme les chemins, les helpers et les règles du projet, et l'emporte sur le texte global partout où les deux diffèrent.

**JSDoc** : le projet n'en utilise pas, et le code neuf n'en ajoute pas (exception au skill global, décision du propriétaire du 2026-12-13). Les exemples du skill global se lisent sans leurs blocs JSDoc.

## Ce qui existe

Un seul e-mail : la notification d'une prise de contact, envoyée au propriétaire du site. Il est construit et envoyé **dans la Server Action elle-même**, `src/app/actions/contact.ts`, par `nodemailer` (SMTP OVH). Le projet n'a donc ni constante de noms de gabarits, ni module de rendu, ni module d'envoi, ni traductions, ni Mailpit, ni test qui lit un vrai mail : les étapes 1, 4 et 6 du skill global ne s'appliquent pas en l'état.

## Comment l'e-mail est fait

- Le texte et le HTML partent des mêmes données validées (`result.data`) : le texte est le tableau `lines` joint par des sauts de ligne, le HTML un tableau inline.
- Toute valeur saisie par le visiteur passe par la fonction locale `esc` avant d'entrer dans le HTML ou le sujet.
- `from` est `"Valdence Digital" <SMTP_USER>`, `to` est `SMTP_TO`, `replyTo` l'adresse du visiteur.
- Transport : `SMTP_HOST`, `SMTP_PORT` (465 par défaut, `secure` quand le port vaut 465), `SMTP_USER`, `SMTP_PASS`. Elles se lisent dans un `.env` ignoré par git (`.gitignore`), jamais commité ; le `.env.example` que cite le `CLAUDE.md` n'existe pas dans le dépôt.
- Un honeypot rempli renvoie `{ success: true }` avant toute validation et tout envoi.

## Un envoi refusé

L'action attrape l'échec de `sendMail` et renvoie une phrase française dans son état (`{ error: "Une erreur est survenue lors de l'envoi. Veuillez réessayer." }`), que `Contact.tsx` affiche en `role="alert"`. Rien n'est journalisé. Un nouvel e-mail envoyé depuis une action suit la même règle : l'échec est dit au visiteur, jamais avalé.

## Un deuxième e-mail

Ne pas recopier le transport ni `esc` dans une seconde action : proposer d'abord au propriétaire de les extraire dans un module de `src/lib/` partagé par les deux. Cette décision n'est pas prise ; ne pas l'imposer.

## Vérifier

```bash
pnpm lint
pnpm exec tsc --noEmit
pnpm test
```

Il n'y a pas de serveur SMTP local : un envoi réel exige les variables SMTP de production. Ne pas en envoyer sans l'accord du propriétaire.
