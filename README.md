# .github

Default files for all repositories in the Rebrave/BasePulse GitHub organization.

## Contents

| File | Purpose |
| --- | --- |
| [`SECURITY.md`](SECURITY.md) | Security policy in Dutch and English. Reports go to security@rebrave.nl. GitHub shows this file in every repository that has no `SECURITY.md` of its own. |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) | Makes `@basepulse/engineering` the owner of this repository. |
| [`repo-defaults/LICENSE`](repo-defaults/LICENSE) | The standard proprietary license (Copyright Rebrave BV) for every repository without a license of its own. |
| [`.github/workflows/codeowners-check.yml`](.github/workflows/codeowners-check.yml) | Adds a warning to a pull request when `CODEOWNERS` or `LICENSE` is missing. The check always passes. It runs in every repository through an organization ruleset. |

## Good to know

- GitHub reads `CODEOWNERS` only from the repository itself. Every repository therefore needs its own `.github/CODEOWNERS` with `* @basepulse/engineering`.
- GitHub also reads `LICENSE` only from the repository itself. A repository without a license gets a copy of `repo-defaults/LICENSE`; an open-source project replaces it with its own license.
- Changes to `SECURITY.md` apply immediately to every repository without its own version.
- This repository must stay public for GitHub to use its default files.
