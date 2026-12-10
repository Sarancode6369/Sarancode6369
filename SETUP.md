# Saran V — GitHub Analytics workflow package

This package is intended for the profile repository:
https://github.com/Sarancode6369

## Files

- `.github/workflows/update-analytics.yml`
  Generates three SVG cards every day and when manually triggered:
  - `profile/stats.svg`
  - `profile/top-langs.svg`
  - `profile/trophy.svg`
- `profile/analytics-readme-snippet.html`
  Shows the three local image paths to use in the existing README.

## Install

1. Open https://github.com/Sarancode6369
2. Open the repository that contains the profile README.
3. Upload/copy `.github/workflows/update-analytics.yml` into the same path in that repository.
4. Keep the `profile/` folder. The workflow creates it if it does not exist.
5. In the repository, open Settings -> Secrets and variables -> Actions.
6. Add a repository secret:
   - Name: `PROFILE_STATS_TOKEN`
   - Value: a GitHub Personal Access Token (classic) with `read:user` and
     `public_repo` scopes for public profile statistics.
7. Open Settings -> Actions -> General -> Workflow permissions and enable
   "Read and write permissions".
8. Open Actions -> Update GitHub Analytics -> Run workflow.
9. After the workflow succeeds, confirm the three SVG files exist in `profile/`.

## README changes — only three image sources

In the existing README, change ONLY the `src` value for the GitHub Stats,
Top Languages, and Trophies image tags:

- Stats: `./profile/stats.svg`
- Top languages: `./profile/top-langs.svg`
- Trophies: `./profile/trophy.svg`

Do not replace the whole analytics section. Preserve your existing `<a>` tags,
`<img>` dimensions, alignment, spacing, alt text, heading, colors, streak card,
and activity graph.

The workflow does not generate the streak card or activity graph. Leave those
two existing image URLs unchanged.

## Important

- Never put the personal access token in README.md or commit it to the repo.
- The first workflow run creates the SVG files; they are not included in this
  package because they must be generated using your GitHub account token.
- Scheduled GitHub Actions may be delayed by GitHub. Use `workflow_dispatch`
  to run it immediately.
