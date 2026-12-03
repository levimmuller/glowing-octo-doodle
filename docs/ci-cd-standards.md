# CI/CD resource and release standards

- Run relevant local checks before pushing; batch coherent changes and use one PR per deliverable. Do not use remote CI for every intermediate edit.
- Use PR validation and designated integration-branch push checks; cancel superseded PR runs, never operational backups, migrations, restores or deployments.
- Preserve required check names, security, privacy, browser coverage and release gates. Do not skip or weaken assertions to save resources. Compare test collection and configuration before removing overlap.
- Upload diagnostic artifacts only on failure (7 days); optional successful visual evidence (3 days), temporary handoffs (1 day), release evidence (14 days). Keep encrypted backups at least 30 days and preserve recovery dependencies. Never archive the same output twice without justification.
- Use synthetic data for screenshots and traces. Do not log base64 images, secrets or real records. Do not commit generated evidence or dependencies.
- Rerun only failed jobs when safe. Report untested boundaries and resource impact. No billing increases or artifact deletion without owner approval.
- Verify actual integration/deployment branches and required checks before modifying triggers. Keep production smoke checks tied to deployed revisions.
