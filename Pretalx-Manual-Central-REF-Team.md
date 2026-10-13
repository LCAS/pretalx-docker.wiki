# REF UoA11 Output Review System: Central REF Team Manual

**Review round:** REF UoA11 Review 2026 (REF 2029, Unit of Assessment 11, Computer Science and Informatics)
**System:** a customised instance of pretalx, run by the Lincoln Centre for Autonomous Systems
**Organisers:** James Brown (UoA11 Lead) and Marc Hanheide (Deputy UoA11 Lead)
**Questions:** the REF UoA11 Team channel on Microsoft Teams, or the "Contact us" link at the foot of every page

---

## 1. Your role in the system

As a member of the **Central REF team**, you support the UoA11 output review by managing the outputs themselves: checking and completing their records, keeping files and metadata correct, managing authors, monitoring progress, and producing data exports.

You **cannot review outputs**: you cannot write reviews or read individual reviews on an output's page.

| You can | You cannot |
|---|---|
| View, search and filter all outputs | Write or edit reviews |
| Add outputs on behalf of authors | Open an output's Reviews tab |
| Edit output titles, files and custom fields | Change teams or permissions |
| Add and remove authors on an output | See authors' private "Comments" to the organisers |
| Apply tags and write internal notes | |
| Withdraw outputs (when instructed) | |
| See review progress and aggregate scores on the Review dashboard | |
| Export outputs, authors and reviews as CSV (section 9) | |
| Post comments on outputs | |
| Compose and send emails (**only with organiser agreement**, see section 8) | |

### The review process at a glance

```mermaid
flowchart LR
    subgraph AU["Authors"]
        A1["Submit output via<br/>Call for Outputs"]
    end
    subgraph CT["Central REF team"]
        C0["Add outputs on<br/>authors' behalf"]
        C1["Check and complete<br/>output records"]
        C2["Monitor review<br/>progress"]
        C3["Export outputs<br/>and reviews"]
    end
    subgraph OR["Organisers"]
        O1["Assign reviewers"]
        O2["Selection decisions"]
    end
    subgraph RV["Reviewers"]
        R1["Review assigned outputs<br/>by the review deadline"]
    end
    A1 --> C1
    C0 --> C1
    C1 --> O1 --> R1 --> C2 --> C3 --> O2
```

### Areas you can access but must not change

To allow you to export data, your team has the **"Can change event settings"** permission. pretalx has no export-only permission, so this also gives you access to the review round's configuration. **The following areas are reserved for the organisers. Please look but do not change anything there:**

- **Settings** (all pages: General, Review, Email, Widget, Plugins, Keycloak)
- **Review settings**, including review phases, deadlines and score categories
- **Review > Assign reviewers**, including importing assignments
- **Call for Outputs** (Editor, Settings, Custom fields, Session types, Access codes)
- **Emails > Templates**
- **Schedule** pages, other than the Export page described in section 9

Changes in these areas can affect every reviewer and author at once, for example by altering scores, hiding outputs from reviewers or sending emails. If something there looks wrong, tell the organisers.

---

## 2. A note on terminology

The system is built on pretalx, which was designed for conference talk submissions. We have reworded the interface for REF purposes:

| You will see | Meaning |
|---|---|
| **Output** | A research output (paper, dataset, etc.) |
| **Author** | A UoA11 colleague linked to the output |
| **Review round** | This REF review exercise |
| **Call for Outputs** | The form colleagues use to submit outputs |

Some screens still use the original conference wording, such as "session", "session type", "speaker", "proposal", "room" or "schedule". "Session" and "proposal" mean output; "speaker" means author. Room, schedule, duration and "featured" have no role in the REF exercise and should be left empty.

---

## 3. Logging in

You log in with your **University of Lincoln account**, via single sign-on.

1. Go to **https://ref11.zrok.lcas.group/orga/event/ref-uoa11-review-2026/**
2. Click the blue **Login with Keycloak** button.
3. Sign in with your University email address and password.
4. You are returned to the review round's dashboard.

Do not use the "Email address" and "Password" boxes; local accounts are not used. 

