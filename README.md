# c3nav helm chart

A helm chart to deploy c3nav on a kubernetes cluster. Currently WIP.

## CI

`.github/workflows/lint.yml` lints and renders both charts on every push and pull
request. `ci/<chart>-values.yaml` holds the values the charts have no default for;
they are not part of a packaged chart.
