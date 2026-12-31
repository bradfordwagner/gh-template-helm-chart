# gh-template-helm-chart

Template for a Helm chart repo. GitHub Actions builds it with
[`gh-template-lib`](https://github.com/bradfordwagner/gh-template-lib#helm):

- A push to any branch lints, renders and packages the chart.
- A semver tag also publishes it to `oci://ghcr.io/bradfordwagner/charts/<name>`, with the tag as the chart version.

After creating a repo from this template, change `name` in `Chart.yaml`: it is the name of the published package.
