# How I work

This is the process I follow when I write a client implementation notice, such as the [merchant classification sample](merchant-classification-code-updates.md) on this site.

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

```mermaid
flowchart TB
    subgraph prep["Prepare and draft"]
        direction LR
        A[Assignment] --> B[Understand] --> C[Research] --> D[First draft]
    end
    subgraph review["Review and release"]
        direction LR
        E[SME meeting] --> F[SME approval] --> G[Peer review] --> H[Publish check]
        G -->|Repeat until no comments| G
    end
    prep --> review
    classDef prepare fill:#E1F5EE,stroke:#0F6E56,color:#085041
    classDef release fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    class A,B,C,D prepare
    class E,F,G,H release
```