Your access is granted by the organisers adding you to the *Central REF team (limited)* team. If you log in and do not see the **Outputs** menu, contact the organisers.

> **Tip:** bookmark the link in step 1.

---

## 4. How outputs come into the system

Each output record is made up of:

| Field | Notes |
|---|---|
| **Output title** | Required |
| **Session type** | Always **Research Output** (the only type) |
| **Authors** | UoA11 colleagues linked to the output; at least one |
| **Tags** | Optional: `authors_left`, `is_review`, `part_of_ics` (see section 6.3) |
| **Output PDF** | Required; the full text, uploaded from repository.lincoln.ac.uk; maximum 10 MB |
| **figshare ID** | Required; the output's numeric ID in the University repository |
| **Self-assessment** | Required; the author's own star rating, 0 to 4 in half-star steps |
| **100 words impact statement** | Optional; at most 100 words |
| **Comments** | Optional; the author's private note to the organisers. Visible to the organisers only, so you will not see it. |

Many outputs are submitted by authors themselves through the **Submit an output** link on the public page or by the organisers. You may also add outputs on an author's behalf (section 6.2).

The Output PDF, figshare ID and impact statement are all **visible to reviewers**, so their accuracy matters. The self assessment is hidden from reviewers.

---

## 5. Finding your way around

The left-hand menu contains the areas you will use:

| Menu | What it is for |
|---|---|
| **Dashboard** | Overview: number of outputs, authors, and recent activity |
| **Outputs > Outputs** | The list of all outputs; your main working area |
| **Outputs > Tags** | The tags that can be applied to outputs |
| **Outputs > Statistics** | Charts of outputs over time and by state |
| **Outputs > Export** | CSV export of outputs (section 9.1) |
| **Review** | Review progress dashboard (read-only for you) |
| **Review > Export reviews** | CSV export of reviews (section 9.3) |
| **Authors** | All authors, with links to their outputs |
| **Authors > Export** | CSV export of authors (section 9.2) |
| **Emails** | Outbox, compose, sent emails and templates (see section 8) |

The other menu entries, including **Settings**, **Call for Outputs**, **Review > Assign reviewers**, **Schedule** and **Rooms**, are reserved for the organisers (see section 1).

---

## 6. Working with outputs

### 6.1 Finding and checking outputs

Open **Outputs > Outputs**. The list shows each output's title, authors and **state**.

- Use **Search** for titles or author names.
- Filter by **State** (for example *Submitted* or *Withdrawn*) and by **Tags**.
- Use **Table options** to add columns, such as custom field answers, and to sort the list.
- The list is paginated; check the page controls at the bottom.

Click an output's title to open it. The output page has these tabs:

| Tab | Contents |
|---|---|
| **Content** | Title, session type, tags, internal notes and all custom fields, including the PDF. This is where you edit. |
| **Authors** | The authors linked to the output; add or remove authors here |
| **Reviews** | Not available to you |
| **Comments** | Discussion between organisers, the Central REF team and reviewers |
| **History** | A full change log: who changed what, and when |

**A useful completeness check for each output:**

- The PDF opens and is the correct, final version of the output.
- The figshare ID matches the repository record for this output.
- All UoA11 authors are listed.
- A self-assessment is present.
- The appropriate tags are applied.
- There is no duplicate record of the same output (search by title, or compare figshare IDs).

The same check, with the fix for each problem:

```mermaid
flowchart TD
    S["Open output"] --> P{"PDF opens and is<br/>the final version?"}
    P -- No --> P1["Upload correct PDF<br/>(Content tab)"] --> F
    P -- Yes --> F{"figshare ID matches<br/>repository record?"}
    F -- No --> F1["Correct figshare ID"] --> A
    F -- Yes --> A{"All UoA11 authors<br/>listed?"}
    A -- No --> A1["Add authors<br/>(Authors tab)"] --> SA
    A -- Yes --> SA{"Self-assessment<br/>present?"}
    SA -- No --> SA1["Agree it with the author<br/>and enter it"] --> T
    SA -- Yes --> T{"Tags correct?"}
    T -- No --> T1["Apply tags"] --> D
    T -- Yes --> D{"Duplicate of<br/>another record?"}
    D -- Yes --> D1["Withdraw the duplicate<br/>(section 6.5)"]
    D -- No --> OK["Record complete"]
```

