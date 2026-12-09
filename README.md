# my-ai-wp-workflows

Step-by-step SOPs for delivering WordPress sites with an AI coding assistant, plus the standing instructions that make the assistant follow them.

## Who it's for

Developers and small studios who build custom WordPress sites and want a repeatable, reviewable process instead of ad-hoc prompting. It is how I work on builds at [UnbrandedCode](https://unbrandedcode.com), published so you can copy, adapt or argue with it.

## What's inside

| # | SOP | Use when |
|---|-----|----------|
| 01 | [HTML to WordPress theme conversion](sop-library/01-html-to-wordpress-conversion.md) | A finished static HTML design has to ship as a custom theme |
| 02 | [App-like theme blueprint](sop-library/02-ai-wordpress-app-theme-blueprint.md) | Data-driven site with one editor role, minimal admin, dark mode |
| 03 | [MCP setup for WordPress](sop-library/03-mcp-setup-wordpress.md) | Connecting Claude or an IDE agent to a local, staging or client site |
| 04 | [Performance playbook (Bricks + FlyingPress)](sop-library/04-wordpress-pagespeed-playbook.md) | Checking and tuning a Bricks site's loading behaviour |

Start with [`sop-library/00-README.md`](sop-library/00-README.md) if you are unsure which one applies.

## How it works

[`CLAUDE.md`](CLAUDE.md) tells the assistant to read the matching SOP before writing any code, follow it step by step, and finish by reporting which items of the SOP's **Definition of Done** checklist are ticked.

Rules that apply to every task:

- Escape on output, sanitize on input, nonce and capability check on every state-changing request.
- Staging before production. Nothing runs live until it has passed on staging.
- No secrets in code, docs or config examples.
- Items tagged `VERIFY` depend on vendor hooks or package names that change, so the assistant must check them against current docs and say what it checked.

## Using it

1. Copy `sop-library/` and `CLAUDE.md` into your project, or add this repo as a submodule.
2. Replace the `acme_` placeholder prefix with your project prefix.
3. Ask the assistant for the task. It reads the SOP first.

## License

[MIT](LICENSE)
