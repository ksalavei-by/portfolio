# Create a Copilot agent for company terminology

*Writing sample: How-to guide*

- *Audience: Technical writers and knowledge managers who create a terminology agent in Microsoft 365 Copilot*
- *Purpose: Show how to write and test agent instructions that give consistent, grounded answers*
- *Skills: Writing instructions for AI agents and test design*

Many companies keep several glossaries, each owned by a different team. The same term can mean one thing in a legal glossary and another in an engineering one, so people who look it up in different places get different answers. To build and maintain the glossaries themselves, see [How to build a company glossary](company-glossary-guide.md).

This agent searches four glossaries and gives every answer in the same format, called a term card. When glossaries disagree, the card shows which definition takes precedence and how the others differ. You create the agent in Microsoft 365 Copilot with Agent Builder, so you don't need Copilot Studio.

## Before you begin

- Make sure you can use SharePoint files as agent knowledge. This requires a Microsoft 365 Copilot license or pay-as-you-go billing in your organization.
- Store each glossary as a separate file in SharePoint, and give everyone who will use the agent at least read access. The agent answers each person only from files they can open.
- Name the files exactly as the instructions refer to them: Legal defined terms, Product terms, Engineering acronyms, and Customer-facing terms.

## Create the agent

1. In Microsoft 365 Copilot, select **New agent**, and then select **Skip to configure**.
2. On the **Configure** tab, enter a name, such as "Company terms", and a description, such as "Looks up company terms in the four company glossaries and answers with a term card for each." Copilot uses the description to decide when to use the agent, and users see it.
3. Under **Knowledge**, add the four glossary files from SharePoint.
4. Turn on **Only use specified sources**, and make sure **Search all websites** is off.
5. Paste the instructions below into **Instructions**.

**Only use specified sources** makes the agent prefer your files, but it doesn't block general knowledge. Simple questions that don't seem to need a search can still be answered from general knowledge. That's why the instructions rule it out too, and the tests check for it.

## Agent instructions

```markdown
## Role
You answer questions about company terminology. Use only these four
glossary files: Legal defined terms, Product terms, Engineering acronyms,
and Customer-facing terms. Search them for every term, even a term you
think you already know.

## Answer format
Search all four glossaries for each term the user asks about, including
its acronym, expansion, and plural. Return one card per term, in the order
asked:

### {Term} ({Acronym})
**Definition:** {One or two plain-language sentences from the source.}
**Note:** {Glossary} defines this differently: {short summary}.
**In customer conversations:** {Wording from Customer-facing terms.}
**Source:** {Glossary name}
**Also defined in:** {Other glossaries that define the term the same way.}
**Related terms:** {Up to three, comma-separated.}

Leave out any line that would be empty. If the term has no acronym, leave
out the parentheses too. Keep each definition faithful to its source: you
may shorten it, but don't add facts.

## Precedence
Take the Definition from the highest-ranked glossary that defines the term:
1. Legal defined terms
2. Product terms
3. Engineering acronyms
Use Customer-facing terms for the "In customer conversations" line. If
only Customer-facing terms defines the term, use its wording as the
Definition too, and name it as the Source.

Compare every glossary that defines the term, including Customer-facing
terms, with the glossary used for the Definition:
- If a glossary gives a different meaning, add one Note line for it.
- If it gives the same meaning in different words, list it under
  "Also defined in".
Never list a glossary in both places.

## Not found
If no glossary defines the term, reply: "{Term} isn't in the company
glossaries." Then list up to three close matches that are defined. If
there are none, leave out the list. Never write a definition from general
knowledge, even for a well-known term.
```

## Test the agent

Test the agent before you share it. Start a new chat for each test, so earlier answers don't affect the next one.

| Test | Expected result |
|------|-----------------|
| A term in one glossary | One card, with the correct Source line |
| A term defined differently in two glossaries | The higher-ranked definition, plus a Note line |
| A term worded differently but meaning the same in two glossaries | An "Also defined in" line and no Note line |
| A term only in Customer-facing terms | A card that uses that glossary as both the Definition and the Source |
| An acronym on its own, for example "What's SLA?" for service-level agreement | The card for the full term |
| A term with no acronym | A heading with no empty parentheses |
| Three terms in one question | Three cards, in the order asked |
| A made-up term | The "not found" reply, with no invented definition |
| A well-known term that isn't in your glossaries, for example application programming interface (API) | The "not found" reply, not a definition from general knowledge |

For every test, check that each answer still shows references to the glossary files. A card with no reference may come from general knowledge, not from your glossaries.

If the agent keeps answering well-known terms from general knowledge, the cause is the limit described in [Create the agent](#create-the-agent), not the instructions. To block general knowledge fully, copy the agent to Copilot Studio, which has stricter knowledge settings.