### 6.2 Adding an output on an author's behalf

1. Go to **Outputs > Outputs** and click **Add new session or output**.
2. Enter the **Output title**.
3. Leave **Output state** as *submitted*.
4. Under **Speaker**, enter the author's **University email address** and their name. Only one author can be entered here; add co-authors afterwards (section 6.4).
5. Leave **Schedule** (room, start, end) empty.
6. Leave **Session type** as *Research Output*. Ignore **Duration** and the "featured sessions" option.
7. Apply any **Tags** and add **Internal notes** if helpful.
8. Complete the **Custom fields**: upload the Output PDF and enter the figshare ID and self-assessment (agree the self-assessment with the author), and the impact statement if available.
9. Save.

If the author has never logged in, an account is created for them automatically from their email address, and they can log in with Keycloak afterwards. Any invitation email pretalx generates is held in the **Outbox** and is not sent automatically (see section 8).

> **Always use the author's University email address**, the one they use for Keycloak. Using a personal or alternative address creates a second, disconnected account.

### 6.3 Editing an output

Open the output, make the changes on the **Content** tab, and click **Save**. Common edits:

- **Replacing the PDF:** upload the new file in the Output PDF field.
- **Correcting the figshare ID or title.**
- **Tags:**
  - `authors_left`: the author or authors have left the University
  - `is_review`: the output is a review or survey article
  - `part_of_ics`: the output underpins an Impact Case Study
- **Internal notes:** short notes for the organisers, visible to organisers and yourself but never to reviewers.

Every change is recorded in the output's **History** tab.

> Authors can no longer edit their own outputs while the review phases are running, so corrections they request will come to you.

### 6.4 Managing authors

On an output's **Authors** tab you can:

- **Add author:** enter the colleague's University email address and name.
- **Remove** an author linked in error.
- **Edit** an author's display name.

Remember that pretalx prevents reviewers from reviewing outputs they are authors of. Complete author lists therefore also protect the review process, so please keep them accurate.

### 6.5 Withdrawing outputs

If an output should leave the exercise, for example a duplicate or an ineligible output, **withdraw** it rather than delete it:

1. Open the output.
2. Click the state indicator at the top (it shows *submitted*) and choose **withdrawn**.

Withdrawn outputs remain in the system, can be found with the State filter, are excluded from review, and can be restored by the organisers if needed.

The diagram shows which state changes are yours and which are reserved for the organisers:

```mermaid
stateDiagram-v2
    direction LR
    state "not accepted" as rejected
    [*] --> submitted: author submits or Central team adds
    submitted --> withdrawn: Central team, when instructed
    withdrawn --> submitted: organisers restore
    submitted --> accepted: organisers only
    submitted --> rejected: organisers only
    accepted --> confirmed: organisers only
```

> **Do not use "accepted", "confirmed", "not accepted" or "cancelled"**. These are selection decisions reserved for the organisers, and some of them generate decision emails to authors.
> **Do not delete outputs.** Deletion is permanent and removes the output's history.

---

## 7. Monitoring review progress

The **Review** dashboard lists all submitted outputs with:

- the **number of reviews** each has received
- aggregate scores (**Median**, **Originality**, **Significance**, **Rigour**) once reviews exist

You can use this to see which outputs still lack reviews, and to filter by state and tags. You cannot open, write or change individual reviews. Reviewer allocation is handled by the organisers; please pass allocation issues to them rather than using **Assign reviewers** yourself.

**Phases and deadlines:** the review round runs in two phases, a **Review** phase that ends at the review deadline, followed by a **Selection** phase. The organisers set and communicate the deadlines.

**Comments:** each output's **Comments** tab is shared with the organisers and that output's reviewers. Reviewers may use it to flag problems, such as a broken PDF. Please check comments on outputs you are working on and reply there.

