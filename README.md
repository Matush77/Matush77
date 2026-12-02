### Hi, I'm Matúš 👋

I build internal tools and automations that real people use every day.

For 7+ years I've worked in credit and insolvency operations, where a wrong number has financial and legal consequences. Along the way I started automating my own team's work: scraping, document pipelines, desktop apps and browser tools for non-technical colleagues. Today I build with **Claude Code** and **Codex**. I write the spec, review and test the generated code, debug it and ship it. AI speeds up the typing. The design and the quality are my responsibility.

📍 Ostrava, Czech Republic · open to remote work · 🇬🇧 English · 🇸🇰 Slovak · 🇨🇿 Czech (all C2)

---

### 🔧 Featured projects

**[SafePaste AI](https://github.com/Matush77/SafePaste-AI)**: Chrome extension that redacts personal data and secrets *locally* before you paste text into ChatGPT, Gemini or Claude.
- Published on the [Chrome Web Store](https://chromewebstore.google.com/detail/safepaste-ai/hdanpcbbkfekljbeephdkmkfonaojbdk) after passing store review
- Detects API keys, emails, phone numbers, IBANs, card numbers, government IDs and names, using checksums, the gitleaks rule set and an optional on-device NER model (ONNX, SHA-256-verified download)
- Fails closed: if redaction can't be inserted, the paste is blocked and the original never gets through
- Unit tests (Vitest), e2e tests (Playwright), a labelled evaluation set that measures detection quality, and CI

**[KHG Poradenství](https://github.com/Matush77/KHG-poradenstvi)**: production website for a psychotherapy practice → [khgporadenstvi.cz](https://khgporadenstvi.cz)
- Plain HTML/CSS/JS with no framework, plus a custom booking system (PHP + SQLite) with Stripe payments, Google Calendar/Meet and e-mail confirmations
- Self-scoring quizzes that run fully in the browser, a blog, SEO with JSON-LD, accessibility and performance work
- CI runs site checks and booking tests on every push

**Internal tools at work** (private, company data):
- **Portal-to-document automation** (Python): scrapes a company portal and fills pre-made documents. Now the main daily tool of two colleagues, and makes document prep 1.5–2× faster
- **Insolvency register (ISIR) pipeline** (Python): parses court documents, matches records by identifier and outputs checked tables. It raised my own output from ~7 to 30+ processed forms a day
- One-click copy tools, Tkinter desktop helpers, bookmarklets, and bulk PDF/XLSX processing

---

### 🧰 Tools I use

`Python` · `pandas` · `openpyxl` · `JavaScript` · `HTML/CSS` · `Chrome Extensions (MV3)` · `REST APIs` · `LLM APIs` · `PHP` · `SQLite` · `SQL (basics)` · `Git` · `GitHub Actions` · `Salesforce / CRM / ticketing`

AI-assisted engineering: **Claude Code**, **Codex**, LLM API integrations

---

📫 [hricikmatus@gmail.com](mailto:hricikmatus@gmail.com)
