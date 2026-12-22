# Pattern 5 — CI gate via `prml-verify-action`

> **When to use:** Your repo commits PRML manifests under `.falsify/`, and you want PRs that ship a tampered or regressed eval claim to be automatically blocked at merge time.

## The shape

PRML manifests live in your repo under `.falsify/<claim-name>/spec.yaml`, locked once with `falsify-engine lock <claim-name>` so a `spec.lock.json` sits next to each one. A GitHub Action runs on every PR and:

- exit 0 → no claim has a FAIL verdict and no spec was changed after its lock (PR proceeds). In `guard` mode a claim that was never locked or never run also ends here
- exit 10 → at least one claim has a FAIL verdict, or, in `guard` mode, a spec was changed after its lock (PR blocks; the log says FAIL or STALE)
- exit 3 → in `verdict` mode, the spec was changed after its lock or a pinned `expected-hash` doesn't match (PR blocks — this is a TAMPER)
- exit 2 → bad inputs (e.g. `mode: verdict` without a `claim` value)

## Workflow file

Drop this in `.github/workflows/prml.yml`:

```yaml
name: PRML verification

on:
  pull_request:
    paths:
      - ".falsify/**"
  push:
    branches: [main]

jobs:
  verify:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
      - uses: falsify-dev/prml-verify-action@v2
        with:
          mode: guard
          falsify-version: "0.7.3"
```

`@v2` is a moving tag that tracks the latest 2.x release (currently `v2.4.0`). Pin to `@v2.4.0` instead if you want zero supply-chain surprises. Both `checkout` and `setup-python` are on `@v6` to match the action's own internal pinning standard — older majors still work but won't get future security backports on the runner-images timeline.

## Three modes

The `mode` input drives everything:

| Mode | What it does | When to use |
|---|---|---|
| `guard` (default) | Scans every directory under `.falsify/` and fails the build (exit 10) on any FAIL verdict or any spec changed after its lock. | Most projects. The 80% case. One step, no inputs. |
| `verdict` | Verifies a single named claim. Requires the `claim` input. Optionally pins to `expected-hash`. Exit 10 on threshold fail, exit 3 on tamper or hash mismatch. | When CI is also the publication gate and you want to surface one specific receipt. |
| `lock` | Computes and writes a new `spec.lock.json`. Requires the `claim` input. | Rare in CI — locking should happen once, locally, *before* the experiment runs. If you need it in CI, it's almost always a sign the manifest isn't pre-registered. |

## Inputs you actually care about

| Input | Default | Notes |
|---|---|---|
| `mode` | `guard` | `guard` / `verdict` / `lock` |
| `claim` | `""` | Required when `mode` is `verdict` or `lock` |
| `expected-hash` | `""` | In `verdict` mode: the claim's `spec_hash`. In `manifest` mode: the manifest hash shown on a registry permalink. On a mismatch the action exits 3. In `guard`, `lock` and `schema-only` mode it is refused with exit 2 |
| `falsify-version` | `0.7.3` | PyPI pin for the reference CLI. Bump deliberately. |
| `python-version` | `3.11` | The Python the action installs `falsify` against |
| `working-directory` | `.` | Set if `.falsify/` lives in a subdirectory |
| `anchor-to-registry` | `false` | Only set `true` when you want a public receipt — see Pattern 6 |

Outputs: `status` (`pass`/`fail`/`tamper`/`inconclusive`), `hash` (the claim's `spec_hash` in `verdict` mode, the manifest hash in `manifest` mode), `permalink` and `badge-snippet` (only when anchored).

## Pinning a known-good hash

If you want CI to fail on *any* drift, including a spec that was changed and then locked again, pin the claim's `spec_hash`:

```yaml
- uses: actions/checkout@v6
- uses: falsify-dev/prml-verify-action@v2
  with:
    mode: verdict
    claim: imagenet-resnet50-baseline
    expected-hash: <spec_hash from .falsify/imagenet-resnet50-baseline/spec.lock.json>
```

The hash on a registry permalink is a different one: it covers a PRML manifest file. To pin that hash, use `manifest` mode:

```yaml
- uses: falsify-dev/prml-verify-action@v2
  with:
    mode: manifest
    manifest-path: claims/imagenet-resnet50.prml.yaml
    expected-hash: <hash from the registry permalink>
```

In both cases the action exits 3 if the hash no longer matches the pinned value. This is the strongest CI gate PRML offers without bringing in a separate attestation system.

## What goes wrong

**1. `.falsify/` doesn't exist.** `mode: guard` runs `falsify-engine guard`, which finds nothing to check and exits 0, so the action reports `status: pass`. Fix: create a claim locally with `falsify-engine init <name>`, fill in its `spec.yaml`, then `falsify-engine lock <name>`, `run <name>` and `verdict <name>`, and commit the resulting `.falsify/<name>/` directory before merging this workflow. To require one specific claim, use `mode: verdict`.

**2. `mode: verdict` without a `claim` input.** The action fails fast with exit 2 and `::error::mode=verdict requires the 'claim' input.` in the log. Same for `mode: lock`. Always pair these modes with a `claim:` line.

**3. `expected-hash` mismatch.** The most useful failure mode and also the most confusing one. Exit 3, `status: tamper`, and a log line with both the expected and computed hashes. Usually means someone re-locked the claim (changing the bytes), edited `spec.yaml` after locking, or you pasted the wrong hash into the workflow. Run `falsify-engine lock <claim>` locally: it prints the locked hash, or refuses with both hashes if the spec changed.

**4. Branch protection bypass.** Without GitHub branch protection, anyone with push access to `main` can edit a locked manifest directly and skip the PR check entirely. Enable "Require status checks to pass before merging" with the PRML workflow as a required check. The action is a lint, not an authorisation system.

**5. `falsify-version` drift.** If you bump `falsify-version` mid-project, the canonicalization rules could shift between minor versions and re-derive a different hash for byte-identical YAML. Pin the version in your workflow and the same version in your local `falsify-engine lock` step. The defaults match (`0.7.3` on both sides today), but don't rely on that across upgrades.

## What doesn't work

- **Verifying execution.** The action verifies what was *committed*, not what was *run*. A determined publisher can pre-register, run on a different model, and lie in the recorded value. PRML §8.1 names this explicitly. Combine with a Sigstore-attested run for execution integrity.

- **Cross-repo verification.** The action only sees the repo it runs in. If the manifest lives in repo A and the model artifact lives in repo B, you need a second step that pulls the artifact and re-derives.

- **Replacing branch protection.** This is a lint. Branch protection still does the actual gatekeeping.

## Next pattern

If you want to publish your hash for community verification: see [Pattern 6 — Public registry anchoring](06-registry-anchor.md).
