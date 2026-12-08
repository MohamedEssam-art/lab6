# Lab 6 — Evidence Status

Repository: https://github.com/MohamedEssam-art/lab6
Default branch: main

## Verified GitHub Actions evidence

- Workflow: `Lab 6 CI and deployment`
- Existing run: https://github.com/MohamedEssam-art/lab6/actions/runs/48070821643
- Trigger: push to `main` (this was not a manual workflow_dispatch run).
- Variant: healthy (workflow default).
- Overall conclusion: success.
- Build candidate image: success.
- Test candidate image: success.
- Deploy same image to temporary staging: success.
- Evidence artifact: `lab6-evidence-48070821643-1` (6 files; expires 2026-12-15).
- Artifact download: https://api.github.com/repos/MohamedEssam-art/lab6/actions/artifacts/16171704624/zip
- The image ID recorded at build matches the deployed container image ID.
- Test report and smoke report each show the prepared checks passing.

## Still required — do not mark complete yet

1. Manually run the workflow with `variant=healthy` using Actions > Lab 6 CI and deployment > Run workflow. Save that run URL and artifact.
2. Manually run the workflow with `variant=broken`. Confirm the cancellation assertion fails and the deployment step is skipped. Save that run URL and artifact.
3. On a machine with Docker Compose, run the local container exercises:
   - Record image ID and container ID/name.
   - Record stop/start behavior and whether the container and image identities persist.
   - Capture separate 20-request windows for Healthy, Inject errors, and Inject delay.
   - Record requests, errors, error percentage, and p95 for each window.
   - Match one failed request ID to its log event and record status, duration, build, and cause.
   - Run the Healthy recovery window and record its results.
4. Add the observed local results to the existing Linear project document named `Lab 6 Operations` (or its issue-description fallback). Link one existing SaaS requirement and the architecture record.
5. Update an existing release/operations issue, or create one, for the SaaS feature plan. Assign an owner; include a deployment-blocking test, a metric/threshold/window, a useful log event, and a recovery action with a recovery check. Mark project checks `Not run` unless actually run on the SaaS project.

## Important evidence boundary

The successful run above proves the prepared healthy CI build/test/staging path only. It does not prove local Docker/Compose observations, the broken release gate, or the user's SaaS project behavior. The starter service is a teaching probe, not a production cancellation system. Do not invent missing measurements or mark unrun project checks as passed.
