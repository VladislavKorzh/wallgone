---
name: wallgone
description: Make Wallgone links, which open a web page in another language translated for the reader with its layout and photos, and read the account's links and usage. Use when the user shares, cites or sends people a page in a language their readers don't read (a newsletter issue, a post, a message, a list of sources), asks for "translated links" or "Wallgone links", or asks how their links did or how many translated pages are left this month.
license: MIT
metadata:
  version: "1.0.0"
  homepage: "https://wallgone.com/docs/ai"
---

# Wallgone

A Wallgone link opens the original page translated into the reader's language: the page itself, with its layout and photos, and a bar on top with the account's name on Pro and Premium. It works on sites that Google Translate can't open: pages behind bot checks, and on Pro and Premium, pages only for local visitors. Readers install nothing.

Use it in place of the original address wherever people will read a foreign-language page: put the link in the newsletter, post or message, not the original.

## Two ways in

Both need Starter, Pro or Premium; a Free account gets `not_in_plan`.

1. **MCP tools.** If tools named `make_links`, `list_links`, `get_account` and `load_ahead` are available, the Wallgone MCP server is connected (`https://wallgone.com/mcp`). Use them, and skip the API below.
2. **The API.** Otherwise call `https://wallgone.com/v1` with an API key from Dashboard → Developers, in `WALLGONE_API_KEY`. If the variable isn't set, ask the user for a key, or suggest connecting the MCP server instead (Claude, ChatGPT and Cursor sign in to it without a key). Never print the key or put it in files that get committed.

## Making links

Ask for, or work out from context, the reader language: a code such as `en`, `uk`, `es`, `de`, `pt-BR`, `zh-Hant`. Every plan includes every language. Make all the links for one piece of writing in one call: up to 500 addresses at once.

MCP:

```
make_links({ "urls": ["https://www3.nhk.or.jp/news/html/…", "https://tuoitre.vn/…"], "lang": "en" })
```

API:

```bash
curl -s https://wallgone.com/v1/links/bulk \
  -H "Authorization: Bearer $WALLGONE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lang": "en", "links": ["https://www3.nhk.or.jp/news/html/…", "https://tuoitre.vn/…"]}'
```

Each result is made (`link`, `short_link`) or failed (`error`, `message`); one failure doesn't stop the others. For a single page, `POST /v1/links` with `{"url", "lang"}` answers `{"link", "short_link"}`.

- Put the `short_link` (`https://wallgone.link/Ab3xY9k`) where people read, and the long `link` where the address itself should show which page it is.
- Making a link is free, and the same page, language and country give the same link every time, so making it again is safe.
- `country` (two letters, such as `jp`) opens the page through home connections in that country, for sites that refuse foreign visitors. It needs Pro or Premium (`local` in the account's features); on other plans it is ignored, and the MCP tool says so in `note`. Leave it out unless a page is known to block foreign visitors.
- Only full public addresses work (`https://…`). A page Google lists as dangerous gets `unsafe_url`: tell the user, don't retry.

## What counts and what it costs

A page counts toward the monthly quota when someone opens its link: one address in one language, once a day, phone and desktop together. Making links counts nothing. Once the month's pages are used up, new pages open untranslated until the next month. Before a large batch, check what's left: `get_account` (or `GET /v1/account`) gives `pages`, `quota` and `pages_left`, and `null` means no cap.

## Reading results

- `list_links` (or `GET /v1/links?q=&sort=&dir=&limit=&offset=`) lists the account's links with the last 30 days: `opens`, `pages` (counted toward the quota), `failed` (views that fell back to the original page) and `last_opened`. `query`/`q` matches part of the address; `sort` is `opens`, `pages`, `failed`, `last`, `page`, `lang` or `source`.
- `get_account` (or `GET /v1/account`) gives the plan, the usage, the link name in every link, the languages in the bar's menu and the features: `api`, `bulk`, `brand`, `local`, `warm`, `domain_rules`, `reports`.

## Loading ahead (Pro and Premium)

On Pro and Premium, pages of new links are loaded and translated before anyone opens them, up to the plan's pages a month (1,000 on Pro, 3,000 on Premium); past that, use `load_ahead` before sending. `load_ahead` (or `POST /v1/warm {"url"}`) loads a page again shortly before sending a link made earlier: the copy lasts 24 hours. It doesn't count toward the quota. Other plans get `not_in_plan`; that's fine, skip it.

## Errors

Every error has a code and a sentence written for people (`{"error": "bad_lang", "message": "Choose the language readers should get, like en or pt-BR."}`). Show the user the sentence, fix the request if the sentence says how (a missing `https://`, a language code), and don't loop on the same error. `401 unauthorized`: the key is missing, wrong or revoked. `403 inactive`: the account is suspended, so tell the user to write to support@wallgone.com. `403 not_in_plan`: the plan doesn't include this; the API and MCP need Starter, Pro or Premium. Full list: https://wallgone.com/docs/errors

## Don't

- Don't make links for pages in the reader's own language: they don't need translating.
- Don’t open the translated link to check it: a reader’s open is what counts a page.
- Don't put the API key in a web page or the user's text; links carry no key.
