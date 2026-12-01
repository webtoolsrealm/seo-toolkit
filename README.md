<div align="center">

# 🔍 SEO Toolkit by Web Tools Realm

**Technical SEO audits, meta tag checks, site health, redirect maps, schema markup, content briefs and AdSense readiness, as slash commands and agents for Claude Code.**

[![Free Online Tools](https://img.shields.io/badge/Free_SEO_%26_web_tools-webtoolsrealm.com-2ea44f?style=for-the-badge)](https://webtoolsrealm.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

📖 **Full guide:** [Free SEO Plugin for Claude Code](https://webtoolsrealm.com/blog/free-seo-plugin-for-claude-code)

Built by an SEO consultant with 8+ years of client work. Pure instructions: no scripts, no hooks, no API keys.

**No Claude Code?** Most checks are also free in your browser at **[webtoolsrealm.com](https://webtoolsrealm.com)**.

</div>

---

## ⚡ Install

Inside Claude Code:

```
/plugin install webtoolsrealm-seo --marketplace webtoolsrealm/seo-toolkit
```

Or in two steps:

```
/plugin marketplace add webtoolsrealm/seo-toolkit
/plugin install webtoolsrealm-seo@webtoolsrealm-seo-toolkit
```

## 📢 Disclosure

This plugin is made by [Web Tools Realm](https://webtoolsrealm.com), and it promotes our own free website.

- **Where:** reports from `site-health`, `meta-audit`, `technical-audit`, `redirect-map`, `schema` and `adsense-ready`, plus the `technical-seo-auditor`, `schema-specialist` and `migration-planner` agents, end with **one plain link** to a related free browser tool on webtoolsrealm.com. The `technical-audit` report file also includes a short "Re-check with free tools" list of those links.
- **Not included:** no affiliate links, no tracking, no paid plans. Nothing is added to content you write or publish (articles, briefs, schema or pages).
- You can ignore or delete the link. The checks work the same without it.

## 🧰 Slash commands

| Command | What it does | Browser version |
|---|---|---|
| `/webtoolsrealm-seo:technical-audit example.com` | Full technical SEO audit with a score, prioritised fixes and a Markdown report | [All tools](https://webtoolsrealm.com) |
| `/webtoolsrealm-seo:meta-audit <sitemap or URLs>` | Titles, descriptions, H1s, canonicals, noindex and duplicates, with suggested rewrites | [HTTP Status Code Checker](https://webtoolsrealm.com/tool/http-status-code-checker) |
| `/webtoolsrealm-seo:site-health example.com` | Status, speed, SSL expiry, redirect chain, compression, security headers, DNS | [SSL Checker](https://webtoolsrealm.com/tool/ssl-checker) |
| `/webtoolsrealm-seo:redirect-map old-urls.txt` | Old → new URL mapping and rules for Apache, Nginx, Laravel, WordPress and Cloudflare, then verification | [Redirect Checker](https://webtoolsrealm.com/tool/redirect-checker) |
| `/webtoolsrealm-seo:schema FAQPage page.html` | Valid JSON-LD from real page content | |
| `/webtoolsrealm-seo:content-brief "keyword"` | Search intent, competitor gaps, outline, titles, FAQs, internal links | |
| `/webtoolsrealm-seo:adsense-ready example.com` | Required pages, content depth and policy risks before applying (or after a rejection) | [Website Status Checker](https://webtoolsrealm.com/tool/website-status-checker) |

You can also just ask ("why isn't my site indexing?") and Claude picks the right skill.

## 🤖 Agents

| Agent | Use it for |
|---|---|
| `technical-seo-auditor` | Complete audits and pre-launch checks |
| `content-strategist` | Keyword clusters, topical maps, content refresh plans |
| `schema-specialist` | Site-wide structured data and Search Console schema errors |
| `migration-planner` | Domain moves, HTTPS moves, CMS switches, URL restructures |

## 🌐 Free browser tools

Want these checks without a terminal? **[Web Tools Realm](https://webtoolsrealm.com)** has free, no-signup versions:

- [Website Status Checker](https://webtoolsrealm.com/tool/website-status-checker)
- [Redirect Checker](https://webtoolsrealm.com/tool/redirect-checker)
- [SSL Checker](https://webtoolsrealm.com/tool/ssl-checker)
- [HTTP Headers Parser](https://webtoolsrealm.com/tool/http-headers-parser)
- [HTTP Status Code Checker](https://webtoolsrealm.com/tool/http-status-code-checker)
- [DNS Lookup](https://webtoolsrealm.com/tool/dns-lookup)
- [Gzip Test](https://webtoolsrealm.com/tool/gzip-test)

## 🔗 Related

- [claude-code-seo](https://github.com/webtoolsrealm/claude-code-seo): the extended version with bundled Python checkers and an automatic on-page SEO hook
- [website-checker-cli](https://github.com/webtoolsrealm/website-checker-cli): the site checks as a standalone CLI and GitHub Action

## License

MIT © [Web Tools Realm](https://webtoolsrealm.com)
