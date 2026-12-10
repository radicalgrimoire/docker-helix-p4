# Docker Helix P4

- [Helix Core (P4D)](helix-p4d/README.md)
- [Helix Proxy (P4P)](helix-proxy/README.md)
- [Helix Swarm build](build/helix-swarm/README.md)
- [P4 Code Review deployment](helix-swarm/README.md)
- [Helix Authentication Service build](build/helix-auth-svc/README.md)（テスト中）

## CI/CD workflows

[build-develop.yml](.github/workflows/build-develop.yml) and
[build-test.yml](.github/workflows/build-test.yml) call the composite actions in
[.github/actions](.github/actions) directly from their jobs.

The [HAS version check](.github/workflows/scheduled-check-has-version.yml) runs
daily at 01:00 JST (16:00 UTC on the previous day), committing an updated version
to `main` if needed. When that scheduled check succeeds,
[scheduled-build.yml](.github/workflows/scheduled-build.yml) starts independent
matrix builds for Helix Core, Helix Proxy, Helix Swarm, and Helix Authentication
Service. If the check fails, none of the scheduled builds start; one matrix
build failing does not cancel the others.

For an individual manual build, run `build-develop` and select the service and
source ref (default `main`). This does not update the HAS version first. Images use the
upstream version as their tag, without a workflow run number. After version detection and
the required scan succeeds (or is skipped for services without a scan),
the publish action pushes the version tag and `latest`. Existing `nightly` tags
are not updated or removed. Once publishing succeeds, the delete-image action removes untagged GHCR
images while preserving tagged images and their referenced manifests. A cleanup
with no eligible images is a no-op; cleanup errors still fail the job.
Builds for the same service are serialized across publication and cleanup.

Checkout uses `source_ref` for build inputs; artifacts remain in the same run, and images are
published under `ghcr.io/radicalgrimoire/docker-helix-p4/`. Actions secrets,
variables, and token permissions come from this repository.

The composite actions are `build`, `get-version`, `scan`, `publish`, and
`delete-image`. The workflows keep their separate jobs and use a second
checkout at the job's workflow commit for the actions, independently of
`source_ref`. This also allows the workflows to build an older source revision
that does not contain the actions. This checkout uses the `job.workflow_sha`
and `job.workflow_repository` contexts, which are not available on GitHub
Enterprise Server.

The actions can also be used as individual steps on a Linux runner. Checkout the
source first: they use the checked-out repository's `build/` scripts and
configuration, and `scan` also uses `scripts/summarize_trivy.py`. For example:

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: ./.github/actions/build
    with:
      build_path: helix-p4d
      should_push: 'false'
```

From another repository, an action can be referenced as
`radicalgrimoire/docker-helix-p4/.github/actions/build@<ref>`. The ref must
exist; no `v1` tag is created by this change. A caller must still check out
compatible source files, provide the inputs declared in the action's
`action.yml`, and grant the necessary permissions. The version, scan, publish,
and delete actions depend on image artifacts or GHCR packages from the current
workflow run or repository; `publish` needs a token with `packages: write`.