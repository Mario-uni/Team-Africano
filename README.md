# Team-Africano
it's the github repo for our team. 


## Deployment and storage
Use Node.js 22 (22.12 or newer). Run `npm install`, `npm test`, `npm run build`, and `npm run preview`. Commit a generated package-lock.json after a successful install for reproducible transitive dependencies.
GitHub Pages must use GitHub Actions as its source. The deployment workflow runs tests and builds before publishing main; it also supports manual dispatch in Actions. If a connector-created commit does not trigger a workflow, use Run workflow manually.
This classroom build stores data locally per account in the browser. Existing shared storage keys are not automatically assigned to any account. Cloud sync is disabled pending secure authenticated row-level policies. Browser storage is not a secure multi-user database; use sample data only and do not reuse real passwords.
