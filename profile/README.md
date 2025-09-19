# How to contribute ?

This document explains how GitHub repositories at Masai are organized, what they are used for, and how contributors (internal team + content creators) should work with them.

---

## **🎯 Purpose of This GitHub Organization**

- Every repository in this GitHub org represents **one distinct batch** of a program.
- **Content creators** get collaborator access to contribute learning content.
- **Internal team members** are responsible for review, approvals, and overall repo ownership.
- This system ensures content is structured, reviewed, and tracked consistently across all batches.

---

## **🏗️ Repository Ownership**

- **Created by:** Lead Curriculum team (to keep naming consistent).
- **Owned by:** Internal team responsible for that batch.
- **Collaborators:** Content creators assigned to that batch.

---

## **📝 Repository Naming Convention**

Repos follow this strict format:

```markdown
[InstituteCode]_[ProgramCode]_[BatchCode]
```

- **Institute Code (6 letters):** e.g. iitrop, bitsom, iimmum
- **Program Code (4 letters):** e.g. miai (Minor in AI), pmai (Product Management with Agentic AI)
- **Batch Code (YYMM):** start date of batch (Year + Month), e.g. 2408 = Aug 2024

**Example:**

**\*iitrop_miai_2408** = IIT Ropar, Minor in AI, Aug 2024 batch\*

---

## **📂 Repository Structure**

Each repository follows the same folder hierarchy:

1. **Semester / Module / Trimester level**
   - Example: semester-1/, module-3/
2. **Week level**
   - Example: w38/, w39/
   - Week numbering is **continuous ( start of program is week 1 )** and **only for weeks with content**.
     - If no content in week 39, the next folder may still be w40.
3. **Session level**
   - Example: `session-2*250919`/\*(session folder includes unique identifier with a date stamp: YYMMDD)\_
   - In `session-n_yymmdd`, if there are any images or additional files to be referenced in the markdown, they should be placed directly within the same folder.
4. **Content files (Markdown format, exact names required from external contributors):**
   - [pre-read.md](http://pre-read.md/)
   - [notes.md](http://notes.md/)
   - [assignment.md](http://assignment.md/)
   - [editorial.md](http://editorial.md/)

---

## **🔄 Contribution Workflow**

1. **Topics shared** → Internal team assigns topics & subtopics through **GitHub Projects & Issues Assigned (Kanban board)**.
2. **Folder creation** → Internal team members create required **semester, week, and session folders** (with unique session identifiers).
   - They also add `.keep` or `.gitkeep` files to make empty folders accessible to contributors.
3. **Content creation** → External contributors add content files (`.md` format only) inside the session folders.
   - _Only markdown files are allowed unless explicitly exempted by the Masai internal team._
4. **Pull Request (PR)** → Each session’s content = **one PR**.
5. **Review & Approval** →
   - Internal team reviews PR.
   - If **approved**, it’s merged into main.
   - If **rejected**, feedback is given and PR is closed.
6. **Project tracking** → Once PR is merged, the related card in GitHub Projects is marked **done**.

---

## **✅ Quality Checks**

PRs will be reviewed on these criteria:

1. **Structure** → Files and folders follow the required format.
2. **Quality** → Content is clear, professional, and complete.
3. **Relevance** → Content matches the topics shared by the internal team.

---

## **🔑 Access Management**

- **Internal team members** manage collaborator access for each repo.
- **Content creators** will only be added to the repos they are working on.

---

## **📂 Example Folder Tree**

Here’s a sample structure of how a batch repo should look:

```markdown
iitrop_miai_2408/ # Repo = Batch
├── semester-1/ # Semester / Module / Trimester
│ ├── w01/ # Week folder (continuous numbering)
│ │ ├── session-1_250901/ # Session folder with unique identifier (YYMMDD)
│ │ │ ├── pre-read.md
│ │ │ ├── notes.md
│ │ │ ├── assignment.md
│ │ │ └── editorial.md
│ │ ├── session-2_250903/
│ │ │ ├── pre-read.md
│ │ │ ├── notes.md
│ │ │ ├── assignment.md
│ │ │ └── editorial.md
│ │ └── session-3_250905/
│ │ ├── pre-read.md
│ │ ├── notes.md
│ │ ├── assignment.md
│ │ └── editorial.md
│ ├── w02/
│ │ └── session-1_250908/
│ │ ├── pre-read.md
│ │ ├── notes.md
│ │ ├── assignment.md
│ │ └── editorial.md
│ └── w03/
│ └── session-1_250910/
│ ├── pre-read.md
│ ├── notes.md
│ ├── assignment.md
│ └── editorial.md
└── semester-2/
├── w38/
│ └── session-1_250915/
│ ├── pre-read.md
│ ├── notes.md
│ ├── assignment.md
│ └── editorial.md
└── w39/
├── session-1_250917/
│ ├── pre-read.md
│ ├── notes.md
│ ├── assignment.md
│ └── editorial.md
└── session-2_250919/
├── pre-read.md
├── notes.md
├── assignment.md
└── editorial.md
```

## **Do’s & Don’ts**

### **✅ Do’s**

- **Follow repo naming convention**: `[Institute]_[Program]_[BatchCode]`
- **Use the correct folder structure**: Semester → Week → Session (with unique ID) → Files
- **Always use exact file names**:
  - `pre-read.md`
  - `notes.md`
  - `assignment.md`
  - `editorial.md`
- **Raise one PR per session** (not per week or semester)
- **Check GitHub Projects** for assigned topics before creating content
- **Add content only in markdown format** (.md files, unless exempted by internal team)
- **Wait for internal team review** before considering content “done”
- **Mark project tasks as complete** once PR is merged
- **Internal team must create folders** and add `.keep` or `.gitkeep` for accessibility

---

### **❌ Don’ts**

- ❌ Don’t create new repos yourself (only Lead Curriculum does this)
- ❌ Don’t skip the folder structure (no dumping files in root or wrong folders)
- ❌ Don’t rename files (stick to the exact file names provided)
- ❌ Don’t mix multiple sessions in one PR
- ❌ Don’t upload non-markdown files unless specifically requested by internal team
- ❌ Don’t push directly to main — always use a PR
- ❌ Don’t ignore feedback on rejected PRs — fix and resubmit

---

## **🚀 In Summary**

- One repo = one batch.
- Repos are named: `[Institute]_[Program]_[BatchCode]`.
- Structure = Semester → Week → Session (with unique date ID) → Files.
- Each session’s content = one PR.
- Internal team creates folders and reviews content.
- External contributors add **only markdown files**.
- GitHub Projects is used to assign and track progress.
