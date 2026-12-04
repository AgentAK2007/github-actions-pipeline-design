# GitHub Actions: Pipeline Design Challenge

CI/CD pipeline architecture, workflow implementation, design rationale, and scenario analysis for an online booking platform (React + TypeScript frontend, Node.js + TypeScript backend, PostgreSQL, npm/Jest, ESLint/Prettier, Docker).

**Workflow file:** [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml)

---

## 1. Pipeline Architecture & Diagram
# resonable assumptions
* The React + TypeScript frontend and Node.js + TypeScript backend live in a single repository (monorepo) using npm workspaces (`frontend/` and `backend/`) sharing one root `package-lock.json`.
* Standard npm scripts exist in `package.json`: `lint`, `format:check`, `typecheck`, `test`, and `build`.
* The application is packaged into a Docker container and deployed to a cloud container host (such as AWS ECS, Google Cloud Run, or Render).
* Because this is a design-only repository without the actual application source code, workflow runs triggered on GitHub Actions will fail at the npm script steps as expected.

### Triggers & Workflow Structure
* **Events:** `pull_request` targeting `main`, `push` to `main` (which triggers when a PR is merged), and `workflow_dispatch` (manual trigger if needed).
* **Single workflow vs. separate workflows:** CI and CD are placed in one workflow (`.github/workflows/ci-cd.yml`) with a condition on the `deploy` job (`github.event_name == 'push' && github.ref == 'refs/heads/main'`). This guarantees deployment can never run unless linting, tests, and the build all succeed on that exact commit.
* **Stages:**
  1. **Parallel Validation:** `lint-and-format`, `frontend-test`, and `backend-test` (with a PostgreSQL service container) run simultaneously.
  2. **Build & Package:** `build` waits for all three validation jobs (`needs:`), builds production bundles and the Docker image, and uploads build artifacts.
  3. **Deploy:** `deploy` waits for `build`, runs only on merges to `main`, and uses a protected `production` environment.

### Pipeline Flow Diagram
```mermaid
flowchart TD
    Trigger["Trigger: PR to main OR Push to main"] --> ParallelGate{"Run Quality & Tests in Parallel"}

    ParallelGate --> Lint["Job: lint-and-format<br/>ESLint + Prettier"]
    ParallelGate --> FrontTest["Job: frontend-test<br/>React TS typecheck + Jest"]
    ParallelGate --> BackTest["Job: backend-test<br/>Node TS typecheck + Jest + PostgreSQL Service"]

    Lint --> Build["Job: build (needs: lint, frontend-test, backend-test)<br/>Build Frontend/Backend + Docker Image + Upload Artifact"]
    FrontTest --> Build
    BackTest --> Build

    Build --> BranchCheck{"Is push to main?"}
    BranchCheck -- "No (Pull Request)" --> Stop["CI Complete - Ready for Code Review"]
    BranchCheck -- "Yes (Merged to main)" --> Deploy["Job: deploy (environment: production)<br/>Manual Approval + Secrets + Deploy Docker Image"]
```

## 2. Decision Rationale

### Parallelism: Why can some jobs run together? Which jobs need to be sequential?
* **Parallel jobs (`lint-and-format`, `frontend-test`, `backend-test`):** None of these three jobs depends on the output of another. Running them at the same time cuts feedback time to the duration of the slowest single job rather than the sum of all three jobs. It also isolates failure feedback: if formatting fails, `lint-and-format` turns red while developers can still get test results from the other two jobs.
* **Sequential jobs (`build`, `deploy`):** `build` uses `needs: [lint-and-format, frontend-test, backend-test]` because compiling production bundles and Docker images is pointless if code fails linting or tests. `deploy` uses `needs: [build]` so production never receives an unbuilt or unverified release.

### Caching: What would you cache, how would it be invalidated, and why is caching useful here?
* **What is cached:** The npm package cache (`~/.npm`), enabled directly through `actions/setup-node@v4` with `cache: 'npm'`. When building real Docker images at scale, Docker layer caching via BuildKit (`type=gha`) would also be added.
* **Invalidation:** `actions/setup-node` hashes `package-lock.json` to create the cache key. Whenever a developer adds, removes, or updates a package, `package-lock.json` changes, producing a new hash key and invalidating the stale cache automatically.
* **Why it matters:** Installing packages from the public npm registry on every job across dozens of daily PRs wastes bandwidth and adds 30 to 90 seconds per job. Restoring from GitHub's cache speeds up installs and reduces exposure to temporary npm registry slowdowns.

### Dependencies: Will each job install dependencies? How will jobs share build outputs, if needed?
* **Installing dependencies:** Every job in GitHub Actions runs on a fresh, isolated virtual machine (`ubuntu-latest`), so each job runs `npm ci`. `npm ci` is preferred over `npm install` because it strictly follows `package-lock.json`, deletes any existing `node_modules`, and fails if `package.json` and the lockfile are out of sync.
* **Sharing outputs:** The `build` job packages outputs once and passes them to `deploy` using `actions/upload-artifact@v4` and `actions/download-artifact@v4` (in a production Docker registry workflow, `build` pushes an immutable Docker image tagged with `${{ github.sha }}` to GHCR or Docker Hub, and `deploy` pulls that exact tag). This guarantees "build once, deploy the exact same artifact."  

