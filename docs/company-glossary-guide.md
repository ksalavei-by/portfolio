# How to build a company glossary people actually use

*Writing sample: Article*

This guide is for the person who sets up and runs a company glossary, usually a technical writer or knowledge manager. It uses one word, "tokenization", to show how to separate meanings, write entries, link them, and decide who owns what.

At a bank, the digital assets, payments, and AI teams can all say "we need to tokenize this" in the same meeting and mean three different jobs. Nobody is wrong, but everyone leaves with a different plan. A good glossary prevents that by giving each meaning its own entry and linking it to the terms around it.

## The problem: one word, three meanings

| Meaning | Team | What the token carries | Example |
|---|---|---|---|
| Tokenization (Asset) | Digital assets | **Value.** Owning the token means owning part of a real asset. | A €10M property issued as 10M tokens worth €1 each |
| Tokenization (Payment) | Payments security | **Nothing usable.** A card number is swapped for a random substitute, and only a secure vault can map it back. | A digital wallet sends the merchant a device token, not the card number |
| Tokenization (NLP) | AI and data science | **Language.** Text is split into units that a language model converts into numbers. | "unbelievable" split into un + believ + able (illustrative) |

**The quick test:** ask what the token carries. Value means asset, nothing usable means payment, and language means NLP.

Context words help too:

- **Asset:** ledger, settlement, real-world assets (RWA)
- **Payment:** vault, primary account number (PAN), PCI DSS (the card industry's data security standard)
- **NLP:** large language model (LLM), context window (how much text a model reads at once), embedding (text converted into a list of numbers)

## Build the glossary in six steps

1. **Collect 30 to 50 terms people trip over.** Look at meeting notes, onboarding questions, support tickets, and chat threads that start with "what do you mean by...".
2. **Find the overloaded terms.** Ask two or three teams what each term means to them. Different answers mean you need separate entries.
3. **Give each meaning its own entry, named `Term (Qualifier)`.** For example: Tokenization (Asset), Tokenization (Payment), Tokenization (NLP). Use this format everywhere: in titles, links, and tables.
4. **Use one template for every entry,** with the same fields in the same order:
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
6. **Write for someone who joined last week.** Spell out every abbreviation on first use, and link any term that has its own entry.

## Decide who owns what

| Role | Responsibilities |
|---|---|
| Glossary maintainer (one named person) | Runs the process, edits entries for clarity but not content, routes proposals, and reassigns entries when an owner team changes or disbands |
| Owner team | Keeps its entries accurate, approves changes to them, and reviews them every 12 months |
| Everyone else | Proposes new terms and corrections |

**Proposing a term or change.** Comment on the entry, or on the glossary home page for a new term. Within five working days, the maintainer drafts the entry or sends it to the owner team, which approves it.

**Resolving disagreements.**

- If teams mean different things, that's not a dispute. Create separate entries with qualifiers.
- If teams define the same thing differently, the team that owns the underlying system or process decides.
- If that doesn't settle it within two weeks, the maintainer escalates to both team leads.

**Retiring a term.** Set the status to Deprecated and add a "Use instead" link at the top. Archive the page after 12 months. Don't delete it, because old documents still link to it.

## Set it up in Confluence

1. **Create a Glossary space.** Add one parent page per letter and one child page per entry, so the page tree works as an index.
2. **Create a page template** containing a Page Properties macro with the nine template fields as row names and blank values.
3. **Label every entry** `glossary`, plus one domain label, such as `glossary-finance`, `glossary-payments,` or `glossary-ai`.
4. **Add a Page Properties Report** to the space home page. Filter it by the `glossary` label and show Owner, Status and Last reviewed. Sort by Last reviewed to see overdue entries.
5. **Create a disambiguation page for each overloaded word** (see the example below).
6. **Connect Rovo Definitions.** On Confluence Cloud Standard, Premium, and Enterprise plans with AI turned on, Rovo explains highlighted terms by generating a definition from your content. For an overloaded word, it may pick the wrong meaning. Override it:
    - Add a custom definition for each meaning, scoped to the space of the team that uses it, and link it to the glossary entry.
    - Set the site-wide definition to point to the disambiguation page.

Use real page links in Related terms and Not to be confused with. "Not to be confused with" links always go both ways: if A lists B, B lists A.

## Example: disambiguation page

> **Tokenization** has three meanings at our company. Ask what the token carries:
>
> - **Value** → [Tokenization (Asset)](#)
> - **Nothing usable, by design** → [Tokenization (Payment)](#)
> - **Language** → [Tokenization (NLP)](#)

## Example entries

Owner teams are illustrative.

| Field | Tokenization (Asset) | Tokenization (Payment) | Tokenization (NLP) |
|---|---|---|---|
| Definition | Issuing rights to a real-world asset as digital tokens on a distributed ledger | Replacing sensitive data, such as a card number, with a substitute that only a secure vault can map back | Splitting text into subword units that a language model converts into numeric IDs |
| Distinguishing feature | Token carries value | Token carries nothing usable outside its context | Token carries language |
| Example | A €10M property issued as 10M tokens worth €1 each | A digital wallet sends a device token, not the card number | "unbelievable" split into un + believ + able (illustrative) |
| Clue words | RWA, ledger, settlement, smart contract | PAN, PCI DSS, vault | LLM, context window, embedding |
| Owner | Digital Assets | Payments Security | AI and Data Science |
| Related terms | Smart contract, Real-world assets, Settlement, Stablecoin | Token vault, PCI DSS, Data masking | Embedding, Context window, Byte-pair encoding |
| Not to be confused with | Tokenization (Payment), Tokenization (NLP) | Tokenization (Asset), Tokenization (NLP), Encryption | Tokenization (Asset), Tokenization (Payment) |
| Status | Active | Active | Active |
| Last reviewed | 2026-11-15 | 2026-11-15 | 2026-11-15 |

"Encryption" is listed under Payment because a look-alike can be any term a reader might confuse with this one, not only another meaning of the same word. Encryption also links back to Tokenization (Payment).

## Keep it alive

- **Review every 12 months.** Each owner team updates Last reviewed. The maintainer follows up on anything older, using the report from setup step 4.
- **Invite comments.** A comment on an entry is the cheapest way to find gaps.
- **Add terms where confusion happens.** When a meeting stalls on "what do you mean by...", create the entry and link it from the meeting notes.
- **Link instead of redefining.** Onboarding guides, project pages and team spaces should link to glossary entries.
- **Check page insights.** On Standard, Premium and Enterprise plans, view counts show which entries people use. Recurring questions in comments and chat show what to write next.

## Launch checklist

- Every overloaded term has one entry per meaning, named `Term (Qualifier)`, plus a disambiguation page.
- Every entry uses the nine-field template and has an owner team.
- Every abbreviation is spelled out on first use.
- "Not to be confused with" links go both ways.
- A named maintainer, a proposal route, and a dispute rule are written on the glossary home page.
- Rovo Definitions for overloaded words point to the glossary.

The same pattern works for any word your teams use differently. "Account", "customer", "release," and "model" are common candidates.
