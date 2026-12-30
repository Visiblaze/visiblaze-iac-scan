# Visiblaze — IaC scan

Scans the infrastructure code in your repository, on your own runner.

```yaml
permissions:
  contents: read
  id-token: write        # mints a short-lived token; nothing is stored in your secrets

jobs:
  infrastructure:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
      - uses: Visiblaze/visiblaze-iac-scan@<sha>
        with:
          tenant: your-tenant-id
          api-url: https://…/v1/code/iac/findings
```

## What leaves your runner

Findings and locations. **Never your code.**

That is enforced, not promised. Trivy's own report carries the offending source verbatim, so this
action does not forward it. The scanner normalises on your machine into a shape that has no field
for file contents:

| Sent | Not sent |
|---|---|
| rule id, severity, title | the line that triggered it |
| path and line number | the file's contents |
| Terraform resource address | variable values, secrets, state |
| how many times a module is instantiated | anything outside the finding |

Your source is read on the runner, used to work out which resource a finding belongs to, and left
there. If our storage were breached tomorrow, what an attacker would hold is a list of rule ids
and line numbers — not your infrastructure.

## Your custom Kubernetes rules

If your Kubernetes policy in Visiblaze has custom rules, the action fetches them for this
repository before the scan, using the same OIDC token as the upload (so the job needs
`id-token: write`, as it already does to send). They come as Trivy checks that Visiblaze compiled
and signed. The scanner runs them only when the signature verifies against the platform key it
carries and the bundle names this repository; anything else is refused and the run summary says so.
They run in their own Trivy pass on your plain manifests, beside the cross-object checks, and their
findings carry your rule's id, title and severity.

