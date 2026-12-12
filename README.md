# NineTon9 engineering automation

Engineer the Extraordinary.

Reusable CI for npm/Next.js websites with the scripts `lint`, `typecheck`, `test`, `build`, and `test:e2e`, a committed package-lock.json, and Playwright configured for Chrome. Runs on free standard GitHub-hosted Linux runners in public repositories. No secrets are accepted or inherited. The workflow checks out the caller repository.

Call `.github/workflows/node-ci.yml` from a job using `NineTon9/automation/.github/workflows/node-ci.yml@<reviewed-full-commit-sha>` and grant only `contents: read`. Use pull_request and push events, not pull_request_target. The caller should set concurrency cancellation and require its successful check context only after a green run.

All action dependencies use immutable commit SHAs and receive weekly Dependabot updates. CI includes lint, TypeScript, existing unit tests, production build, and browser tests, with a 20-minute timeout and seven-day failure diagnostics. Consumers must review dependency changes. No deployment or automatic merge is performed.

Use the [organization contribution guidelines](https://github.com/NineTon9/.github/blob/main/CONTRIBUTING.md), [code of conduct](https://github.com/NineTon9/.github/blob/main/CODE_OF_CONDUCT.md), and [security policy](https://github.com/NineTon9/.github/blob/main/SECURITY.md).