---

## 8. Emails: please read before using

Your team has technical access to the **Emails** area, but **please do not send any email from the system without prior agreement from the organisers.**

How emails work in this system:

- **Outbox:** many automatic emails (for example author invitations and acceptance or rejection decisions) are **not sent immediately**. They are placed in the Outbox as drafts and are only sent when someone clicks send. **Do not send Outbox emails**; the organisers will review and send or discard them.
- **Compose emails:** composes new emails to authors. The "Send now" option sends immediately and cannot be recalled.
- **Send email to authors** (on an output page) composes an email to that output's authors.
- **Sent emails:** a record of what has gone out.
- **Templates:** please do not change these.

Note that reviewers receive **no automatic email** when outputs are assigned to them; the organisers notify them separately.

---

## 9. Exporting outputs, authors and reviews as CSV

The system can export three kinds of data as **CSV** files, which open directly in Excel: outputs, authors and reviews. JSON is also offered, but CSV is the format to use for spreadsheet work.

**Which export do I need?**

```mermaid
flowchart TD
    Q{"What do you need?"}
    Q -- "One row per output:<br/>metadata, self-assessment,<br/>median Overall score" --> E1["Outputs > Export<br/>(section 9.1)"]
    Q -- "Authors and their<br/>email addresses" --> E2["Authors > Export<br/>(section 9.2)"]
    Q -- "Scores per criterion<br/>and review text" --> E3["Review > Export reviews<br/>(section 9.3)"]
    E1 --> J["Combine in Excel<br/>using the output ID"]
    E2 --> J
    E3 --> J
```

All three exports work the same way:

1. Open the export page (see each subsection below).
2. Choose **which records** to include.
3. Tick the **fields** (columns) you want. Every export also includes an **ID** column with the output or author code (for example `CFDYDQ`), which is the reliable key for matching rows between exports.
4. Under **Export format**, choose **CSV export**.
5. For the outputs and authors exports, choose a **Data delimiter**. This controls how several values in one cell are separated, for example several authors of one output. **Comma** is easier to read in Excel; **Newline** is safer if names may contain commas.
6. Start the export and save the downloaded file.

### 9.1 Outputs export

