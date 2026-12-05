# Generated Android app destination

This repository is an owner-approved destination for generated Android project source published by CUTTAN AI.

- Projects are published to new branches; the default `main` branch retains this bootstrap README and the manual build workflow.
- The `Build generated Android project` workflow runs when explicitly dispatched against a generated-project branch. Changes to the workflow file on `main` also run a bootstrap check; that check skips compilation when no generated project is present.
- The workflow performs unit tests, a debug APK build, and a release AAB build. Build outputs are temporary CI artifacts, not signed releases.
- No CUTTAN AI source, model weights, API keys, GitHub tokens, signing keys, keystores, or other credentials belong in this repository.
- Generated source and its build results must be reviewed before distribution.
