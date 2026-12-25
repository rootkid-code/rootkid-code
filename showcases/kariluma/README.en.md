<div align="center">

[Deutsch](README.md)　/　**English**　 · 　[Kariluma ↗](https://github.com/rootkid-code/kariluma-showcase/blob/main/README.en.md)　 · 　[rootkid / code](https://github.com/rootkid-code)

![Kariluma · Which claims have evidence?](cover.en.svg)

# Kariluma · Pixel Perfect

`React` `TypeScript` `TanStack Start` `Zod` `Supabase` 

**Personal project · Prototype · Fictional example**

</div>

Kariluma, also developed under the project name Pixel Perfect, connects job analysis, profile matching and application drafting. The difficult part is turning a related experience into a precise claim.

## Putting one claim to the test

> A job calls for “experience automating reports”. The sample profile says only “prepared weekly reports in Excel”.

An AI model can easily connect those phrases. One detail is missing. Was the report generated automatically or maintained by hand?

> [!TIP]
> **Supported**  
> “I prepared weekly reports in Excel.”

> [!IMPORTANT]
> **Open question**  
> “Which steps in reporting did you automate?”

> [!CAUTION]
> **Excluded in this example**  
> “I fully automated reporting.” The profile supplies no evidence for that claim.

## Why profiles and drafts stay separate

![Job and profile, comparison, follow-up, draft and approval](architecture.en.svg)

A requirement belongs to the job. Evidence belongs to the selected profile. Editing a draft must never silently expand that profile. React and TanStack Start provide the workspace. Zod checks data structure. The applicant checks the truth of each claim against the evidence.

### What belongs in the draft?

**What happens when profiles change?**  
Evidence from another profile must not carry over without review.

**When is an application marked as sent?**  
Only after explicit confirmation. Creating a document never triggers automatic submission.

**Quality criterion** — For a quality review I would trace each claim to evidence and count unresolved claims before approval.

---

This case study illustrates the functional architecture and expected behaviour. The source remains private. All graphics are conceptual diagrams.

[Deutsch](README.md)　/　**English**　 · 　[rootkid / code](https://github.com/rootkid-code)
