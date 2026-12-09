# How I work with engineering teams

I've documented payments, financial software, insurance software, and NAND firmware. On those teams, the writing itself was rarely the hard part. The hard part was getting the right information from busy experts in time and keeping the docs in step with the product. Below is how I handle that in Waterfall and Agile teams, and what I do when things don't go to plan.

## Release-based (Waterfall) teams

On release-based teams, documentation is a planned deliverable with a fixed date. I treat it like a small project: I track it, take my questions to the right people, and make sure every subject matter expert (SME) has signed off before the release.

```mermaid
flowchart LR
    A[Scope] --> B[Draft]
    B --> C[Verify with SMEs]
    C --> D[Approve and publish]
```

- **Scope:** I meet the project manager and architect to understand the change, collect the specifications, and find out who else I need to talk to, such as developers and testers. I open a tracking ticket that lists the SMEs, the status, and related tickets, so anyone can see where the document stands.
- **Draft:** I read earlier articles on similar changes to learn the history and stay consistent with how the topic was presented before. Then I write the first draft.
- **Verify with SMEs:** I hold one review meeting with all the SMEs so disagreements come up and are settled together, not in separate email threads. Afterward I send the updated draft to everyone who attended so they can confirm I captured each change.
- **Approve and publish:** I get written SME approval so the article can go into the release's combined draft. Then it goes through peer review and a final check against the template, the facts, and the grammar. If either changes the meaning of the text, the change goes back to the SME who approved it. Grammar and style fixes don't.

**Document Example:** [Merchant category code updates](merchant-classification-code-updates.md)

**In practice:** On a global payments platform, I also ran the tool that assembled each release's guide from individual articles and published the first draft to the writing team. Writers could see their articles in context and cross-check each other's work before review. Across two annual releases, none of my articles missed a review deadline or needed major rework after publication.

## Agile teams

On Agile teams, I'm part of the team. The documentation moves forward with the code and ships when the code ships.

```mermaid
flowchart LR
    A[Refine and plan] --> B[Write during the sprint]
    B --> C[Review with developers and testers]
    C --> D[Ship with the feature]
    D -.-> A
```

- **Refine and plan:** During backlog refinement, I flag the stories that need documentation so the effort is counted in the estimates. We agree that a story isn't done until its documentation is, and I take my tasks at sprint planning like everyone else.
- **Write during the sprint:** I follow the stand-ups, start drafting from specs and designs before the feature is finished, and raise blockers early.
- **Review with developers and testers:** I check the draft and the UI text with the developer or tester and apply their comments within the sprint.
- **Ship with the feature:** The documentation ships with the story. I show it at the sprint review and raise any documentation problems at the retrospective.

**Document Example:** [Batch update management](batch-update-management-interface-user-guide-article.md)

**In practice:** On a financial software product, I released the user guides and release notes every sprint, working with architects, consultants, engineers, and product owners.

## When things don't go to plan

- **An SME goes quiet before a deadline:** I escalate early through the project manager. I also ask whether another developer or tester on the change can review in their place, so the release doesn't depend on one person.
- **SMEs disagree:** I bring them into the same review and write down the decision in the tracking ticket. The document only says what the team has agreed. If they still can't agree, I ask the project manager, or the product owner on Agile teams, to decide.
- **The spec is incomplete or out of date:** I write down my questions and assumptions, check them against the build or with a tester, and mark anything still open in the draft so it can't be published by mistake.
- **The scope changes late:** I tell the team straight away what that does to the documentation, so dropping or delaying part of it is a decision the team makes on purpose and not a surprise at release.
- **The docs fall out of step after release:** When someone reports an error or the product changes, I update the article, ask the SME who owns that part to confirm the change, and record it in the tracking ticket.

## Tools and practices

- **Authoring:** MadCap Flare for modular, topic-based content, plus Markdown and XML.
- **Docs as code:** Git, pull request reviews, MkDocs, and GitHub Actions. This site is built that way. See [How this site is built](how-this-site-is-built.md).
- **Tracking and collaboration:** Jira, Azure DevOps, and Confluence.
- **AI:** I set up a Copilot agent that searches internal guides and published documents and tells writers whether an abbreviation needs spelling out at first use and how to write it. I also use Claude, Claude Code, and ChatGPT. For how I built it, see [Build an abbreviation agent in Copilot](copilot-terminology-agent.md).
- **Consistency:** The Microsoft Writing Style Guide, the Chicago Manual of Style, templates, and a shared glossary. See [Build a company glossary](company-glossary-guide.md).
