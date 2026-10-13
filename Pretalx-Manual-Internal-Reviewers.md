# REF UoA11 Output Review System: Internal Reviewer Manual

**Review round:** REF UoA11 Review 2026 (REF 2029, Unit of Assessment 11, Computer Science and Informatics)
**System:** a customised instance of pretalx, run by the Lincoln Centre for Autonomous Systems
**Organisers:** James Brown (UoA11 Lead) and Marc Hanheide (Deputy UoA11 Lead)
**Questions:** the REF UoA11 Team channel on Microsoft Teams, or the "Contact us" link at the foot of every page

---

## 1. What you are being asked to do

You have been assigned a set of research outputs from UoA11 colleagues. For each one, you read the output and record a quality assessment against the three REF criteria, **Originality**, **Significance** and **Rigour**, together with an **Overall** score and a written justification.

Your reviews feed into the internal calibration that informs output selection for REF 2029. They are not shared with the authors.

**Deadline:** the organisers will tell you the review deadline when they notify you of your allocation. The review round runs in two phases: the **Review** phase, which ends at the review deadline, followed by a **Selection** phase. During the Selection phase you can still open and amend your reviews, but please complete them by the review deadline unless the organisers tell you otherwise.

```mermaid
flowchart LR
    A["Organisers assign outputs<br/>and notify you"] --> B["Review phase:<br/>until the review deadline"] --> C["Selection phase:<br/>organisers make decisions"]
```

---

## 2. A note on terminology

The system is built on pretalx, which was designed for conference talk submissions. We have reworded the interface for REF purposes, so you will mostly see:

| You will see | Meaning |
|---|---|
| **Output** | A research output (paper, dataset, etc.) |
| **Author** | A UoA11 colleague who submitted the output |
| **Review round** | This REF review exercise |
| **Call for Outputs** | The form colleagues use to submit outputs |

A few screens still use the original conference wording, such as "session", "session type", "proposal" or "speaker". These mean the same things as above and can be ignored.

---

## 3. Logging in

You log in with your **University of Lincoln account**, via single sign-on. You do not need, and cannot create, a separate password for this system.

