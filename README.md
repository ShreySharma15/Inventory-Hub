![Inventory Hub original project banner](docs/assets/banner.svg)

# Inventory Hub

A React inventory interface for maintaining product records, quantities and prices with Firebase sign-in and realtime Firestore updates.

![React](docs/assets/badges/react.svg) ![Vite](docs/assets/badges/vitejs.svg) ![Firebase](docs/assets/badges/firebase.svg) ![Tailwind CSS](docs/assets/badges/tailwindcss.svg)

### [Open the inventory interface →](https://inventory-mangement-system-ten.vercel.app)

*Public page returned HTTP 200 on 4 December 2026; application actions were not tested.*

## Implemented product workflow

- Sign in through Firebase Authentication and observe account state through `AuthContext`.
- Create, read, update and delete product records from the product form/table interface.
- Receive ordered product snapshots through Firestore subscriptions.
- Convert price and quantity to numbers and track creation/update timestamps in the data layer.

![Inventory Hub source-based architecture](docs/assets/architecture.svg)

*Diagram reflects the current source, not proposed production infrastructure.*

## Setup and source boundaries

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


A genuine product screenshot was deferred: this checkout has no isolated Firebase fixture or installed frontend dependencies. The public demo shell returned HTTP 200, but no sign-in, live record access or product mutation was performed. Existing branding/favicons are preserved.


## Attribution and verification

Application source, dependencies, existing assets and licensing are preserved. No new build, model training, dependency installation or provider/database test is claimed by this documentation refresh. [Technology icon notices](docs/assets/badges/THIRD_PARTY_NOTICES.md). No project software licence was added.
