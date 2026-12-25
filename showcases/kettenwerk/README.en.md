<div align="center">

[Deutsch](README.md)　/　**English**　 · 　[Kettenwerk ↗](https://github.com/rootkid-code/kettenwerk-showcase/blob/main/README.en.md)　 · 　[rootkid / code](https://github.com/rootkid-code)

![Kettenwerk · From a rubbing brake to a work order](cover.en.svg)

# Kettenwerk

`React` `TypeScript` `Supabase` `n8n` `Gemini` 

**Personal project · Prototype · Fictional example**

</div>

<table><tr><td width="46%"><img src="https://raw.githubusercontent.com/rootkid-code/kettenwerk-showcase/main/workshop.webp" width="100%" alt="Original Kettenwerk artwork, gravel bike in the workshop"/></td><td width="54%"><h3>“My bike still brakes, but something rubs at the front. Would Friday work?”</h3><p>On the phone this sounds like a booking. The workshop has only a symptom and a preference. Kettenwerk connects intake, scheduling and handover so that distinction survives a shift change.</p></td></tr></table>

## Following a work order through the shop

![Request, intake, planning, inspection and handover](architecture.en.svg)

Ketty, the AI assistant, can organise a message for intake. A mechanic examines the bike and records the findings. Only then can the team estimate the work and parts required.

- **Intake** — Keep “something rubs at the front”. Leave bike type and cause open.
- **Planning** — Show Friday as a preference. Check capacity and parts before committing.
- **Handover** — Review findings, agreed work and final inspection together.

## One job, several perspectives

Customers want to know when their bike is ready. Mechanics also need findings, parts and time estimates. I designed separate views around a shared work order. React provides the views, Supabase holds job data, Gemini helps organise requests and n8n connects selected process steps.

<details>
<summary><strong>Two exceptions at the service desk</strong></summary>

**What if no date is given?**  
Intake should still work. An absent preference must never become a booking.

**What if extra work comes up?**  
The workshop records additional work separately and requests approval.

</details>

## The pilot question

For a pilot I would measure time from first message to reviewable work order and the number of follow-up questions.

---

This case study illustrates the functional architecture and expected behaviour. The source remains private. All graphics are conceptual diagrams.

[Deutsch](README.md)　/　**English**　 · 　[rootkid / code](https://github.com/rootkid-code)
