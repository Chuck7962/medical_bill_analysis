# Bill Advocate

**Find the errors in your medical bill before you pay a cent.**

Bill Advocate is a single-file web app that uses AI to audit medical bills for billing errors, overcharges, and disputable charges — then drafts the letters and phone scripts to fight them. Most medical bills contain errors; this tool helps regular people catch them.

Everything runs in your browser. There is no server, no account, and no data collection. Your bill and your API key go directly from your browser to the AI provider you choose — nowhere else.

---

## What it does

1. **Connect AI** — Bring your own API key from OpenAI (ChatGPT), Google (Gemini), or Anthropic (Claude).
2. **Add documents** — Upload a photo or PDF of the bill (or paste the text). If you're insured, also upload your **EOB** (Explanation of Benefits) — comparing it against the bill catches the most winnable dispute there is: being billed more than your plan says you owe.
3. **Findings** — The AI reads every line and reports issues in plain English, each with severity, estimated dollar impact, evidence, a "check it yourself" verification step, and a recommended action.
4. **Fight it** — Generate dispute documents built from your findings, edit them, and download as PDF.

### What the audit checks

- Bill vs. EOB mismatch (billed more than your patient responsibility)
- Charges never submitted to insurance / timely-filing failures
- Duplicate charges (including facility + professional double-billing)
- Upcoding (a more expensive visit/procedure code than the care supports)
- Unbundling (billing separately for things included in a bundled code)
- Invalid, retired, or mismatched billing codes
- Quantity/unit errors and plain math errors
- Overcharges vs. typical cash / benchmark rates
- Preventive care that most ACA plans must cover at $0
- Phantom services and supplies covered by the facility fee
- Missing itemization (summary-only bills)
- Surprise billing that may violate the federal No Surprises Act
- Charity-care / financial-assistance eligibility at nonprofit hospitals

### What it can generate

| Document | Use it when |
|---|---|
| **Itemized bill request** | You only have a "balance due" summary. Best first move. |
| **Billing error dispute** | You want to formally challenge the flagged charges in writing. |
| **Insurance appeal** | Your plan denied or mishandled the claim. |
| **Charity care / negotiation** | You need financial assistance, a self-pay discount, or a payment plan. |
| **Phone call script** | You'd rather call the billing office — word-for-word what to say, ask, and write down. |

All documents download as clean, one-page PDFs with `[BRACKETED]` placeholders for personal details you fill in.

---

## Getting started

### Requirements

- A modern browser (Chrome, Edge, Firefox, Safari)
- An internet connection (fonts, PDF libraries, and AI calls load from the web)
- An API key from **one** of: OpenAI, Google AI Studio, or Anthropic

### Run it

No installation. Just open the file:

1. Download `bill-advocate.html`
2. Double-click it (or drag it into a browser tab)

That's it. It also works hosted on any static file host (GitHub Pages, Netlify, an S3 bucket) — it's one self-contained HTML file.

### Get an API key (~2 minutes, one time)

| Provider | Where | Default model |
|---|---|---|
| ChatGPT (OpenAI) | platform.openai.com → API keys | `gpt-4o` |
| Gemini (Google) | aistudio.google.com → Get API key | `gemini-2.0-flash` |
| Claude (Anthropic) | console.anthropic.com → API keys | `claude-sonnet-4-5-20250929` |

You may need to add a small amount of prepaid credit ($5 is plenty). A typical bill audit costs roughly **$0.05–$0.30** in API usage depending on provider, model, and bill length. Each letter or script costs a few cents.

The model field is editable — if a provider retires a model name, paste in the current vision-capable model from their docs.

---

## Tips for the best results

- **Upload the itemized bill**, not the summary. If you only have a summary, run the audit anyway — it will tell you to request itemization first and can write that letter.
- **Add the EOB if you're insured.** It unlocks the strongest checks.
- **Fill in the optional context** (state, insurance status, facility type, what actually happened at the visit). "I was in the ER 40 minutes for a sprained wrist" is exactly what catches upcoding.
- **Photos:** flat, well-lit, all four corners visible. PDFs are read up to 8 pages per file; split very long bills.
- **Sending letters:** use certified mail with return receipt (or the provider's message portal), keep copies of everything, and ask for a hold on collections while the dispute is reviewed.

---

## Privacy & security

- **No backend.** The app is static HTML/JS. Your documents and API key are sent only to the AI provider you selected, over HTTPS, using their official API.
- **Nothing is stored.** The API key lives in the tab's memory and is gone when you close it. No cookies, no localStorage, no analytics.
- **Your bill contains health information.** Only use an API key and provider account you control. Note that standard consumer API terms are not HIPAA business-associate agreements — this tool is for personal use on your own bills.

---

## Important limitations

- **AI findings are leads, not verdicts.** Models can misread a blurry scan, a code, or a total. Every finding includes a "check it yourself" step — use it before acting.
- **Not legal, medical, or financial advice.** The tool phrases rights carefully ("if applicable," "verify with your plan") because they depend on your plan, state, and facility. For large or complex bills, consider a licensed patient billing advocate or attorney.
- **It never accuses anyone of fraud** — deliberately. Disputes framed as "please verify these specific codes" get taken seriously; accusations get stonewalled.
- **U.S.-focused.** The rights it references (No Surprises Act, price transparency, nonprofit financial-assistance policies, ACA preventive coverage) are U.S. federal rules.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Enter your API key to continue" | The key field on step 1 is empty. |
| 401 / invalid key error | Re-copy the key; make sure it's from the provider selected. |
| Model-not-found error | The default model name may have been retired — paste a current vision model name from the provider's docs into the Model field. |
| "The AI's response was cut off" | Very long bill. Split the PDF, upload fewer pages, or paste the line items as text. |
| Audit says it can't read the bill | Retake the photo: flat, well-lit, higher resolution — or paste the text. |
| Images ignored | Make sure the model supports vision (all three defaults do). |
| Nothing happens opening the file | Some corporate networks block CDNs; the app loads pdf.js, jsPDF, and fonts from cdnjs/Google Fonts. |

---

## For developers

- **Stack:** one HTML file. Vanilla JS, no framework, no build step.
- **Libraries (CDN):** `pdf.js` (renders uploaded PDFs to images for the vision model), `jsPDF` (generates letter PDFs).
- **Design system:** all colors/spacing are CSS variables in `:root` — re-theming is a variable swap.
- **Prompts:** the audit prompt is `ANALYSIS_SYSTEM` (returns strict JSON against an inline schema); letters use `letterSystem()` + `LETTER_INTENT`; the call script uses `phoneScriptSystem()`. All near the top of the `<script>` block.
- **Provider adapters:** `callOpenAI`, `callGemini`, `callAnthropic` — one function each, easy to add another provider.
- Output limits are set to 8,000 tokens with a graceful 60-line-item cap for very long hospital bills.

---

## Disclaimer

Bill Advocate provides information, not advice. It is not a law firm, medical provider, insurer, or licensed billing advocate, and its output may contain errors. Verify all findings against your itemized bill, your EOB, and your plan documents before acting. Use at your own risk.
