# c3nav helm chart

A helm chart to deploy c3nav on a kubernetes cluster. Currently WIP.

## CI

`.github/workflows/lint.yml` lints and renders both charts on every push and pull
request. `ci/<chart>-values.yaml` holds the values the charts have no default for;
they are not part of a packaged chart.

## Branches and releases

- `main` mirrors upstream `c3nav/c3nav-charts` `main` and carries nothing of ours.
- `fhac` is upstream `main` plus our commits: first the fixes offered upstream (one
  branch and pull request each), then what is not meant for upstream, last the commit
  with what only our deployment needs (the `idt-fhac/fhac-nav` images and the release
  workflow). When upstream moves, `fhac` is rebased onto it and force-pushed; released
  versions stay reachable through their tags.

Releases are published from `fhac` as OCI artifacts to `oci://ghcr.io/idt-fhac/charts`.
A tag `<chart>-<version>` releases one chart; the version must match `version:` in
that chart's `Chart.yaml`, otherwise the workflow stops before publishing.

```sh
# on fhac: bump version: in c3nav/Chart.yaml, commit, then
git tag c3nav-<version>
git push idt c3nav-<version>
```

Install a released chart with:

```sh
helm install c3nav oci://ghcr.io/idt-fhac/charts/c3nav --version <version> -f values.yaml
```
