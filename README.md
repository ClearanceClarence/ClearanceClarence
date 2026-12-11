# Full-Stack Developer

PHP · JavaScript/TypeScript · C#/.NET · MySQL/MariaDB · WordPress · Desktop apps and developer tooling

I'm a full-stack developer based in Norway with more than nine years of professional experience. Most of that time was spent in agency settings, building client-facing solutions, integrations, dashboards, SSO flows, and custom WordPress plugins, plus a few years as a freelance web developer before that.

Outside of client work, I build complete systems from the ground up: a disk space visualizer, a database administration tool, a CMS, a local web stack, WordPress developer plugins, and npm libraries. I do it to understand fundamentals, performance tradeoffs, and architectural decisions firsthand, and because I like shipping tools that other people actually use.

I publish software as **CC Software** ([ClearanceClarence-Software](https://github.com/ClearanceClarence-Software)). In game modding I'm known as ClearanceClarence, with 114+ published mods and around 9.4 million unique downloads on [Nexus Mods](https://www.nexusmods.com/profile/ClearanceClarence).

I favor clean architecture, minimal dependencies where they improve the code, and shipping things that work.

---

## Desktop Apps (C# / .NET / Avalonia)

### SpaceSharp
A disk space visualizer for Windows in the style of SpaceMonger, written in C# with Avalonia on .NET 10. It scans a drive or folder and renders usage as an interactive treemap so large files and directories stand out at a glance.

- Interactive nested treemap of disk usage
- Multiple color palettes with light and dark mode
- Distributed as a portable single executable, plus Setup.exe and MSI installers with auto-update via Velopack
- Signed release builds
- MIT licensed

Repository: [https://github.com/ClearanceClarence/SpaceSharp](https://github.com/SpaceSharpApp/SpaceSharp)

### Modern XAMPP Control Panel
A replacement for the stock XAMPP Control Panel, built with Avalonia 12 on .NET. It keeps the layout people already know and modernizes everything around it.

- Start, stop, and monitor XAMPP services from a familiar layout
- Live log viewer
- A single elevation prompt through a small helper process instead of repeated UAC dialogs
- Crash reports and in-app self-update
- xUnit test project that runs in CI and in the release script
- Shares its .editorconfig ruleset and coding standards with SpaceSharp

Repository: https://github.com/ClearanceClarence-Software/Modern-XAMPP-Control-Panel

### AMPLE (in development)
My own local web stack for Windows: Apache, MariaDB, PHP, Ledger, Environment. The goal is a setup that is much simpler than XAMPP and better suited to working on several projects at once.

- Multiple PHP and MariaDB versions installed and managed side by side
- Per-project PHP version with its own php.ini, or the global one
- Ships with Ledger as the database tool, with phpMyAdmin available as a switchable alternative
- Components downloaded on first run, with an offline bundle as an option

Repository: https://github.com/ClearanceClarence-Software/AMPLE

---

## Web Applications (PHP / JavaScript)

### Ledger
A phpMyAdmin alternative written in plain PHP and vanilla JavaScript, with no external dependencies apart from an MIT-licensed QR generator used for 2FA. Drop the folder into a web root, run the three-step installer, and start managing databases.

- SQL editor with a hand-built tokenizer and context-aware autocomplete (understands `FROM`, `JOIN`, and table aliases)
- Inline cell editing over AJAX, no page reloads
- Cross-table search across an entire database
- Interactive SVG ER diagrams with crow's foot notation, drag positioning, auto-layout, and per-database persistence
- Full CRUD for views, triggers, stored routines, and scheduled events
- Live process list with auto-refresh, query-time coloring, and one-click kill
- Query history with error capture and full PDO error details
- Index management with composite key support
- phpMyAdmin-compatible SQL exports (tables → data → indexes → constraints)
- 20 built-in themes plus a custom theme API
- Layered security: bcrypt, TOTP 2FA, CSRF protection, IP whitelisting, brute-force lockout, read-only mode, and query audit logging
- Docker support

Repository: https://github.com/ClearanceClarence/Ledger

### VoidForge CMS
A lightweight, WordPress-style CMS in plain PHP. No framework, no Composer, no dependencies.

- Roughly 350 KB footprint; sub-50 ms page loads without caching
- Plugin architecture with WordPress-style hooks
- 14+ custom field types, including repeaters and groups
- Drag-and-drop menu builder and post revisions with diff comparison
- Dark and light admin themes
- Bulk actions, quick edit, and a REST API for headless use
- Role-based access control

Repository: https://github.com/ClearanceClarence/VoidForge-CMS

### Kindle Weather Norway
A small PHP server that turns an old Kindle into an always-on information display. The Kindle fetches a rendered image on a schedule, so there is nothing to install on the device beyond a simple fetch loop.

- Weather forecast screen designed for e-ink
- Bus departures from Entur and waste pickup dates
- Flight map with toggles for home and airports
- Optional rotation through screens on each refresh
- Norwegian and English interface, with a web admin panel for setup

Repository: https://github.com/ClearanceClarence/kindle-weather-norway

---

## WordPress

### Routemark
A REST API explorer that lives inside wp-admin. It lists the routes registered on a site and lets developers build and send requests without leaving WordPress. Available in the WordPress.org plugin directory, with Routemark Pro sold as a separate add-on through Freemius.

### Patchmark
Adds a review step to the "plugin already installed" upload screen. Before replacing an installed plugin with an uploaded zip, you can see what actually changed between the two versions. Available in the WordPress.org plugin directory.

Repository: https://github.com/ClearanceClarence-Software/Patchmark

### Unified Blocklist
A ground-up rebuild of an older plugin of mine that keeps comment and form keyword blocklists in sync across sites.

### WP_Query Cheat Sheet
A searchable reference site for every WP_Query parameter, with a playground for testing queries. Written from scratch and inspired by luetkemj's wp-query-ref. GPL v2.0.

---

## npm Packages (TypeScript)

### SeedForge
A seeded pseudo-random number generator for reproducible output: same seed, same sequence, every time. Published on npm as `seedforge-prng`.

Repository: https://github.com/ClearanceClarence/seedforge-prng

### qrforge
A zero-dependency TypeScript QR code encoder with styled SVG and PNG output that is verified to still scan.

- Scannability check on styled codes
- Payload helpers for common QR content types
- CLI
- React and Vue components

Repository: https://github.com/ClearanceClarence/qrforge
Playground: https://clearanceclarence.github.io/qrforge/

---

## Open Source Beyond My Own Repos

- **WordPress core:** patches and feature proposals through Trac and wordpress-develop (see above)
- **Avalonia:** bug fixing in the framework source
- **Game modding:** 114+ mods for Skyrim, Fallout, Starfield, and Cyberpunk 2077, including documentation, release notes, and collaboration with other modders and artists

---

## Tech Stack

**Backend:** PHP, C#/.NET, REST APIs, PDO, authentication and security (bcrypt, TOTP 2FA, CSRF, OAuth/SSO)

**Databases:** MySQL, MariaDB, SQLite, PostgreSQL

**Frontend:** JavaScript (vanilla, ES modules), TypeScript, React, Vite, SVG, Canvas 2D

**Desktop:** Avalonia, .NET 10, Velopack installers and auto-update, code signing, xUnit

**WordPress:** custom plugins, custom post types, ACF, SSO integrations, WooCommerce, WordPress.org plugin directory releases (SVN), Freemius

**Tooling:** Git, GitHub Actions, Docker, npm publishing, Linux, JetBrains Rider

**Also worked with:** C++, Java, Redscript

---

## How I Work

- Clear structure over clever abstractions
- Dependencies only where they make the code better
- Performance grounded in an understanding of the fundamentals
- Reproducibility and determinism where they add value
- Code that stays maintainable as the team grows, not just as traffic does
- Finished releases: installers, signed builds, auto-update, documentation, and a README that tells you what the thing does
- AI tools such as Claude Code are part of my workflow and I say so openly. They save time; the architecture, review, and responsibility for the result are mine

---

I'm currently open to full-stack and developer roles, including remote work. If you're building real systems and want to talk, feel free to reach out.