A rule with an UNLESS, a WHERE limit, exceptions, or one that replaces a default rule is decided
in the cluster only; the summary names those. When the rules cannot be fetched (a dry run, a
fork's pull request, an outage), the scan runs without them, and Visiblaze leaves their earlier
findings as they were rather than marking them fixed.

## What it reads

Terraform (`.tf`, `.tf.json`), Dockerfiles, and workflow YAML under `.github/`. Vendored and
generated trees are skipped: `.terraform`, `vendor`, `node_modules`, `testdata`, fixtures and test
directories. Symlinks are not followed, so the scan cannot be pointed out of your checkout.

## Reading the result

`complete: false` **with zero findings is not a clean repository.** It means the scan did not read
everything it was pointed at — usually a timeout — and the step summary says so. A consumer that
treats the two alike will report an all-clear for a scan that never finished.

Files that could not be parsed are named in the summary and the log. Everything else is checked, and
the findings those files had stay open until they can be read again.

A `.trivyignore`, `.trivyignore.yaml` or `trivy.yaml` in your repository is not followed, and the
summary says so when there is one: a committed file must not be able to switch findings off
unseen. To accept a finding, use an exception in Visiblaze or a `trivy:ignore:<id>` comment on the
resource; the summary lists those comments.

`fail-on` does not follow your Visiblaze policies. It counts what the scanner found on this run, at the
scanner's own severities: a rule your policy turns off or rates differently, and a finding with an
exception, still count. For a check that follows your policies and exceptions, require the Visiblaze
pull request check, or use the plan gate below for a Terraform plan.

`fail-on` fails the job on its own terms: exit 2 for findings at that severity or
above, exit 1 when the scan started and did not finish (a crash or a timeout), because then nothing
was checked. `fail-on-error` governs only whether
*our* failures break your build, and defaults to `false`: a scanner outage should not be the reason
your pipeline goes red.

## Timing

Budget generously. Measured on the repository this scanner was built in, a ~1,100-file
infrastructure tree takes **about 5m35s**, and a 6-minute budget timed out on one run of two. The
default is 14 minutes for that reason.

## Supply chain

One artefact, one digest, one URL. The scanner, the Trivy engine and its policy bundle ship
together and are verified against a digest committed in `pins.env` before anything is executed. A
substituted artefact fails the check rather than running. The bundle's Sigstore signature is also
checked, with a cosign pinned the same way, against the Visiblaze release workflow's identity, so a
digest recorded in error still cannot point at bytes we never released. Nothing is fetched from a
registry at scan time, so a registry outage cannot silently turn a scan into a no-op.

A digest or signature that does not verify, an `api-url` this action may not post to, a `path`
outside the checkout, or an input value it cannot read (a boolean, `fail-on` or `timeout`) **fails
the job**, whatever `fail-on-error` says. `fail-on-error` governs only our availability: a download
or an upload that did not happen. Booleans accept `true`/`false`, `yes`/`no`, `1`/`0` and `on`/`off`.

The OIDC tokens are handed to `curl` in a private config file, never on its command line, so
another user on a shared self-hosted runner cannot read them from the process list.

## Plan gate: block a Terraform plan before it applies

Set `plan-json` and the action checks a plan instead of scanning the repository. Visiblaze judges
it the same way it judges HCP Terraform and Spacelift plans: by the repository's change policy and
IaC policy, with your exceptions applied. With no policy written, critical and high findings fail.

```yaml
permissions:
  id-token: write   # the plan gate authenticates with this job's OIDC token
  contents: read

steps:
  - uses: actions/checkout@v4
  - uses: hashicorp/setup-terraform@v3
  - run: terraform init && terraform plan -out tfplan
  - run: terraform show -json tfplan > plan.json
  - uses: Visiblaze/visiblaze-iac-scan@<pinned sha>
    with:
      tenant: <your tenant id>
      api-url: <the ingest endpoint Visiblaze gave you>
      plan-json: plan.json
      workspace: prod          # a label for this root module or environment
      enforcement: mandatory   # or advisory: report, never fail the job
  - run: terraform apply tfplan
```

- **What leaves your runner:** the plan JSON. Unlike the scan, a plan carries planned values, so
  review what yours contains before you turn this on.
- **Who may ask:** a pipeline already allowed to report this repository's IaC findings in
  Settings > Pipeline access. Nothing new to grant.
- **Which policy:** the repository is taken from the job's signed token, never from an input, so a
  pipeline cannot pick a more lenient policy.
- **Outputs:** `decision` (`pass` or `fail`) and `blocking`. The job summary lists the findings and
  links to the run in Visiblaze.
- **When Visiblaze cannot answer:** `fail-on-error` decides, as it does for the scan.

## Pull requests

On a `pull_request` event the action scans two trees: the pull request's head and the merge base
of (base tip, head). It uploads both, merge base first, because the platform's pull-request check
compares the two by exact commit. Without the merge base it would have nothing to compare against.
The checkout can stay shallow, because the action deepens it itself. If no merge base can be
resolved, the head is still sent and the check reports that it had no baseline. The merge-base
worktree and the ref fetched for it are removed when the step ends.

A pull request from a **fork** gets no OIDC token from GitHub. The action still scans it and
enforces `fail-on` (exit 2), sends nothing, says so in a warning and reports
`delivery-status: failed`; it does not fail the job for the missing upload, even with
`fail-on-error: true`, because the contributor cannot grant the permission.

## What it reads, measured

The engine is Trivy's `config` scanner plus Visiblaze's own checks, so it covers every
infrastructure format Trivy reads. On the Visiblaze scan testbed it reported Terraform,
Dockerfile, Kubernetes and CloudFormation findings.

GitHub Actions workflows under `.github/workflows/` are checked by Visiblaze's own rules, which
Trivy does not have:

| Rule | Severity | What it finds |
|---|---|---|
| VSC-GHA-WFL-001 | high | `permissions: write-all` on a workflow or a job |
| VSC-GHA-WFL-002 | high | an issue/PR title or body, comment, branch name or commit message interpolated into a `run:` or `github-script` script |
| VSC-GHA-WFL-003 | critical | a `pull_request_target` workflow checking out the pull request's own code, or a `workflow_run` workflow checking out the triggering run's code |
| VSC-GHA-WFL-004 | medium | a third-party Action pinned to a tag or branch instead of a full commit SHA |
| VSC-GHA-WFL-005 | high | `ACTIONS_ALLOW_UNSECURE_COMMANDS: true` on a workflow, job or step |
| VSC-GHA-WFL-006 | medium | a cloud login action (AWS, Google Cloud, Azure) using a stored long-lived key with no OIDC role or workload identity |
