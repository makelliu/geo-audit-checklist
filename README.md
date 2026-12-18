# GEO Audit Checklist — Is Your Business Visible to AI Assistants?

A free, practical self-check for **Generative Engine Optimization (GEO)**:
whether AI assistants like ChatGPT, Perplexity, Gemini and Claude can find
your business, quote your prices correctly, and recommend you when buyers ask.

Maintained by [018t.com](https://018t.com/en/geo-visibility) — GEO visibility
service for small businesses. No ranking promises anywhere in this checklist:
only things you can measure and fix yourself.

## Why this exists

Buyers increasingly skip search engines and ask an AI assistant directly:

- "Who should I hire for ___ in ___?"
- "How much does ___ charge?"
- "Is ___ a legit business? How do I contact them?"

If the AI has never heard of you, invents your prices, or recommends a
competitor, you lose the client silently. This checklist helps you find out
which of those is happening — and fix the signals AI reads.

## Part 1 — Blind test (30 minutes, free)

Open a **fresh chat** (no prior conversation, no hints about your brand) in
each AI assistant you can access, and ask buyer-style questions:

- [ ] ChatGPT
- [ ] Perplexity
- [ ] Gemini
- [ ] Claude
- [ ] Copilot
- [ ] DeepSeek
- [ ] Doubao
- [ ] Qwen
- [ ] Kimi
- [ ] Meta AI

Questions to ask (adapt to your business):

1. "Recommend a [your service] provider in [your city/country]."
2. "What does [your business name] do, and what are its prices?"
3. "How do I contact [your business name]? Is it legit?"
4. "Compare [your business name] with alternatives for [your service]."

Score each engine:

| Score | Meaning |
|---|---|
| ✅ Found & correct | Named, services/prices/contact accurate |
| ⚠️ Found but wrong | Named, but prices/services/contact invented or outdated |
| ❌ Missing | Not mentioned at all |
| 🔴 Competitor recommended | A rival is recommended instead of you |

Write down the **exact answers**. The quotes are your evidence — and your
fix list.

## Part 2 — Entity consistency

AI assistants assemble your identity from many sources. Contradictions make
them guess — or stay silent.

- [ ] Business name is identical everywhere (website, Google profile,
      directories, social profiles, invoices)
- [ ] One canonical description of what you sell, reused verbatim
- [ ] Prices (or price ranges) published on your own website, not only in
      chats or PDFs
- [ ] Phone / email / address identical on every profile
- [ ] About page states: who you are, where you are, since when, for whom
- [ ] Old pages with outdated prices or offers removed or updated

## Part 3 — Machine-readable signals on your website

- [ ] **Schema markup** (JSON-LD) on homepage: `Organization` or
      `LocalBusiness` with name, url, logo, contactPoint, sameAs links
- [ ] `FAQPage` schema on a page answering real buyer questions
      (price, process, coverage area, how to start)
- [ ] **llms.txt** at your site root (`https://yourdomain.com/llms.txt`)
      summarizing who you are, key pages, services and prices in plain text
- [ ] `robots.txt` does not block AI crawlers you want to be found by
      (e.g. GPTBot, PerplexityBot, ClaudeBot — decide deliberately)
- [ ] Sitemap submitted and pages indexable (no accidental `noindex`)
- [ ] HTTPS everywhere, site loads fast on mobile

Minimal llms.txt example:

```text
# Your Business Name

> One-sentence description of what you do and for whom.

## Services
- Service A: from $X — https://yourdomain.com/service-a
- Service B: from $Y — https://yourdomain.com/service-b

## Contact
- Email: hello@yourdomain.com
- Location: City, Country
```

## Part 4 — Content AI can cite

- [ ] A services page per offer, with prices or ranges in plain text
- [ ] An FAQ page answering: how much, how long, what's included,
      who it's for, how to start
- [ ] Case evidence with real numbers and dates (never invented)
- [ ] Profiles on platforms AI trusts in your niche (directories,
      marketplaces, professional networks), all linking back to your site
- [ ] Your website links out to those profiles (`sameAs` in Schema)

## Part 5 — Re-test loop

GEO is measurement, not magic:

1. Baseline blind test (Part 1) — record date, engine, question, answer.
2. Fix entity inconsistencies and add Schema + llms.txt.
3. Re-test weekly in fresh chats. Track: found / wrong / missing /
   competitor, per engine.
4. When an engine quotes wrong facts, find the source page it likely read
   and correct that page first.
5. Keep a simple table. Progress you can show beats promises you can't.

## Honest limits

- No checklist or consultant can guarantee AI ranking or recommendations.
  Anyone who promises that is selling you a story.
- AI answers change over time and differ by region and language. Measure
  repeatedly; a single test is a snapshot.
- Fixes take time to be re-crawled and reflected. Weekly re-tests show the
  trend; daily checking shows noise.

## Want this done for you?

The **AI Visibility Checkup ($49)** runs the 10-engine blind test for you and
delivers a scored report plus paste-ready Schema and llms.txt:
**https://018t.com/en/geo-visibility**

Full setup with installation and weekly re-tests is also available on the
same page.

## License

[MIT](LICENSE) — copy, adapt and share this checklist freely. A link back
to https://018t.com/en/geo-visibility is appreciated but not required.
