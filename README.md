# moc-env reports

Generated, redacted reports for Mass Open Cloud environment configuration.

The site is published at <https://atyronesmith.github.io/moc-env-reports/>.

Reports are rebuilt from `moc-env` and deployed as a GitHub Pages artifact.
Rendered reports never enter git history; only this configuration is tracked.

## Configuration

- `reports.yml` lists the report ids, titles, and `moc-env` commands.
- The repository variable `MOC_ENV_REF` selects the `moc-env` tag to run.
- The repository secret `MOC_ENV_REDACTION_KEY` is a stable, at-least-32-byte
  key. Rotating it changes every published token and triggers a full republish.

The workflow runs every 30 minutes and on manual dispatch. It resolves the
current `CCI-MOC/oac-apps` and `CCI-MOC/oac-infra` `main` commits, skips the
deploy when the source commits, `moc-env` ref, and redaction key fingerprint are
unchanged, and otherwise renders and deploys a complete replacement site.

Published reports are repository-based only. `charts --view page` and
`charts --view reference` are excluded because chart-value notes can embed
operator commands such as `oc get pvc`; `check_public_reports.py` fails the
publish if any cluster command reaches the site.

## Local preview

From a `moc-env` checkout at the selected ref:

```sh
export MOC_ENV_REDACTION_KEY="$(openssl rand -hex 32)"
uv run --locked python tools/render_public_reports.py /path/to/reports.yml \
  --output /tmp/moc-env-site --html --verbose
uv run --locked python tools/check_redaction.py /tmp/moc-env-site
```

Pass `--ref oac-apps=<sha> --ref oac-infra=<sha>` to pin sources. Without them,
the commands read each repository's default branch.
