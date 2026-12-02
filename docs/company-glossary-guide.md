# How to build a company glossary that people actually use

*Writing sample: Article*

A good company glossary gives each meaning of a word its own entry and links it to the terms around it. That takes more than an alphabetical list of definitions, and the word "tokenization" shows why.

Imagine a bank where the digital assets team, the payments team and the AI team can all say "we need to tokenize this" in the same meeting and mean three different jobs. Nobody is wrong, but everyone leaves with a different plan.

This guide uses that one word as a worked example. It covers how to tell overloaded meanings apart, how to write entries people can trust, and how to link them so readers can follow a concept instead of just looking up a word.

## The problem: one word, three meanings

In finance and tech, "tokenization" has at least three established meanings. Each belongs to a different team, and each token carries something different.

| Meaning | Field | What happens | What the token carries | Example |
|---------|-------|--------------|------------------------|---------|
| Asset tokenization | Finance, blockchain | Rights to a real asset are issued as digital tokens on a ledger. | Value: owning it means owning part of the asset. | A €10M property issued as 10M tokens worth €1 each |
| Payment (data) tokenization | Payments, security | A sensitive value such as a card number is swapped for a random substitute. The original stays in a secure vault. | Nothing usable outside its context, on purpose. A stolen token is of little use to a thief. | A digital wallet gives the merchant a device token, not the card number |
| NLP tokenization | AI, data science | Text is split into word pieces that a language model turns into numbers. | Language: each token is a unit the model has learned. | "unbelievable" split into un + believ + able (for illustration) |

**The quick test.** When you hear the word, ask one question: what does the token carry? Value means asset tokenization. Nothing usable means payment tokenization. Language means NLP.

Context words help too. "Ledger", "settlement" and "RWA" point to assets. "PCI", "vault" and "PAN" point to payments. "Model", "context window" and "embedding" point to NLP.

A glossary's job is to make that test unnecessary: a reader who searches the word should land on the right meaning straight away.

## How to build the glossary, step by step

Start small, with the words that cause real confusion, and give every entry the same shape.

1. **Collect the terms people trip over.** Look for words that come up in meetings, onboarding questions, support tickets and chat threads that start with "what do you mean by...". A first list of 30 to 50 terms is plenty.
2. **Find the overloaded ones.** For each term, ask two or three teams what it means to them. Where the answers differ, you have more than one meaning to record.
3. **Give each meaning its own entry.** Name them with a qualifier in brackets: Tokenization (Asset), Tokenization (Payment), Tokenization (NLP). One vague entry that tries to cover all three helps nobody.
4. **Use one template for every entry.** The same fields in the same order let readers compare entries at a glance:
    - **Definition:** one or two plain sentences.
    - **What it is or what it carries:** the one-line test that sets it apart.
    - **Example:** one concrete case.
    - **Clue words:** the words that signal this meaning in conversation.
    - **Owner:** the team that keeps it accurate.
    - **Related terms:** links to go deeper.
    - **Not to be confused with:** links to look-alike terms.
5. **Assign an owner to every entry.** The team that uses the meaning day to day writes it and keeps it current. The glossary maintainer edits for clarity, not content.
6. **Write for a newcomer.** Assume the reader joined last week. Avoid defining a term with other undefined jargon. Link to it instead.

## Setting it up in Confluence

Confluence has no dedicated glossary feature, but four standard building blocks are enough.

| Building block | What it does in the glossary |
|----------------|------------------------------|
| A Glossary space with a page tree | One parent page per letter (A, B, C and so on), one child page per entry, so the sidebar works as an index. |
| Page Properties macro | Holds each entry's template fields in a table, so every entry has the same shape. |
| Page Properties Report macro | Pulls those fields into one overview table, for example all entries a team owns. |
| Labels and Content by Label macro | Labels such as `glossary-finance`, `glossary-payments` and `glossary-ai` tag each entry by domain. Content by Label then lists related entries automatically. |

Two habits make the setup work in practice:

- **Make a page template.** Create a Confluence template with the Page Properties table already filled with empty fields. New entries then start in the right shape.
- **Link with real page links.** Every term in the Related and Not-to-be-confused-with fields should be a link to that term's page, not plain text.

For a visual map of how terms connect, a diagram app from the Atlassian Marketplace (for example one that renders Mermaid or draw.io) can sit on the disambiguation page.

## Example entries: tokenization

Here are the three entries side by side, using the template above. In Confluence, each column would be its own page with these fields in a Page Properties table.

| Field | Tokenization (Asset) | Tokenization (Payment) | Tokenization (NLP) |
|-------|----------------------|------------------------|--------------------|
| Definition | Issuing rights to a real-world asset as digital tokens on a distributed ledger. | Replacing sensitive data, such as a card number, with a substitute that only a secure vault can map back. | Splitting text into subword units that a language model converts into numeric IDs. |
| The token carries | Value | Nothing usable outside its context | Language |
| Example | A €10M property issued as 10M tokens of €1 | A digital wallet sends a device token, not the card number | "unbelievable" split into un + believ + able (for illustration) |
| Clue words | RWA, ledger, settlement, smart contract | PCI DSS, PAN, vault | LLM, context window, embedding |
| Owner | Example: Digital Assets team | Example: Payments Security team | Example: AI and Data Science team |
| Related terms | Smart Contract, Real-World Assets, Settlement, Stablecoin | Token Vault, PCI DSS, Data Masking | Embedding, Context Window, Byte-Pair Encoding |
| Not to be confused with | Tokenization (Payment), Tokenization (NLP) | Encryption, Tokenization (Asset) | Tokenization (Payment) |
| Labels | `glossary`, `glossary-finance` | `glossary`, `glossary-payments` | `glossary`, `glossary-ai` |

Note the "Not to be confused with" field on the Payment entry: it lists Encryption as well. Look-alikes aren't only other meanings of the same word. They are any term a reader might mistake this one for.

## Keeping it alive

A glossary that nobody maintains goes stale within a year. A light routine prevents that.

- **Review on a schedule.** Each owner checks their entries every 6 or 12 months. Add a "Last reviewed" field to the template so stale entries are easy to spot in the Page Properties Report.
- **Make it easy to ask.** Invite readers to comment on an entry when something is unclear or missing. Comments are the cheapest source of improvements.
- **Add terms where confusion happens.** When a meeting stalls on "what do you mean by...", that's a new entry. Link to it from the meeting notes.
- **Link from where people work.** Onboarding guides, project pages and team spaces should link to glossary entries instead of redefining terms.
- **Watch what people read and ask.** Confluence analytics, where your plan includes it, shows which entries get read. Recurring questions in comments or chat point to the next entries to write.

## Takeaways

- **One meaning, one entry.** Split overloaded words and name each meaning with a qualifier in brackets.
- **One template.** The same fields in the same order make entries quick to read and easy to compare.
- **Two kinds of link.** "Related" helps readers go deeper. "Not to be confused with" stops them going wrong.
- **Links go both ways.** If A links to B, B links back to A.
- **A start page for every overloaded word.** It sends readers to the right meaning with one question.
- **Every entry has an owner.** Accuracy comes from the people who use the term every day.

The same pattern works for any word your teams use differently: "account", "customer", "release," or "model" are common candidates.
