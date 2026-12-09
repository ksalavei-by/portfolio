# Build a company glossary

*Writing sample: Process article*

- *Audience: Technical writers and knowledge managers who set up and run a company glossary*
- *Purpose: Show how to separate meanings, write entries, link them, and assign owners, using one overloaded word, "tokenization"*
- *Skills: Terminology management and information architecture*

## Why one word needs three entries

When three teams use one word for three different things, readers guess, and often guess wrong. In this example, three teams use "tokenization" differently: Digital Assets, Payments Security, and the artificial intelligence (AI) team, AI and Data Science. For the AI team, tokenization is part of natural language processing (NLP), the branch of AI that works with human language.

| Meaning | Team | What the token carries | Example |
|---|---|---|---|
| Tokenization (Asset) | Digital Assets | **Value.** The token represents a right to a real asset, such as a share of a property. | A €10M property issued as 10M tokens worth €1 each |
| Tokenization (Payment) | Payments Security | **Nothing usable outside its context.** A card number is swapped for a substitute that works only in its own context, such as one device or one merchant, and only a secure vault can map it back. | A digital wallet sends the merchant a device token, not the card number |
| Tokenization (NLP) | AI and Data Science | **Language.** Text is split into units, often subwords, and each unit is mapped to a numeric ID that a language model can process. | "unbelievable" split into un + believ + able (illustrative) |

**The quick test:** ask what the token carries. Value means asset, nothing usable outside its context means payment, and language means NLP.

Clue words help too:

- **Asset:** ledger, settlement, real-world assets (RWA), smart contract
- **Payment:** vault, primary account number (PAN), Payment Card Industry Data Security Standard (PCI DSS)
- **NLP:** large language model (LLM), context window (how much text a model reads at once), embedding (text converted into a list of numbers)

