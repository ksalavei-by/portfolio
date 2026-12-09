# Build an abbreviation agent in Copilot

*Writing sample: Case study*

- *Audience: Documentation leads and hiring managers who want to see how a technical writer uses AI tools*
- *Purpose: Show how I turned a recurring documentation problem into a Copilot agent, from the problem to testing*
- *Skills: Writing instructions for AI agents, test design, and terminology management*

## The problem

Abbreviations caused a steady stream of review comments on our team, because each one came with its own rules:

- **Spelling out at first use:** Most abbreviations needed the full form the first time they appeared, but well-known ones, such as PDF, didn't. Writers couldn't always tell which was which.
- **Capitalization:** Some expansions were lowercase, such as merchant category code. Others were names that kept their capitals, such as Payment Card Industry Data Security Standard. The same term appeared in different forms across articles.
- **Finding the standard form:** The approved forms were scattered across internal guides and different document types. To check one abbreviation, writers searched earlier articles to see how it was handled before. That took time and spread earlier mistakes.

## What I built

I created a Copilot agent that does the searching for the writer. The writer enters an abbreviation, and the agent searches the internal guides and published documents and replies with the rule:

> **You:** MCC
>
> **Agent:** **MCC** should be spelled out at first use: merchant category code (MCC). Keep the expansion lowercase, except at the start of a sentence or heading.
> Source: Style guide

The team gets one place to ask, instead of several places to search.

## How I built it

### Choosing the tool

I built the agent in Microsoft 365 Copilot with Agent Builder, not in Copilot Studio. Agent Builder is part of Copilot, so writers could use the agent where they already worked, and I could set it up without a separate development tool.

### Connecting the sources

I gave the agent two kinds of sources in SharePoint:

- **Internal guides:** the style guide, writing guidelines, and templates.
- **Published documents:** approved articles of every document type.

I left drafts out. If the agent learned from unapproved text, it would repeat the mistakes it was meant to prevent.

The two sources weren't equally reliable. A guide records a decision, but a published document only shows past use and can contain old mistakes. So I ranked the guides above the documents. When the documents disagreed and no guide settled the question, I wanted the agent to show the conflict instead of choosing a form.

In the settings, I turned on **Only use specified sources** and turned off **Search all websites**. Agent Builder still can't fully block general knowledge, so the agent might recognize a common abbreviation and answer from memory. I ruled that out in the instructions as well.

### Writing the instructions

I wrote the instructions in four parts: the role, the answer format, the precedence of sources, and what to do when nothing is found. The most important decision was to give the agent fixed replies instead of letting it explain rules in its own words. Fixed replies make every answer look the same, so writers can read them at a glance, and errors are easy to spot in testing.

```markdown
## Role
You tell technical writers how to write abbreviations. Use only these
sources: Internal guides, meaning the files in the SharePoint folder
named Internal guides, and Published documents, meaning the files in
the folder named Published documents. In every Source line, give the
exact file name. The user enters one
or more abbreviations, such as MCC. The user may also enter an
expansion, such as merchant category code; then answer for its
abbreviation. Ignore differences in capitalization in what the user
enters.

## Answer format
Search both sources for each abbreviation, including its plural. Reply
with one answer per abbreviation, in the order entered. Use exactly one
of these replies, and never describe the rule in your own words instead.

If the abbreviation needs spelling out and its expansion is lowercase:
**{ABBR}** should be spelled out at first use: {expansion} ({ABBR}).
Keep the expansion lowercase, except at the start of a sentence or
heading.
Source: {Guide or document name}

If the abbreviation needs spelling out and its expansion keeps capitals:
**{ABBR}** should be spelled out at first use: {Expansion} ({ABBR}).
Keep the capitals.
Source: {Guide or document name}

If an internal guide says the abbreviation doesn't need spelling out:
**{ABBR}** doesn't need to be spelled out.
Source: {Guide name}

Always write the first-use form as the expansion followed by the
abbreviation in parentheses, never the other way around.

## Precedence
Take the rule from the highest-ranked source that covers it:
1. Internal guides
2. Published documents
Unless a guide says otherwise, an abbreviation needs spelling out at
first use. Only an internal guide can exempt an abbreviation, never a
published document alone. If no guide covers the abbreviation and published documents
use different forms, don't choose one. Reply:
**{ABBR}** appears in different forms in the published documents:
{form} ({document}); {form} ({document}). The internal guides don't
settle it, so ask the style guide owner which form to use.

## Not found
If neither source mentions the abbreviation, reply:
**{ABBR}** isn't in the internal guides or published documents. Ask the
style guide owner how to write it.
Never give an expansion or capitalization from general knowledge, even
for a well-known abbreviation.
```

### Testing

I tested the agent with abbreviations whose correct forms I already knew, starting a new chat for each test so earlier answers couldn't affect the next one.

| What I entered | What I checked |
|----------------|----------------|
| MCC | The lowercase expansion, merchant category code, in the order "expansion (abbreviation)" |
| PCI DSS | An expansion that keeps its capitals |
| PDF | No expansion, because the style guide says readers know it |
| merchant category code, mcc, MCCs | Three identical replies, one for each, all matching the reply for MCC |
| An abbreviation that an older article writes differently from the style guide | The style guide's form wins |
| An abbreviation that published documents write in two ways | The conflict is reported, not settled |
| A well-known abbreviation our documents never use, and a made-up one | The "not found" reply, with no expansion from general knowledge |
| MCC, PCI DSS, PDF | Three replies, in the order entered |
| Every test | The Source line names a real guide or document, not an invented one |

Answers from a language model vary from run to run, so one pass per case isn't enough. Each case needs several runs, and the whole set needs rerunning after every instruction change.

Testing changed the instructions. In early tests, the agent answered in its own words and sometimes wrote the first-use form the wrong way around, as "MCC (merchant category code)". I replaced the open format with the fixed replies above and added an explicit rule for the order.

## Limits

The agent searches the documents for each abbreviation but doesn't read every one, so it can miss a rare form. I treat "appears in different forms" and "not found" replies as questions for the style guide owner, not as final answers. Once a form is agreed, it goes into the internal guides, so the agent finds a rule next time.

The precedence rules are only as reliable as the search behind them. The agent sees only the passages the search returns. If it misses the guide passage that covers an abbreviation, the agent falls back to the published documents. It can then report a conflict that a guide already settles, or miss a conflict because only one form came back.

Answers also depend on who asks. The agent respects each writer's permissions, so a writer who can't open a guide gets an answer without it. Every writer who uses the agent needs read access to both folders.

## What I'd do next

The agent's conflict and "not found" replies show which abbreviations the team has never settled. The next step is to collect the agreed forms in one reference, as described in [Build a company glossary](company-glossary-guide.md). The agent could also move to Copilot Studio, which gives tighter control over general knowledge, though not a guarantee.
