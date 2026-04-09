# Step 3 — Query type classifier (CLI only)

Separate from Step 1 and Step 2. **No web server** — run from the terminal.

Classifies text into:

| Type | Meaning |
|------|---------|
| **sql** | Answerable from your transaction database |
| **general** | GST / general knowledge (RAG), not your ledger |
| **mixed** | Needs both — e.g. “how much I spent on milk products” (DB) **and** “what GST applies” (rules) |

Mixed is detected when **ledger/purchase** words (`brought`, `bought`, `how much total`, etc.) appear together with **GST/tax** words, or when scores for both sides are strong enough.

## Usage

```bash
cd step3-query-classifier
```

**One-line query:**

```bash
node cli.js "What is my total expense this month?"
```

**Interactive (prompt):**

```bash
node cli.js
```

**Pipe text (e.g. Step 2 output later):**

```bash
echo "What is GST on milk in India?" | node cli.js
```

**Help:**

```bash
node cli.js --help
```

## Output

JSON on **stdout**: `queryType`, `normalizedQuery`, `keywords`, `scores`, `signals`.

## Code

- `cli.js` — entry point
- `server/classifier.js` — classification logic
- `server/stopwords.js` — filler words removed from keywords

No `npm install` required (no dependencies). Optional: `npm install` still works if you add deps later.
