# How I work

## Working with Waterfall teams

In Waterfall teams, I follow common steps to make sure the document is accurate and delivered on time (for an example of the resulting document, see [merchant classification sample](merchant-classification-code-updates.md)).

1. Receive the assignment and the initial contacts, usually a project manager and an architect.
2. Contact them to understand the change. Collect the available documentation (specification, conceptual approach) and the names of other contacts, such as developers and testers.
3. Create a tracking ticket that records the subject matter experts, the article status, and related tickets. Keep the status up to date throughout the process.
4. Research earlier notices on similar changes to learn the history of the change and how the topic was presented before.
5. Write a first draft from the information gathered.
6. Organize a meeting with the subject matter experts (SMEs), including the project manager, architect, developers, and testers, to verify the draft and make sure everyone agrees on the changes.
7. Follow up with the meeting participants, sending them the updated draft, to make sure all changes were captured correctly.
8. Send the draft to the assigned SMEs for approval to make sure the notice can be added to the combined draft of all notices for the release.
9. Send the draft for peer review, then apply the comments from the peer review and the SME review.
10. Check that the notice is ready to publish: free of errors, consistent with the template, and grammatically and factually accurate.

## Working with Agile teams

In an Agile team, I work alongside developers, and the documentation moves forward alongside the work.
In an Agile team, I work alongside the developers, and the documentation moves forward together with the work (for an example of the resulting document, see [batch update management guide](batch-update-management-interface-user-guide-article.md)).

1. Join backlog refinement. Flag which stories need documentation so the effort is included in the estimates.
2. Make documentation part of "done." Agree with the team that a task is complete only when its documentation is.
3. Plan the documentation work. Take on the documentation tasks at sprint planning, along with the development work.
4. Follow the team's progress. Attend the stand-ups, start drafting early from the specs or designs, and raise blockers quickly.
5. Write as the work progresses. Update the documentation during the sprint, not at the end.
6. Review with the team. Check the draft and the UI text with the developer or tester, and apply their comments within the sprint.
7. Deliver and reflect. Ship the documentation with the task, show it at the sprint review, and raise any documentation issues at the retrospective.

## How I read specs

Technical specifications are a great source for building user documentation, especially when there is no access to the product itself. Below are steps I follow when working with technical specifications.

1. Check the spec's version and owner. Note which version I'm using and who can answer my questions.
2. Read the whole spec for my audience. Start with what is in scope and out of scope, decide who the document is for, and note what the product must do and what limits it.
3. Check the status of each requirement. Some are still proposed or might be cut, and I don't want to document a feature that never ships.
4. List the gaps. Write down anything vague, assumed, or unclear, and ask the SMEs. Record who answered each question, and have the owner confirm the answers, so I can trace them later.
5. Check the existing docs. Reuse what I can.
6. Draft and trace. Sort the content into tasks, concepts, and references. Use the spec's terms and values, and make sure every requirement is either covered or left out on purpose.
7. Get it reviewed. SMEs check that it's accurate, and the owner approves it.
8. Keep it in sync. Update the docs when the spec changes.
