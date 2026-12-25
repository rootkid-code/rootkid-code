<div align="center">

[Deutsch](README.md)　/　**English**　 · 　[RepoPilot ↗](https://github.com/rootkid-code/repopilot-showcase/blob/main/README.en.md)　 · 　[rootkid / code](https://github.com/rootkid-code)

![RepoPilot · What will the next click do?](cover.en.svg)

# RepoPilot

`Electron` `React` `Git` `GitHub` `Docker` 

**Personal project · Prototype · Fictional example**

</div>

> “I have local changes and someone pushed to GitHub. Can I sync now?”

RepoPilot brings local projects, GitHub and checks into one Windows application. When both sides have changed, I want to know what a click will do before I make it.

## Two views of one decision

| Beginner | Advanced |
| --- | --- |
| What needs attention? | Which changes are local and which are on GitHub? |
| One clear next step | Command and impact in detail |

Protection mode starts with read-only access. The beginner view describes the situation in a sentence. The advanced view adds detail to the same decision. Users can start with the task and inspect the underlying command when needed.

## Why the interface never runs a command directly

![Interface, local core, approval, execution and journal](architecture.en.svg)

The React interface in Electron presents an action. A local core classifies it and manages the job. Git, GitHub and Docker each have their own integration. Both interface modes can share the same checks. Local tests and changes on GitHub remain separate actions.

### Before and after approval

1. **Overview** — Show local edits separately from new commits on GitHub.
2. **Decision** — Inspect the affected changes before writing. Cancel if the outcome is unclear.
3. **Verification** — After an approved action, read the project state again and check the journal.

> [!NOTE]
> The header illustrates protection mode in the graphite design. It does not show live status.

## When the happy path ends

**What if I cancel?**  
The selected write operation must not start without approval.

**What if a test fails?**  
Keep the failure attached to its project and run. A successful sync says nothing about the test result.

In a usability test I would ask people which files or remote data will change before they click. Their answer shows whether the interface communicates the impact.

---

This case study illustrates the functional architecture and expected behaviour. The source remains private. All graphics are conceptual diagrams.

[Deutsch](README.md)　/　**English**　 · 　[rootkid / code](https://github.com/rootkid-code)
