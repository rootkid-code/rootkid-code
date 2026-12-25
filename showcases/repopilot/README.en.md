<div align="center">

[Deutsch](README.md)　/　**English**　 · 　[rootkid / code](https://github.com/rootkid-code)

![RepoPilot · What will the next click do?](cover.en.svg)

# RepoPilot

`Electron` `React` `Git` `GitHub` `Docker` 

**Personal project · Prototype · Fictional example**

</div>

> “I have local changes and someone pushed to GitHub. Can I sync now?”

RepoPilot brings local projects, GitHub and checks into one Windows application. When both sides have changed, I want to know what a click will do before I make it.

## Explain the state first

Protection mode starts with read-only access. The beginner view describes the situation in a sentence. The advanced view adds detail to the same decision. Users can start with the task and inspect the underlying command when needed.

| Step | Decision in this example |
| :--- | :--- |
| **Overview** | Show local edits separately from new commits on GitHub. |
| **Decision** | Inspect the affected changes before writing. Cancel if the outcome is unclear. |
| **Verification** | After an approved action, read the project state again and check the journal. |

## Architecture and interaction

![Project view → Local core → Approval → Job → Verification → Journal](architecture.en.svg)

[Open full diagram](architecture.en.svg) · The highlighted step marks human review.

### Why the interface never runs a command directly

The React interface in Electron presents an action. A local core classifies it and manages the job. Git, GitHub and Docker each have their own integration. Both interface modes can share the same checks. Local tests and changes on GitHub remain separate actions.

## Two design checks

**What if I cancel?**  
The selected write operation must not start without approval.

**What if a test fails?**  
Keep the failure attached to its project and run. A successful sync says nothing about the test result.

### How I would measure value

In a usability test I would ask people which files or remote data will change before they click. Their answer shows whether the interface communicates the impact.

---

This case study illustrates the functional architecture and expected behaviour. The source remains private. All graphics are conceptual diagrams.

[Deutsch](README.md)　/　**English**　 · 　[rootkid / code](https://github.com/rootkid-code)
