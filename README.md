# 📰 FreshRSS Bangla

**Your own Bangla news reader — 5 live-checked feeds, self-hosted, Dhaka timezone.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

## ✨ Features

- `bangla-feeds.opml` — 5 Bangla/world news feeds, ready to import: Prothom Alo, BBC Bangla, The Daily Star, Al Jazeera, BBC News.

- `docker-compose.yml` — runs on http://localhost:8080, timezone Asia/Dhaka, auto-refresh twice an hour.

## 📁 What's inside

| File | What it is |
| --- | --- |
| `docker-compose.yml` | FreshRSS, port 8080, Asia/Dhaka timezone, auto-refresh twice an hour |
| `bangla-feeds.opml` | 5 live-checked Bangla/world news feeds, ready to import |

## 🚀 How to use

```bash
docker compose up -d
```

Open http://localhost:8080, finish the setup wizard, then Subscription management → Import → choose `bangla-feeds.opml`.

## ⚠️ Honest limits

- Every feed in the OPML was live-checked (each returned HTTP 200 + real RSS XML). Feeds that failed the check are **not** included as working feeds — Jugantor,
 Somoy TV, Jamuna TV and Kaler Kantho returned Cloudflare 403 from here; Dhaka Tribune and NTV returned 404; bdnews24's `/rss` path returned an HTML page, not a
 feed. They are noted as unverified in the OPML comments.

- A feed can still go offline later — if one stops updating, remove it and check the site for a new feed address.

## 🇧🇩 বাংলা

**ফ্রেশআরএসএস বাংলা — নিজের বাংলা নিউজ রিডার।**

- ৫টা যাচাই করা ফিড এক ক্লিকে ইম্পোর্ট করা যায় (OPML ফাইল)
- ডকার দিয়ে এক কমান্ডে চালু হয় — http://localhost:8080
- ঢাকা টাইমজোনে চলে, আধা ঘণ্টায় দুইবার নিজে নিজে খবর টানে

## 🔗 Related repos

Part of the Bangla news/RSS cluster. **[newsnow-bangla](https://github.com/tunnabri-ops/newsnow-bangla) is the flagship** — the main reader of the cluster. The other repos are the self-hosted feed tools and bridges that supply feeds to a reader.

- [newsnow-bangla](https://github.com/tunnabri-ops/newsnow-bangla) — **flagship reader**: 4 Bangla news sources in one page
- [rss-bangla](https://github.com/tunnabri-ops/rss-bangla) — mobile-first RSS reader page with 5 feeds
- [miniflux-bangla](https://github.com/tunnabri-ops/miniflux-bangla) — self-hosted Miniflux reader with 5 verified Bangla feeds (Docker)
- [freshrss-bangla](https://github.com/tunnabri-ops/freshrss-bangla) — this repo: self-hosted FreshRSS reader with 5 verified Bangla feeds (Docker)
- [newsblur-bangla](https://github.com/tunnabri-ops/newsblur-bangla) — self-hosted NewsBlur reader with 5 verified Bangla feeds (Docker)
- [rsshub-bangla](https://github.com/tunnabri-ops/rsshub-bangla) — self-hosted RSSHub server that turns sites without RSS into feeds
- [rss-bridge-bangla](https://github.com/tunnabri-ops/rss-bridge-bangla) — self-hosted RSS-Bridge server that makes feeds for Bangla sites that publish none

How the cluster fits together: **newsnow-bangla** is the reader; **miniflux-bangla**, **freshrss-bangla** and **newsblur-bangla** are self-hosted readers you can run yourself; **rsshub-bangla** and **rss-bridge-bangla** create feeds for sites that don't publish RSS, and those feeds can be read in any of the readers above.

## 📄 License

MIT — use it however you like.
