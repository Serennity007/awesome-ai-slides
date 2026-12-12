# Contributing

Thanks for helping keep this list useful. It is curated, not exhaustive — a small number of checked entries beats a wall of links.

## Adding an entry

Open a pull request that adds one row to the right table in **both** `README.md` and `README.zh-CN.md` (English and Chinese must match), plus one row per new external URL in `link-check.tsv`.

Each entry needs:

1. **A working public link.** No login walls, no invite-only waitlists, no "DM me for access". Test it yourself before opening the PR. For GitHub projects, the repository must be public.
2. **A one-line description** of what the tool actually does — no marketing copy, no feature lists, at most 30 words.
3. **A free-tier signal**, exactly one of: `free`, `limited`, `paid`, `unknown`. Read the official pricing page; do not guess.
4. **A form factor**, such as `Web app`, `Google Slides add-in`, `PowerPoint add-in`, `OSS CLI`, `OSS library`, `OSS self-hosted`, `Agent skill`.
5. **OSS labeling.** Open-source projects must link to their GitHub repository and include `OSS` in the Form column.

Optional: a note in the PR explaining why the entry helps someone who needs a deck in 30 minutes. "It is popular" is not a reason.

## What we do not accept

- Paid placement, sponsored entries, affiliate or referral links, or anything where you benefit from the click.
- Star-buying, vote manipulation, "growth hacking" submissions or fake product pages.
- Pirated, cracked or account-sharing tools; "we do it for you" agencies; services that ask for account passwords.
- Duplicate entries or the same tool in more than one category without a real reason.
- Tools whose only public page is a landing page with no product behind it.

## Review process

Maintainers check every PR, usually within a week:

1. **Link check.** `curl -sS -L -o NUL -w "%{http_code}"` for websites; `gh api repos/<owner>/<repo>` for GitHub projects. Links returning 404, or domains that no longer resolve, are rejected.
2. **Official-source check.** Features, free-tier status and form factor must be traceable to the vendor's own page. We do not use third-party review sites as the source of record.
3. **Bot-blocked sites.** If a site returns 403 to scripts but works in a browser, the PR must say so and include a second official URL we can verify (help center or status page). The `link-check.tsv` method column gets a note.
4. **Language check.** English and Chinese rows are compared; a mismatched link or category is sent back.
5. **Re-check.** The whole list is re-checked periodically; dead entries are removed rather than hidden, and the `updated` badge date is bumped.

## Reporting a broken link

Open an issue with the entry name, the URL and the HTTP status or error you saw. If you can, include a replacement link. Do not edit the entry to point at a mirror or a shortened URL.

## Style

- Keep descriptions factual and short. Avoid "revolutionary", "game-changing", "unleash", "supercharge".
- Do not reorder unrelated rows in a PR; keep the diff focused.
- Use the tool's own name for the link text, with the Chinese name in parentheses when it is commonly used.
