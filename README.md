# Inventory Hub

A React/Vite inventory interface with Firebase Authentication and Firestore
product create/read/update/delete operations, including realtime subscriptions.

## Development setup

Use a Node version compatible with the locked Vite package (see
`package-lock.json`). From the repository root:

```sh
npm ci
npm run dev
```

Vite normally prints a local URL on port 5173. `npm run build` creates `dist/`;
`npm run preview` serves that build, and `npm run lint` runs the existing linter.
No automated test script is currently defined.

`src/firebase/config.js` contains the existing Firebase web-app configuration.
Those browser identifiers are not server credentials. For isolated development,
configure your own test project and its sign-in methods/Firestore rules before
using product forms. The existing code can contact its configured remote
Firebase project; do not run mutation tests against it without permission.
Client routing guards do not replace Firestore authorization rules. No rules
or emulator setup is supplied in this snapshot, and no new environment-variable
configuration path has been added by this cleanup.

## Repository contents

The inventory UI lives under `src/`; public logos/favicon assets remain intact.
`Image_Tagging_using_TensorFlow.ipynb` is a separate CIFAR-10 learning notebook,
not part of the inventory app or its build. Its code cells also appear in
[ImageClassifier](https://github.com/ShreySharma15/ImageClassifier).
It is retained pending a decision about relocation; do not infer the web app's
technology stack from GitHub's notebook-heavy language breakdown.
