# Angular social auth frontend

An Angular 15 app that signs a visitor in with Google, using `@abacritt/angularx-social-login`, and holds the signed-in user in an `AuthService`.

The repository name says "react"; the code is Angular. The name is a leftover from before the project was started, and the Angular workspace inside is the real one.

## What is in here

- `src/app/auth.service.ts` - wraps the Google provider: sign in, read the current user, sign out.
- `src/app/app.module.ts` - registers the social login module and its provider config.
- `src/app/app-routing.module.ts` - the routes.
- `angular.json`, `tsconfig*.json` - a standard Angular 15 workspace.

## What it does

Shows the Google sign-in button, receives the profile back from Google, and keeps it in the service so the rest of the app can read it.

## What it is not

- No backend: there is no token exchange and no session on a server. The profile lives in the browser.
- The Google client ID has to be supplied by whoever runs it; it is not committed here.
- There is no live deployment. The old README pointed at a GitHub Pages URL that does not exist, so that link is gone.

## Running it

`npm install`, add a Google OAuth client ID to the provider config, then `npm start`.