The method in this article works with any wiki or documentation tool. Confluence-specific steps are in [Set it up in Confluence](#set-it-up-in-confluence) and in the notes that refer to it.

## Build the glossary

1. **Collect 30 to 50 terms people trip over.** Look at meeting notes, onboarding questions, support tickets, and chat threads that start with "what do you mean by...".
2. **Find the overloaded terms.** Ask two or three teams what each term means to them. Different answers mean you need separate entries.
3. **Give each meaning its own entry, named `Term (Qualifier)`.** For example: Tokenization (Asset), Tokenization (Payment), Tokenization (NLP). Use this format everywhere: in titles, links, and tables.
4. **Use one template for every entry,** with the same fields in the same order. For a filled-in example, see [Write the entries](#write-the-entries).
    - **Definition:** one or two plain sentences.
    - **Distinguishing feature:** the one-line test that sets this meaning apart.
    - **Example:** one concrete case.
    - **Clue words:** words that signal this meaning in conversation.
    - **Owner:** the team responsible for accuracy.
    - **Related terms:** links for going deeper.
    - **Not to be confused with:** links to look-alike terms, including other meanings of the same word.
    - **Status:** Active or Deprecated.
    - **Last reviewed:** the date of the last owner review.
5. **Assign an owner team to every entry.** The team that uses the meaning daily writes and maintains it.
6. **Write for someone who joined last week.** Spell out every abbreviation on first use in each entry, because readers often land on one entry without reading the others. Link any term that has its own entry.

## Write the entries

This example shows the three entries for "tokenization." Owner teams are illustrative.

| Field | Tokenization (Asset) | Tokenization (Payment) | Tokenization (NLP) |
|---|---|---|---|
| Definition | Issuing rights to a real-world asset as digital tokens on a distributed ledger | Replacing sensitive data, such as a card number, with a substitute that only a secure vault can map back | Splitting text into units, often subwords, and mapping each to a numeric ID that a language model can process |
| Distinguishing feature | Token carries value | Token carries nothing usable outside its context | Token carries language |
| Example | A €10M property issued as 10M tokens worth €1 each | A digital wallet sends a device token, not the card number | "unbelievable" split into un + believ + able (illustrative) |
| Clue words | Ledger, settlement, real-world assets (RWA), smart contract | Vault, primary account number (PAN), Payment Card Industry Data Security Standard (PCI DSS) | Large language model (LLM), context window, embedding |
| Owner | Digital Assets | Payments Security | AI and Data Science |
| Related terms | Smart contract, Real-world assets, Settlement, Stablecoin | Token vault, PCI DSS, Data masking | Embedding, Context window, Byte-pair encoding |
| Not to be confused with | Tokenization (Payment), Tokenization (NLP) | Tokenization (Asset), Tokenization (NLP), Encryption | Tokenization (Asset), Tokenization (Payment) |
| Status | Active | Active | Active |
| Last reviewed | 15 November 2026 | 15 November 2026 | 15 November 2026 |

"Encryption" is listed under Payment because a look-alike can be any term a reader might confuse with this one, not only another meaning of the same word. Encryption also links back to Tokenization (Payment).

Use real page links in Related terms and Not to be confused with. "Not to be confused with" links always go both ways: if A lists B, B lists A.

## Write a disambiguation page

Create one disambiguation page for each overloaded word. It's the page readers should land on when they search for the word alone, so keep it short. Include:

- The word as the page title.
- The deciding question, such as "What does the token carry?"
- One line and a link for each meaning.

Place the page next to its entries: under the space home page, or under the word's letter once you group entries by letter. For example:

> **Tokenization** has three meanings in this glossary. Ask what the token carries:
>
> - **Value** → [Tokenization (Asset)](#write-the-entries)
> - **Nothing usable outside its context** → [Tokenization (Payment)](#write-the-entries)
> - **Language** → [Tokenization (NLP)](#write-the-entries)

## Decide who owns what

| Role | Responsibilities |
|---|---|
| Glossary maintainer (one named person) | Runs the process, edits entries for clarity but not content (except for terms the maintainer owns while they're unassigned), routes proposals, assigns owners to new terms, and reassigns entries when an owner team changes or disbands |
| Owner team | Keeps its entries accurate, approves changes to them, and reviews them every 12 months |
| Everyone else | Proposes new terms and corrections |

**Proposing a term or change.** Comment on the entry, or on the glossary home page for a new term.

- Within five working days, the maintainer drafts the entry or sends the change to the owner team.
- The owner team approves or rejects it within another five working days.
- If no team claims a new term, the maintainer assigns it to the team that uses it most. Until a team accepts it, the maintainer owns it.

**Resolving disagreements.**

- If teams mean different things, that's not a dispute. Create separate entries with qualifiers.
- If teams define the same thing differently, the team that owns the underlying system or process decides.
- If no team owns the system or process, if two teams share it, or if the question isn't settled within two weeks, the maintainer escalates to the team leads involved.

**Retiring a term.** Set Status to Deprecated and add a "Use instead" link at the top. Archive the page after 12 months. Don't delete it, because old documents still link to it.

## Set it up in Confluence

1. **Create a Glossary space.** Add one child page per entry under the space home page. When the glossary grows past about 100 entries, group them under one parent page per letter, so the page tree works as an index.
2. **Create a page template** containing a Page Properties macro with the nine template fields as row names and blank values. Enter Last reviewed as a date: type `//` to insert a date picker. Dates typed as plain text sort alphabetically in reports, not by date.
3. **Label every entry** `glossary`, plus one label for its owner team, such as `glossary-digital-assets`, `glossary-payments-security`, or `glossary-ai-data-science`. Label disambiguation pages `glossary-disambiguation`, so you can find them as a set.
4. **Add a Page Properties Report** to the space home page. Filter it by the `glossary` label and show Owner, Status, and Last reviewed. Sort by Last reviewed to see overdue entries.
5. **Create a disambiguation page for each overloaded word** (see [Write a disambiguation page](#write-a-disambiguation-page)).
6. **Connect Rovo Definitions.** Rovo is Atlassian's AI assistant. On Confluence Cloud Standard, Premium, and Enterprise plans with AI turned on, Rovo explains highlighted terms by generating a definition from your content. For an overloaded word, it may pick the wrong meaning. Override it:
    - Add a custom definition for each meaning, scoped to the space of the team that uses it, and add the glossary entry as its source.
    - Set the site-wide definition to point to the disambiguation page.

!!! warning "Rovo definitions need their own checks"
    Anyone on your site can add or edit a Rovo definition, so the owner-team approval described in [Decide who owns what](#decide-who-owns-what) doesn't protect them. Rovo also stores a definition for only one year after its last edit. The maintainer checks the custom definitions against the glossary at every review, and re-saves them at least every 11 months so that a late review can't let them expire.

## Keep the glossary current

- **Review every 12 months.** Each owner team updates Last reviewed. The maintainer follows up on anything older, using the report from setup step 4. The maintainer also checks and re-saves the Rovo definitions before they're 12 months old.
- **Invite comments.** A comment on an entry is the cheapest way to find gaps.
- **Add terms where confusion happens.** When a meeting stalls on "what do you mean by...", create the entry and link it from the meeting notes.
- **Link instead of redefining.** Onboarding guides, project pages, and team spaces should link to glossary entries.
- **Check page insights.** On Standard, Premium, and Enterprise plans, view counts show which entries people use. Recurring questions in comments and chat show what to write next.

## Check before launch

- Every overloaded term has one entry per meaning, named `Term (Qualifier)`, plus a disambiguation page.
- Every entry uses the nine-field template, has an owner team, and has Last reviewed filled in as a date.
- Every abbreviation is spelled out on first use in each entry.
- "Not to be confused with" links go both ways.
- Every entry has the `glossary` label and an owner-team label.
- The Page Properties Report is on the glossary home page.
- A named maintainer, a proposal route, and a dispute rule are written on the glossary home page.
- Rovo Definitions for overloaded words point to the glossary, and a reminder to re-save them is on the maintainer's calendar 11 months after each save.
