# Navandesh — GitHub Organization Profile

This repository is the **`.github`** repository for the Navandesh GitHub organization.

The public organization profile is rendered from:

```
.github/profile/README.md
```

> Do not confuse this file with the profile. This root README is documentation for maintainers only.

## Structure

```text
.github/
├── profile/
│   └── README.md                  # ← Public org profile (GitHub renders this)
├── assets/
│   ├── navandesh-logo.svg         # Logo — for dark backgrounds
│   ├── navandesh-logo-light.svg   # Logo — for light backgrounds
│   ├── navandesh-banner.svg       # Hero banner (1280×420)
│   ├── navandesh-social-preview.svg # Social preview (1280×640)
│   └── icons/
│       ├── software.svg
│       ├── web.svg
│       ├── ai.svg
│       ├── automation.svg
│       ├── product.svg
│       └── opensource.svg
└── README.md                      # This file — maintainer docs
```

## How to use

1. Create a repository named exactly `.github` under the `Navandesh` organization.
2. Copy this whole folder into it (so the repo contains `profile/README.md` and `assets/`).
3. Commit to the default branch.
4. Visit https://github.com/Navandesh — GitHub will render `profile/README.md` as the org profile.

## Editing rules

- **Never invent** project names, repos, customers, users, metrics, stars, or achievements.
- **Only verified links:** GitHub org + repositories. Website / email / LinkedIn only when verified and live.
- **Assets:** Use relative paths from `profile/README.md` → `../assets/...`. Verify every referenced file exists.
- **Anchors:** Navigation uses GitHub anchor format: lowercase, spaces → `-`, punctuation removed. Test every link after editing headings.
- **No fake badges:** No stats, streaks, or trophy images.

## Placeholders / TODO (not shown publicly)

- [ ] Official website URL — add to Connect section only when deployed
- [ ] Contact email — add only when verified
- [ ] LinkedIn / other socials — add only when verified
- [ ] Real projects — add to Featured Projects only when repo exists
- [ ] CONTRIBUTING.md / Discussions — link only when file exists / feature enabled
- [ ] LICENSE — **intentionally omitted**. Do not add a LICENSE until Navandesh chooses one.

## Brand

**NAVANDESH — نواندیش**
*We engineer solutions for a better tomorrow.*

Colors: Midnight #0B1220 • Deep Navy #111C33 • Navy Surface #17243B • Electric Blue #3B82F6 • Cyan #22D3EE • Soft White #F8FAFC • Muted Gray #94A3B8 • Slate Border #26364F
