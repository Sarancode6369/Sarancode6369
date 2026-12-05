# Setup Guide – SARAN AI Robot Profile

> This guide is for you only. You can delete `SETUP.md` from the repository after setup.

## 1. Folder structure

```text
Sarancode6369/                       ← repository name must equal your username exactly
├── README.md
├── SETUP.md                         ← optional
├── assets/
│   ├── saran-ai-hero.svg            ← animated robot header (main asset)
│   ├── saran-ai-hero-static.png     ← static fallback render of the header
│   ├── saran-ai-avatar.svg          ← animated robot bust used in "About Me"
│   ├── saran-ai-divider.svg         ← animated section divider
│   └── saran-ai-footer.svg          ← animated footer
└── .github/
    └── workflows/
        └── snake.yml                ← contribution snake generator
```

The robot is hand-built as layered SVG with metallic gradients, rim lighting and glow, and animated with SVG animation (waving arm, blinking eyes, floating hover, pulsing core, typing speech bubble). GitHub cannot run Three.js or JavaScript in a README, and SVG animation is the lightest approach that still moves. The assets are self-hosted, so they cannot break because of a third-party service.

## 2. Create the profile repository

1. Sign in to GitHub as **Sarancode6369**.
2. Click **+ → New repository**.
3. **Repository name:** `Sarancode6369` (exact match, case-sensitive).
4. Visibility: **Public**.
5. Create the repository.

## 3. Upload the files

**Command line (recommended, keeps folders intact)**
```bash
git clone https://github.com/Sarancode6369/Sarancode6369.git
cd Sarancode6369
# copy README.md, assets/ and .github/ from this package into this folder, then:
git add .
git commit -m "Add SARAN AI robot profile README"
git push origin main
```

**Web upload**
1. Repository → **Add file → Upload files**.
2. Drag in `README.md` and the whole `assets` folder (GitHub keeps the folder), then commit.
3. Create the workflow separately: **Add file → Create new file**, type `.github/workflows/snake.yml` as the name (typing `/` creates folders), paste the YAML and commit.

Then open `https://github.com/Sarancode6369`.

## 4. Enable the contribution snake

1. Repository → **Settings → Actions → General → Workflow permissions**.
2. Choose **Read and write permissions** and **Save**.
3. **Actions** tab → **Generate Contribution Snake** → **Run workflow**.
4. When the run turns green, a branch called `output` holds `github-snake.svg` and `github-snake-dark.svg`.
5. Refresh your profile. It rebuilds daily.

## 5. TODO items before sharing

| Item | What to do |
|------|-----------|
| Project repository links | In `README.md`, replace `https://github.com/Sarancode6369?tab=repositories` in each project's "Repository" badge with the real repo URL, and change the badge text from `add_link` to `View`. |
| Certificates | Add verification links only if you have them. Issuers were not provided, so none are shown. |
| Private contributions | Profile → **Contribution settings → Private contributions** so streaks and graphs count private work. |

## 6. Customising the robot

All robot text lives in plain text inside `assets/saran-ai-hero.svg`. Open it in any editor and search for:

- `Hello! Welcome to Saran's Developer World.` (speech bubble; keep a similar length, or adjust the `textLength` value next to it)
- `SARAN AI` and `Your AI-powered coding companion.` (title block)
- `Java · Spring Boot · React · Python · MySQL` (stack chip)

Colour hex codes used throughout: `#00E5FF` cyan, `#3B82F6` blue, `#7C3AED` / `#A855F7` purple, `#0A0A0F` black.

**Optional: replace the SVG with a GIF.** If you prefer a GIF, record the SVG (open it in Chrome and screen-record, or use a tool like ScreenToGif), save it as `assets/saran-ai-hero.gif`, and change the header `<img src="assets/saran-ai-hero.svg">` in `README.md` to the `.gif` path. GIFs are larger and less sharp than the SVG, so keep the SVG unless you have a reason.

## 7. Troubleshooting

### Robot header not showing
| Symptom | Fix |
|---------|-----|
| Broken image icon | Check the path: files must be at `assets/saran-ai-hero.svg` in the repository root, with exactly that spelling and lower-case letters. |
| Image appears but does not move | Some mobile apps and email previews show SVGs as still images. This is normal. Use the static render by changing the `src` to `assets/saran-ai-hero-static.png`. |
| Text looks slightly different from the preview | SVG text uses the visitor's system fonts (a fallback stack is set). Layout is locked with `textLength`, so only the letter shapes vary. |
| Old image still shows after you update it | GitHub caches images. Hard refresh with `Ctrl + Shift + R`. |

### External services (stats, typing text, counter)
| Symptom | Fix |
|---------|-----|
| GitHub stats / top-languages card shows an error | The shared `github-readme-stats.vercel.app` server is sometimes rate-limited. Wait and refresh, or deploy your own copy from the `anuraghazra/github-readme-stats` repository and swap the domain in the two URLs. |
| Streak card blank | Open the image URL directly to read the error. Alternative host: `https://github-readme-streak-stats.herokuapp.com/?user=Sarancode6369`. |
| Activity graph blank | Refresh later or remove that block; the stats cards and snake already cover it. |
| Visitor counter fails | Replace with `https://api.visitorbadge.io/api/visitors?path=Sarancode6369&label=Profile%20Views&countColor=%237C3AED`. |
| Typing text missing | Try `https://readme-typing-svg.herokuapp.com` with the same parameters. |
| Skill icons missing | Check icon ids at skillicons.dev, or fall back to shields.io badges. |
| LinkedIn badge has no logo | Shields.io no longer ships the LinkedIn logo. The badge text still works. |

### Snake not showing
1. Open **Actions** and read the log of any red run.
2. A 403 / permission error means step 4.2 is missing (Read and write permissions).
3. Confirm the `output` branch exists with both SVG files.
4. Confirm the README URLs use `.../Sarancode6369/Sarancode6369/output/...`.

### Profile README not appearing on your profile
The repository must be public, named exactly `Sarancode6369`, with `README.md` at the root of the default branch.

## 8. Accuracy notes

- Personal details, skills, internship, projects, certificates and links come only from your brief. I did not add achievements or statistics.
- The robot "SARAN AI" is an illustrated mascot; the statuses on the header ("AI ASSISTANT: ONLINE") are decorative.
- Stat cards are generated live from your actual GitHub data, so a new account will look sparse until you have contributions.