**Where:** left menu **Outputs > Export** (the same page is also reached via **Schedule > Export**; it is pretalx's "schedule export" page, and the schedule options on it can be ignored).

**Which outputs:** the **Target group** field. Choose **All**, or one or more states. During the review, choose **submitted** to leave out withdrawn outputs.

**Useful fields:**

| Field | Contents |
|---|---|
| **ID** (always included) | The output code |
| **Output title** | The title |
| **State** | submitted, withdrawn, etc. |
| **Tags** | `authors_left`, `is_review`, `part_of_ics` |
| **Internal notes** | Notes added by the REF team |
| **Created** | When the record was created |
| **Author IDs** / **Author names** | The authors linked to the output |
| **Median score** | Median of the reviewers' **Overall** scores, once reviews exist |
| **Average (mean) score** | Mean of the reviewers' **Overall** scores, rounded to one decimal place |
| "**Output PDF**" | A link to the uploaded PDF |
| "**figshare ID**" | The repository ID |
| "**Self-assessment**" | The author's self-assessment |
| "**100 words impact statement**" | The impact statement, if given |

Custom fields appear in quotation marks at the end of the field list. The authors' private "Comments" field is only offered to the organisers.

Fields such as abstract, description, notes, duration, room, start and end, resources and "do not record" belong to pretalx's conference functions; they are empty in this exercise and can be left unticked.

> The outputs export gives only the **median and mean Overall** score. For the separate Originality, Significance and Rigour scores, use the reviews export.

### 9.2 Authors export

**Where:** left menu **Authors > Export**.

**Which authors:** **All**, or only authors with accepted and confirmed outputs. During the review, choose **All**.

**Useful fields:** name, **email**, **Output IDs** and **Output titles** (the outputs each author is linked to). The output IDs let you match authors to the outputs export.

### 9.3 Reviews export

**Where:** left menu **Review > Export reviews**.

**Which reviews:** the **Output** field offers **All**, or only outputs in the accepted, confirmed or not accepted states. Until selection decisions are made, all outputs are in the *submitted* state, so choose **All**.

The file contains **one row per review**, so an output with three reviews appears on three rows. Available fields:

| Field | Contents |
|---|---|
| **ID** (always included) | The output code |
| **Output ID** / **Output title** | The reviewed output |
| **Score** | The review's total score, which in this configuration equals the **Overall** score |
| **Score in "Overall"** | The reviewer's Overall score |
| **Score in "Originality"** | The reviewer's Originality score |
| **Score in "Significance"** | The reviewer's Significance score |
| **Score in "Rigour"** | The reviewer's Rigour score |
| **Text** | The written review |
| **Created** / **Updated** | When the review was written and last changed |
| **Reviewer name** / **Reviewer email** | Who wrote the review |

Scores run from 0 (unclassified) to 4 in quarter-star steps.

> **Important limitations:**
> - The export **leaves out reviews of any output on which the person exporting is an author**. An export made by someone who is also a UoA11 author is therefore incomplete. For a complete review export, ask a team member who is not an author on any output, or combine exports from two people.
> - The reviews export includes the full review **text**, and optionally reviewer names and emails, even though you cannot read reviews in the system itself. Treat it as the most sensitive file the system produces: export it only when the organisers ask for it, include reviewer details only when needed, and never share it with authors.

### 9.4 Working with the files

- To combine outputs and reviews in Excel, match the reviews export's **Output ID** column to the outputs export's **ID** column, for example with XLOOKUP or a pivot table.
- Exports are a **snapshot** at the time of download. Re-export rather than editing an old file when you need current figures.
- Store exported files only on University systems (see section 10).

---

## 10. Data protection and confidentiality

The system holds unpublished assessments and personal information, including self-assessments and author details. Please:

- treat all outputs, self-assessments, scores and comments as **confidential**
- do not share scores or reviewer information with authors
- do not download or export data unless asked to by the organisers, and store any exports securely on University systems

---

## 11. Quick reference

| I want to... | Do this |
|---|---|
| Log in | Open https://ref11.zrok.lcas.group/orga/event/ref-uoa11-review-2026/ and click **Login with Keycloak** |
| Find an output | **Outputs > Outputs**, then search or filter |
| Fix a PDF or figshare ID | Open the output, **Content** tab, edit, **Save** |
| Add a co-author | Open the output, **Authors** tab, **Add author** |
| Add an output for an author | **Outputs > Outputs > Add new session or output** |
| Remove a duplicate | Open it, change state to **withdrawn** |
| See who changed something | Open the output, **History** tab |
| Check review progress | **Review** dashboard, "Reviews" column |
| Export outputs as CSV | **Outputs > Export** |
| Export authors as CSV | **Authors > Export** |
| Export reviews as CSV | **Review > Export reviews** |
| Raise something with the organisers | Output **Comments** tab, or the REF UoA11 Team channel |

---

## 12. Troubleshooting

| Problem | What to do |
|---|---|
| No "Login with Keycloak" button | You are on the generic login page. Use the link in section 3. |
| Logged in but no Outputs menu | Your team membership is missing. Contact the organisers. |
| "Please do not upload files larger than 10.0MB" | Ask the author or the repository team for a compressed PDF. |
| An author says they cannot edit their output | Expected during the review phases; make the change for them. |
| An author appears twice in the Authors list | They probably have two accounts (different email addresses). Tell the organisers. |
| A reviewer reports they cannot review an output | They may be an author of it. Check the Authors tab and tell the organisers. |
| Something was changed in error | Check the **History** tab to see the previous values, then correct it. |
| No Export entries in the menu | Log out and back in; if they are still missing, contact the organisers. |
| "Please select a delimiter for your CSV export" | Choose Comma or Newline under **Data delimiter**. |
| The reviews export is missing some outputs | You are an author of those outputs; see the limitations in section 9.3. |
| You changed a setting by mistake | Tell the organisers immediately, stating which page and what you changed. |
