# Site Structure

## Key Files & Directories

- `_config.yaml`: Jekyll site configuration. Defines site title, description, URL, `minima` remote theme, active plugins (`jekyll-remote-theme`, `jekyll-seo-tag`, `jekyll-sitemap`), social links, empty `projects`/`writings` collections for future use, Sass deprecation options, and exclusions for agent-only documents.
- `_sass/minima/custom-styles.scss`: Custom styling hooked into Minima 3's SCSS pipeline. Renders the page as a sepia/brown "sheet of paper" (`.page-content > .wrapper`) on a tan desk, with a serif body, small-caps sans section labels, and light/dark palettes defined as CSS custom properties in `:root`. Includes mobile (full-bleed sheet) and print rules.
- `index.md`: The primary landing page (`layout: home`). Contains the `.hero` block (status indicator, lead line, bio, social pills), experience timeline, education with honors badges, and technical toolkit skill tags.
- `AGENTS.md`: Entrypoint instruction file for AI agents, redirecting to `CLAUDE.md`.
- `CLAUDE.md`: Working instructions, conventions, and reminders for agent workflows.
- `.agent-memory/`: Persistent memory notes and context for AI agents working in this repository.

## Content Sections in `index.md`
1. Header / Bio: Brief intro and profile links (GitHub, LinkedIn, Email).
2. Experience: Reverse chronological career history with technical achievements.
3. Education: Degree programs and institutions.
3a. Publications: Peer-reviewed papers (`ul.experience-list.publication-list`, no logo column, so `.publication-list` resets the left margin). Added 2026-12-20 with the SPIE 2025 paper.
4. Commented Templates: Commented HTML block for future "Key Projects" and "Technical Writeup" additions.
5. Technical Toolkit: Core programming languages and frameworks.
