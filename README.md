# IndiGram — Instagram-inspired Social Network

**Tagline:** INDIAN CONNECT

IndiGram is a PHP 8.2 + MySQL/MariaDB social networking application inspired by familiar Instagram workflows. This repository contains the current consolidated source package and deployment instructions for shared PHP hosting (including InfinityFree, subject to its limits).

> This is an independent project. It is not affiliated with, endorsed by, or connected to Instagram or Meta.

## Stack

- PHP 8.2+
- MySQL / MariaDB
- HTML, CSS and vanilla JavaScript
- PWA manifest + service worker
- No Node.js build step or Composer dependency required by the current source

## Included functionality

- Account registration, login, email OTP verification and password reset
- Owner/admin console, user approvals, account moderation and verification applications
- Coloured verification badge system and profile badge display
- Public/private profiles, follow/unfollow and follow requests
- Posts, media uploads, likes, comments, saves, hashtags and mentions
- Stories with expiry, story views/reactions and profile story access
- IndiGram Cine vertical video feed, likes, comments, views, creator profile Cine tab
- Global public Cine discovery: public creators' published videos are discoverable by signed-in users; followed creators are prioritised
- Home feed with followed-first discovery ordering
- Direct messaging and notification foundations/pages
- Explore/search, creator/business profile fields and creator dashboard
- Responsive desktop/mobile UI and PWA install support
- Remember-me session support (requires the included migration)

## Important Cine visibility update

New Cine uploads default to **Public** (the creator can still choose Followers). The one-time SQL file `htdocs/database/cine_public_discovery_backfill.sql` changes previously published Cine rows from `followers` to `public` only for active public accounts. Private accounts are not changed.

Run that SQL only after the core Phase 3 tables exist. Back up the database first.

## Repository layout

```text
.
├── README.md
├── .gitignore
└── htdocs/
    ├── index.php
    ├── login.php
    ├── register.php
    ├── feed.php
    ├── cine.php
    ├── stories.php
    ├── messages.php
    ├── profile.php
    ├── admin/
    ├── app/
    ├── assets/
    ├── config/
    ├── database/
    ├── storage/
    └── uploads/
```

## Installation — shared PHP hosting

### 1. Requirements

- PHP 8.2 or later
- MySQL/MariaDB database
- PHP extensions: `pdo_mysql`, `fileinfo`, `mbstring`, `json`, `openssl`, `session`
- HTTPS enabled
- Writable `htdocs/uploads/phase3/` and `htdocs/storage/` directories

On shared hosting, set the website document root to the `htdocs/` directory. If the host already provides `htdocs` as the document root, upload the *contents* of this repository's `htdocs/` folder there.

### 2. Create database and configure credentials

1. Create a MySQL database and database user in your hosting panel.
2. Copy `htdocs/config/database.php` and enter your own database host, database name, username and password. The GitHub package contains placeholders, not live credentials.
3. Review `htdocs/config/app.php`; set `base_url` to your full HTTPS site URL if relative redirects need an explicit base URL.
4. Copy/edit `htdocs/config/mail.php` only if email OTP delivery is required. Use a Gmail App Password (not your normal Gmail password). Keep this file private and out of Git.

### 3. Import database SQL in order

Take a database backup before importing. In phpMyAdmin, select the new IndiGram database and import:

1. `htdocs/database/schema.sql`
2. `htdocs/database/phase2_migration.sql`
3. `htdocs/database/phase3_final_migration.sql`
4. `htdocs/database/create_studio_media_migration.sql`
5. `htdocs/database/phase7a_moderation_verification.sql`
6. `htdocs/database/verification_badges_migration.sql` (safe duplicate table guard; import if not already present)
7. `htdocs/database/phase8_social_core_migration.sql`
8. `htdocs/database/phase10_messaging_notifications_migration.sql`
9. `htdocs/database/remember_me_migration.sql`
10. `htdocs/database/cine_public_discovery_backfill.sql` (one-time visibility backfill; only after all previous migrations)

`phase6_dashboard_notes.sql` is documentation/notes and is not a required schema migration.

If you are upgrading an existing IndiGram database, do not blindly import `schema.sql` over production data. Compare the migration history and take a full backup first. Existing installations may already have some of these tables.

### 4. Create the first owner/admin

1. Register your own account through the website and complete email verification.
2. Ensure the account is active.
3. In phpMyAdmin, find its numeric `users.id`.
4. Add that account to `admin_users` as the super admin:

```sql
INSERT INTO admin_users (user_id, role)
VALUES (YOUR_USER_ID, 'super_admin');
```

Replace `YOUR_USER_ID` with the numeric ID from your own users row. Do not add untrusted accounts as administrators.

### 5. Upload permissions and first login

- Ensure `htdocs/uploads/` and `htdocs/storage/` are writable by PHP (use the host's recommended permissions; avoid world-writable permissions).
- Confirm the `uploads/phase3/` folder can be created/written.
- Open your HTTPS domain and register/login.
- Configure SMTP in the owner console and send a test email.
- Test with at least two accounts: follow, public/private visibility, posts, Cine, stories, messages, comments and notifications.

### 6. PWA cache refresh

The service worker cache version is bumped in this release. After deployment:
- Close all IndiGram tabs.
- Reopen the HTTPS site and allow the new service worker to activate.
- If old files persist, clear the site's storage/cache in the browser and reopen the site.
- PWA install prompts are controlled by the browser and only appear when browser installability criteria are met. iOS uses the browser's Add to Home Screen flow.

## Security and release hygiene

- Never commit `config/database.php`, `config/mail.php`, `config/installed.lock`, uploaded media, private keys or real credentials.
- `.gitignore` excludes runtime uploads/storage and private config.
- Use HTTPS.
- Keep PHP error display disabled in production and review server error logs instead.
- Use unique, strong passwords and a dedicated mail app password.
- Rotate any credentials that were previously placed in a shared archive or repository.
- Keep regular database and uploaded-media backups.
- Review admin access and verification decisions carefully.

## Known limitations / production considerations

This is the current consolidated project build, not a claim of production-scale equivalence to Instagram.

- Video upload/playback is subject to the hosting provider's PHP upload limits, storage and bandwidth. Shared hosting is not a scalable video CDN/transcoding platform.
- Advanced video editing, adaptive streaming, large-scale recommendation ranking, live streaming infrastructure, real-time push delivery and payment/payout processing require additional services and implementation.
- Email OTP requires valid SMTP settings and successful host-side delivery.
- Browser PWA install prompts depend on browser support, HTTPS and installability checks.
- Third-party social login and external platform integrations are not included unless separately configured.
- No live production database/browser test is represented by this repository packaging step. Validate on staging before replacing a live installation.

## License

No license is granted by this repository unless a `LICENSE` file is added by the project owner. Add a license before accepting external contributions or redistributing the project.

## Contributing

Please open an issue with:
- PHP version and hosting environment
- Exact page/URL and steps to reproduce
- Expected vs actual result
- Relevant redacted PHP/server error log
- Screenshot where helpful

Never attach passwords, OTPs, session cookies, private user data or database dumps to public issues.
