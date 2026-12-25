<div align="center">

[Deutsch](README.md)　/　**English**　 · 　[rootkid / code](https://github.com/rootkid-code)

![Kariluma · Which claims have evidence?](cover.en.svg)

# Kariluma · Pixel Perfect

`React` `TypeScript` `TanStack Start` `Zod` `Supabase` 

**Personal project · Prototype · Fictional example**

</div>

> A job calls for “experience automating reports”. The sample profile says only “prepared weekly reports in Excel”.

Kariluma, also developed under the project name Pixel Perfect, connects job analysis, profile matching and application drafting. The difficult part is turning a related experience into a precise claim.

## A match still needs evidence

An AI model can easily connect those phrases. One detail is missing. Was the report generated automatically or maintained by hand?

| Step | Decision in this example |
| :--- | :--- |
| **Supported** | “I prepared weekly reports in Excel.” |
| **Open question** | “Which steps in reporting did you automate?” |
| **Excluded in this example** | “I fully automated reporting.” The profile supplies no evidence for that claim. |

## Architecture and interaction

![Job listing → Profile matching → Gap review → Draft → Approval → Document](architecture.en.svg)

[Open full diagram](architecture.en.svg) · The highlighted step marks human review.

### Why profiles and drafts stay separate

A requirement belongs to the job. Evidence belongs to the selected profile. Editing a draft must never silently expand that profile. React and TanStack Start provide the workspace. Zod checks data structure. The applicant checks the truth of each claim against the evidence.

## Two design checks

**What happens when profiles change?**  
Evidence from another profile must not carry over without review.

**When is an application marked as sent?**  
Only after explicit confirmation. Creating a document never triggers automatic submission.

### How I would measure value

For a quality review I would trace each claim to evidence and count unresolved claims before approval.

---

This case study illustrates the functional architecture and expected behaviour. The source remains private. All graphics are conceptual diagrams.

[Deutsch](README.md)　/　**English**　 · 　[rootkid / code](https://github.com/rootkid-code)
