### Hi, I'm Matúš 👋

I build internal tools and automations that real people use every day.

For 7+ years I've worked in credit and insolvency operations, where a wrong number has financial and legal consequences. Along the way I started automating my own team's work: complaint letters, insolvency claims, replies to police requests. I build with **Claude Code** and **Codex**, and I write the spec, test and fix the code, and maintain the tools myself.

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

**Internal tools at work** (private repos, company data). Python desktop apps on locked-down Ubuntu work PCs, about 1,000 unit tests in total:
- **Complaint letter generator** (GTK 3): reads client data from saved portal pages, picks one of about 20 legal letter templates and creates the PDF. Two colleagues use it as their main tool, and it makes letters 1.5–2× faster
- **Insolvency claim automation**: combines a client-portal export with case data from the insolvency register (ISIR), calculates the claim, interest and fees, and fills the PDF claim form with attachments. It raised my own output from about 7 to 30+ claims a day
- **Police request replies** (Tkinter): builds the client folder and response from the request PDF
- **Insolvency helper**: documents for insolvency administrators, AML texts, a PEP list check and XLSX payment summaries

### 🖥️ Tech showcase

**[Insolvency Claim Tool](https://github.com/Matush77/insolvency-claim-tool)**: prepares and checks a creditor's claim → [**▶ try it in your browser**](https://matush77.github.io/insolvency-claim-tool/)
- Compares two data sources and the contract, calculates the claim and watches the case folder for missing documents
- Reads the finished PDF back and compares every value and attachment before the file gets its final name
- Python, GTK 3, pypdf

**[PCR Reply Tool](https://github.com/Matush77/pcr-reply-tool)**: turns a police request into a finished reply → [**▶ try it in your browser**](https://matush77.github.io/pcr-reply-tool/)
- Reads the request PDF, fills the form and creates an editable letter
- Refuses data that belong to a different person
- Python, Tkinter

Both are portfolio versions, adapted only to show my work: the company, rules and data are made up. Unit tests, window tests and CI run on every push.

---

### 🧰 Tools I use

`Python` · `GTK 3` · `Tkinter` · `openpyxl` · `lxml` · `BeautifulSoup` · `Pillow` · `unittest` · `JavaScript` · `HTML/CSS` · `Chrome Extensions (MV3)` · `PHP` · `SQLite` · `SQL (basics)` · `Git` · `GitHub Actions` · `Vitest` · `Playwright`

AI-assisted engineering: **Claude Code**, **Codex**

---

📫 [hricikmatus@gmail.com](mailto:hricikmatus@gmail.com)