1. Go to **https://ref11.zrok.lcas.group/orga/event/ref-uoa11-review-2026/**
   (the public page at https://ref11.zrok.lcas.group/ref-uoa11-review-2026/login/ works too).
2. Click the blue **Login with Keycloak** button.
3. Sign in with your University email address and password, as you would for any University service.
4. You are returned to the review round's dashboard.

```mermaid
flowchart TD
    A["Open the review round link<br/>(step 1)"] --> B{"Blue Login with Keycloak<br/>button visible?"}
    B -- Yes --> C["Click Login with Keycloak"]
    B -- No --> W["Generic login page:<br/>use the link from step 1"] --> A
    C --> D["Sign in with University<br/>email and password"]
    D --> E{"Review menu shows<br/>your outputs?"}
    E -- Yes --> F["Start reviewing"]
    E -- No --> G["Contact the organisers"]
```

**Do not** type anything into the "Email address" and "Password" boxes above the Keycloak button. Those are for local accounts, which we do not use, and they will not accept your University password.

**Please avoid https://ref11.zrok.lcas.group/orga/login/.** That generic login page has no Keycloak button. If you land on it, use the link in step 1 instead.

Your account is created automatically the first time you log in. Your reviewer access comes from your University identity (the `ref-reviewer` role) or from the organisers adding you to the reviewer team. If you log in and cannot see the review area, or see no outputs, contact the organisers.

> **Tip:** bookmark the link in step 1. It is the only address you need.

---

## 4. Finding your assigned outputs

After logging in, open **Review** in the left-hand menu (or go directly to https://ref11.zrok.lcas.group/orga/event/ref-uoa11-review-2026/reviews/).

The review dashboard lists **only the outputs assigned to you**. You will not see other outputs in the review round. The table shows, for each output:

- the **Title** and **Authors**
- the number of **Reviews** it has received so far
- **Your score**, once you have reviewed it
- columns for **Median**, **Originality**, **Significance** and **Rigour**; reviewers cannot see each other's reviews, so these reflect your own scores only

Outputs you have not yet reviewed are the ones without a score in "Your score". When everything is done, the dashboard says **"You have no outputs left to review!"**

You can search by title or author, and use **Table options** to add columns such as "Self-assessment" or "figshare ID" if you find them useful.

> **You will not receive an email when outputs are assigned to you.** The system sends no notification for reviewer assignments. The organisers will let you know through Teams or by email when your allocation is ready.

---

## 5. Reviewing an output

Click an output's title to open it. The workflow for each output is:

```mermaid
flowchart TD
    S["Review dashboard"] --> O["Open next output<br/>without Your score"]
    O --> C{"Conflict of interest<br/>or own output?"}
    C -- Yes --> X["Tell the organisers;<br/>do not review"] --> S
    C -- No --> P{"PDF opens and<br/>is correct?"}
    P -- No --> PC["Post on the Comments tab<br/>and tell the organisers"] --> S
    P -- Yes --> R["Read the output"]
    R --> SC["Score Originality, Significance,<br/>Rigour and Overall"]
    SC --> T["Write the justification"]
    T --> SV["Save the review"]
    SV --> M{"Outputs left<br/>to review?"}
    M -- Yes --> S
    M -- No --> D["Done: dashboard says<br/>no outputs left to review"]
```

### 5.1 What you will see about the output

- **Output title** and **authors**. Author names are visible to reviewers in this exercise.
- **Output PDF.** Click the file link to download or open the full text. Authors uploaded this from the University repository (repository.lincoln.ac.uk).
- **figshare ID.** The output's identifier in the University repository, useful if you want the repository record or the published version.
- **Self-assessment.** The author's own star rating (0 to 4, in half-star steps).
- **100 words impact statement.** Optional; the author's summary of the output's significance or wider influence.

Please form your own judgement. The self-assessment is shown for context, and you should not anchor your scores to it.

### 5.2 Writing the review

The review form asks for four scores and a written review. **All four scores and the text are required**; the system will not save an incomplete review.

| Score | What it captures |
|---|---|
| **Originality** | The extent to which the output makes an important and innovative contribution to understanding and knowledge in the field |
| **Significance** | The extent to which the work has influenced, or has the capacity to influence, knowledge and scholarly thought, or policy and practice |
| **Rigour** | The intellectual coherence and integrity of the work, and the robustness and appropriateness of its concepts, analyses, sources, theories and methodologies |
| **Overall** | Your holistic star rating for the output |

Each score is chosen from a drop-down list running from **0 ("unclassified") to 4**, in **quarter-star steps** (0.25, 0.5, 0.75 and so on). Quarter steps let you express borderline judgements, for example 2.75 for an upper-borderline 3\*.

**The Overall score is not calculated automatically** from the three criteria. Enter it yourself as your considered overall rating. It is the score the system uses to rank outputs, and it is aggregated across reviewers by **median**.

In the text box, give a concise justification that covers each criterion. A useful pattern is:

- **Originality:** what is new, and how substantial the novelty is
- **Significance:** actual or likely influence on the field, practice or policy, with any evidence such as uptake, citations or deployment
- **Rigour:** soundness of method, evaluation and argument, and any notable weaknesses
- **Overall:** why you arrived at your overall star level, especially for borderline cases

Then save the review. You can return and edit it at any point while the review round is open.

### 5.3 Star level definitions

| Stars | REF definition |
|---|---|
| **4\*** | World-leading in terms of originality, significance and rigour |
| **3\*** | Internationally excellent in originality, significance and rigour, but falling short of the highest standards of excellence |
| **2\*** | Recognised internationally in terms of originality, significance and rigour |
| **1\*** | Recognised nationally in terms of originality, significance and rigour |
| **0 (unclassified)** | Falls below the standard of nationally recognised work, or does not meet the definition of research for REF |

Please refer to the full REF 2029 guidance and the University of Lincoln scoring guidance shared by the organisers for detailed descriptors of each level.

### 5.4 Comments on an output

Each output has a **Comments** tab. Use it to raise something with the organisers and the Central REF team, for example an unreadable or wrong PDF, a possible duplicate, or uncertainty about eligibility.

Comments are visible to the organisers, the Central REF team and other reviewers with access to that output. They are not visible to the authors. **Do not put your assessment in a comment**; assessments belong in the review form.

---

## 6. Things you cannot do (by design)

- **Review your own outputs.** If you are an author of an output, the system will not let you see or write reviews for it, and you will see a message saying so.
- **See other reviewers' scores or names.** Reviews are independent throughout the exercise.
- **See unassigned outputs.** Only outputs allocated to you are visible.
- **Accept, reject or tag outputs.** Selection decisions are made by the organisers.
- **See authors' private comments to the REF team.** These are visible to the organisers only.

---

## 7. Confidentiality

Treat everything you see in the system as **confidential**: the outputs, the authors' self-assessments and statements, and your own reviews. Do not discuss individual reviews with the authors concerned. If you become aware of a conflict of interest with an assigned output, for example a close collaborator or a line-management relationship, tell the organisers so that it can be reassigned.

---

## 8. Quick reference

| I want to... | Do this |
|---|---|
| Log in | Open https://ref11.zrok.lcas.group/orga/event/ref-uoa11-review-2026/ and click **Login with Keycloak** |
| See my outputs | Left menu: **Review** |
| Read the paper | Open the output and click the **Output PDF** file link |
| Score an output | Open the output, complete all four scores and the text, save |
| Change a review | Open the output again, edit and save |
| Flag a problem with an output | Use the output's **Comments** tab, or message the REF UoA11 Team channel |
| Check I'm finished | The Review dashboard says "You have no outputs left to review!" |

---

## 9. Troubleshooting

| Problem | What to do |
|---|---|
| No "Login with Keycloak" button | You are on the generic login page. Use the link in section 3. |
| "Registration is disabled for this event" | You tried to create a local account. Use **Login with Keycloak** instead. |
| Logged in, but no Review menu or no outputs | Your reviewer access or your assignments are not yet in place. Contact the organisers. |
| The PDF is missing, wrong or will not open | Add a comment on the output and let the organisers know. |
| The form will not save | Check that all four scores are selected and the review text is not empty. |
| "You're not allowed to review or see reviews for your own outputs" | You are an author of this output; it should not be assigned to you. Let the organisers know. |
