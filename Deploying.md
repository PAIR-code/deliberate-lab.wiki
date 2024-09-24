## Backend deployment

Set up a [Firebase project](https://firebase.google.com/)
with a Firestore database and "Sign in with Google" authentication.

Add your Firebase project ID to the `.firebaserc` file.

Then, using the [Firebase CLI](https://firebase.google.com/docs/cli/), run:

```
firebase login  # If not already logged in
firebase deploy
```

or use one of the following commands to only deploy part(s) of the backend:

```
firebase deploy --only functions
firebase deploy --only firestore
firebase deploy --only firestore:indexes
firebase deploy --only firestore:rules
```

See [Firebase documentation](https://firebase.google.com/docs/functions/get-started?gen=2nd#deploy-functions-to-a-production-environment)
for additional information.

### Allowlist setup

After initializing your Firebase's Firestore, create an `allowlist`
collection at the top level. For each user allowed researcher access
(e.g., can create and manage experiments) to your deployment, create
a document under `allowlist` with their email address as the document ID.

## Frontend deployment

To locally run the frontend with the deployed Firebase backend,
navigate to the `frontend` directory and run `npm run start:prod`.

To build the frontend in the `frontend/dist` directory:

```
npm run build:prod
```

Then, deploy your build wherever you're hosting the platform
(e.g., App Engine)!