# Opinions and arguments

A single-page site, hosted on GitHub Pages: https://crazzzyest.github.io/personlig-nettside/

All content lives in `SITE_CONTENT` in `index.html`. Push to `main` and the live site updates within a minute or so.

## Shared replies

Replies are stored in a Firebase Realtime Database so every visitor sees every reply.

- Firebase project: `personal-website-3a116` ("Personal website"), owned by the effektivaltruisme.no Google account
- Database: `https://personal-website-3a116-default-rtdb.europe-west1.firebasedatabase.app` (region europe-west1)
- The page talks to it over the plain REST API, so there is no Firebase SDK and no login for visitors.

Set `REPLIES_DATABASE_URL` in `index.html` back to `""` to fall back to replies saved in each visitor's own browser.

### Security rules

`database.rules.json` holds the rules the database runs with. In short:

- Anyone can read `/replies`. Everything else is closed.
- Anyone can add a reply, but nobody can edit or delete an existing one without admin access.
- A reply must be exactly `{ text, createdAt }`: text 1 to 1000 characters, createdAt a millisecond timestamp.
- Opinion ids must be lowercase letters, digits and hyphens.

The file in this repo is a copy. After editing it, paste it into the Firebase console under Realtime Database, Rules, and press Publish.

### Removing a reply

There is no moderation in the page itself. To remove spam or an unwanted reply, open the Firebase console, go to Realtime Database, Data, expand `replies` and the opinion id, and delete the reply there. It disappears for every visitor on their next page load.
