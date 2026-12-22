# spl-discovery-full

Descriptor plus GitHub Actions and GitLab CI declarations that publish declared artifacts.

Test fixture for VariaMos SPL repository discovery (`POST /api/spl/v1/repository-discovery`)
and for deploying a derived product through GitHub Actions.

## Contents

| Path | Purpose |
| --- | --- |
| `.variamos/spl.json` | SPL descriptor: artifacts `shell`, `news`, `contact`; profiles **Basic site** (shell, news) and **Complete site** (all three). |
| `artifacts/*.html` | HTML fragments. `news` and `contact` depend on `shell`. |
| `.github/workflows/build.yml` | CI declaration read by repository discovery (manual trigger only). |
| `.github/workflows/variamos-deploy.yml` | VariaMos deployment workflow: publishes the tested build to GitHub Pages. |
| `.gitlab-ci.yml` | GitLab CI declaration read by repository discovery. |

## Deploying with VariaMos (GitHub Actions)

GitHub Pages is enabled with **Source: GitHub Actions**. Published site:
<https://tilininsano312.github.io/spl-discovery-full/>

1. **SPL Deployment → Deploy from GitHub / GitLab**: GitHub, static website,
   repository `https://github.com/TilinInsano312/spl-discovery-full`, branch `main`,
   public URL `https://tilininsano312.github.io/spl-discovery-full/`. Validate with a
   fine-grained token for this repository (Contents and Actions: read and write).
2. **Connect project**: this repository, ref `main`; choose a profile and the target.
3. In the Feature–Artifact Mapping link each selected feature to its artifact
   (Community Board → Shell, News → News, Contact → Contact). The mapping review
   suggests these links.
4. **1. Plan → 2. Derive and test → Deploy via GitHub Actions**, with the token again.

VariaMos pushes the tested build to `variamos/deploy/<target-id>` and runs
`variamos-deploy.yml` with that commit; the workflow checks `.variamos/release.json`
against the manifest and publishes the files without rebuilding them.