###  Triggers: Should pushes, pull requests and main-branch merges run the same checks?
* **Pull requests vs. merges to `main`:** They run the same CI checks, but only merges (`push` to `main`) trigger deployment. Pull requests run linting, tests, and the build to catch defects before code review while skipping `deploy`. 
* **Why re-run checks on `push` to `main`:
* ** Two separate PRs can pass CI independently against an older `main` and still conflict when merged together. Re-running checks on `push` to `main` catches integration bugs before deployment.
* **Avoiding duplicate runs:** Triggering on `pull_request` instead of `push` to all branches ensures pushing commits to a feature branch with an open PR does not trigger two identical pipelines at once.  

###  Failures: What should happen when linting, tests or the build fail?
* If ESLint, Prettier, TypeScript, Jest, or the build exits with a non-zero status code, that job immediately fails. * Because `build` and `deploy` depend on `needs:`, GitHub Actions automatically skips downstream jobs whenever an upstream job fails. * Combined with GitHub Branch Protection Rules on `main` (requiring `lint-and-format`, `frontend-test`, `backend-test`, and `build` to pass), broken code is blocked from merging.  

### Deployment: How will you protect production, manage secrets and decide whether approval is needed?
* **Branch protection:** 
* Direct pushes to `main` are blocked; every change requires an approved Pull Request and green status checks. 
* **Secrets management:** 
* Production credentials (`CLOUD_DEPLOY_TOKEN`, `PROD_DATABASE_URL`) are stored in GitHub Encrypted Secrets scoped to the `production` Environment and injected via `${{ secrets.* }}`, never committed to Git. GitHub automatically masks secret values in logs.
* **Manual approval:** 
* Configuring Required Reviewers on the GitHub `production` Environment pauses the `deploy` job after `build` succeeds until a lead developer approves the release. For an online booking platform handling live customer bookings, a manual approval gate (or an automated staging soak period first) prevents accidental production outages during peak traffic.

## 3.  Think through these scenarios

### 1. Tests now take 15 minutes. How would you reduce pipeline time?
* **Shard Jest tests in parallel:** Use a `strategy.matrix` (for example, `shard: [1, 2, 3, 4]`) and run `npx jest --shard=${{ matrix.shard }}/4`. Splitting a 15-minute suite across 4 parallel runners drops test time to roughly 4 minutes.
* **Split test tiers:** Run fast unit tests on every PR commit, and move heavy end-to-end or full regression tests to merge queues, `main` pushes, or nightly `schedule:` cron jobs.
* **Path filtering:** Use path filters (e.g., `dorny/paths-filter`) so a frontend-only PR skips the backend PostgreSQL test suite, and a backend-only PR skips frontend tests.

### 2. The team adds a staging environment. How would the deployment flow change?
* Insert a `deploy-staging` job directly after `build` (using `environment: staging`) that deploys automatically with no manual approval whenever code merges to `main`, followed by automated smoke tests against the staging URL.
* Change `deploy-production` to depend on `needs: [deploy-staging]` (and/or trigger on Git release tags like `v*.*.*`) with a required manual approval gate in GitHub's `production` environment.
* Promote the exact same Docker image tag (`${{ github.sha }}`) from staging to production without rebuilding, ensuring production runs the identical artifact verified in staging.  ### 3. A developer pushes several commits quickly. Should all pipeline runs execute? * **No** for feature branches/PRs. Running outdated commits wastes runner minutes and clogs the queue. * Add a `concurrency:` block grouped by `${{ github.workflow }}-${{ github.ref }}` with `cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}`. Older PR runs get cancelled automatically when a new commit arrives, while `main` deployments are never cancelled mid-flight.

### 4. Dependency installation is repeated in several jobs. Is there a better approach?
* **Option A (Fast and simplest):** Merge lightweight jobs (such as ESLint, Prettier, and TypeScript typechecking) into one `code-quality` job so `npm ci` runs fewer times while keeping `actions/setup-node` caching enabled.
* **Option B (Cache `node_modules` directly):** Add a single `install` job that runs `npm ci` and saves `node_modules` with `actions/cache@v4` keyed on `hashFiles('**/package-lock.json')`. Downstream jobs restore `node_modules` instead of running `npm ci`. *Trade-off:* `node_modules` can be hundreds of megabytes, so compressing and transferring it across VMs can be slower than running `npm ci` from the `~/.npm` cache, and native binaries break if jobs use different OS or Node versions.

### 5. A deployment fails halfway through. How would you reduce the risk of a broken environment?
* **Zero-downtime deployments (Blue-Green or Rolling):** Start the new Docker container alongside the old one and run automated `/health` checks before routing live user traffic to it. If the new version fails to start or fails health checks, traffic stays on the old working version.
* **Immutable image tags for instant rollback:** Tag every Docker image with its commit SHA (never rely on `:latest`) so rolling back simply re-deploys the previous known-good SHA.
* **Backward-compatible database migrations:** Follow the expand-and-contract pattern for PostgreSQL migrations (add new columns before removing old ones) so the previous app version still works if you roll back.
* **Prevent overlapping deploys:** Keep `cancel-in-progress: false` in the `concurrency` block for `main` so two deployments never modify production at the same time.
