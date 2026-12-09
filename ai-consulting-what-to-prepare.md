# AI consulting prep: Rehearse one CRM write before the first call

This is a developer lab for the person who will have to connect a model to a system their team already uses. Pick one field the model might update after a call. Bring a fake record, the proposed change and the rule for who can approve it. By the end you'll have a small rehearsal you can run during the consultation: someone edits the record after a draft is prepared, then the old approval arrives. The rehearsal uses SQLite in memory. It doesn't call a model, connect to a CRM or need client data.

[Workflow](#draw-the-write-boundary) · [Local rehearsal](#run-the-rehearsal) · [First-call notes](#what-to-bring-to-the-call)

![Mat Intellect cover for preparing for an AI consulting call](https://dxggowrfyirnanabowhr.supabase.co/storage/v1/object/public/site-images/site-ai-consulting-what-to-prepare-1796820071.jpg)

## Draw the write boundary

In my AI Automation case study, a call recording becomes a transcript, a summary, tasks and an updated record in Notion. The project uses Whisper and Python. A 57-minute call takes about 10 minutes to transcribe, and about 40 calls went through the system. Those figures tell you how long one transcription took and how much work went through the system at the time of the write-up. They don't tell you what your integration should do when two people touch the same record. The diagrams below are for the lab, not a description of how my Notion integration handles approvals.

For the rehearsal, use a draft that proposes changing a follow-up status to "Needs quote". Give the drafting step a read-only view of the record and the evidence it needs to explain the change. Keep the writer separate: it takes an approved draft and checks that the record is still at the revision the reviewer saw. Someone can look at the proposed update without handing the model credentials that can change the CRM.

```text
Architecture: who can write

[Call notes] -> [Draft step] -> [Review screen] -> [Writer] -> [CRM]
                     ^                                 |
                     |                                 v
              [Read-only snapshot]               [Write outcome]
```

Pick the destination before deciding which parts to automate. In this example the destination is one status field on an existing record, so the writer has no reason to create a customer, send a message or schedule anything. If the reviewer wants to change the draft, treat the edited version as a new proposal. Otherwise the audit trail can say someone approved one value when the writer sent another.

![A sheet of paper being passed across a table with open notebooks](https://images.pexels.com/photos/6787057/pexels-photo-6787057.jpeg)

## Walk through the stale draft

Use a synthetic record with the status "Waiting" and revision 7. The draft has the record ID, the proposed value and the revision it was based on. In a review screen, show the current value and proposal together with a short source excerpt. The revision is for the writer; the excerpt is for the person deciding whether the proposed change makes sense. Neither takes the other's place.

```text
Data flow: fields that cross the boundary

Record snapshot     C-01 | revision 7 | Waiting
        +
Synthetic evidence  "Please send a quote for the revised scope."
        |
        v
Draft               C-01 | expected revision 7 | Needs quote
        |
        v
Reviewer decision   approve this draft or leave the CRM untouched
        |
        v
Write outcome       applied or no change
```

Now make a conflicting edit: someone marks the record "Closed" while the proposal is waiting for review. The writer should leave "Closed" alone. Put the latest value next to the old proposal and let the reviewer decide whether the action still belongs on that record. Refreshing the revision behind the scenes and submitting the same proposal again would skip that decision.

```text
Sequence: a human edit lands first

Draft reads Waiting (rev 7)
    |
    +-- Staff edit saves Closed (rev 8)
    |
    +-- Approval arrives for draft based on rev 7
            |
            v
        Conditional update changes zero rows; Closed stays in place
```

## Run the rehearsal

Save this as `rehearse_write.py` in a scratch directory and run `python3 -I -B rehearse_write.py`. The example was tested with Python 3.14.9 and SQLite 3.53.1. It uses the standard library's `sqlite3` module and a database that disappears when the connection closes. There are no packages to install, credentials to set or files for the script to update. Each test starts with a fresh record. Calling `apply` stands in for a reviewer approving the same fixed proposal.

```python
import sqlite3
from contextlib import closing

DRAFT = ("Needs quote", "C-01", 7)

def apply(db):
    with db:
        result = db.execute(
            "UPDATE crm SET status = ?, revision = revision + 1 "
            "WHERE id = ? AND revision = ?",
            DRAFT,
        )
    return "applied" if result.rowcount == 1 else "no change"

def read(db):
    return db.execute(
        "SELECT status, revision FROM crm WHERE id = ?", ("C-01",)
    ).fetchone()

for scenario in ("current draft", "human edited first"):
    with closing(sqlite3.connect(":memory:")) as db:
        db.execute("CREATE TABLE crm (id TEXT PRIMARY KEY, status TEXT, revision INTEGER)")
        db.execute("INSERT INTO crm VALUES (?, ?, ?)", ("C-01", "Waiting", 7))
        db.commit()

if scenario == "human edited first":
            with db:
                db.execute(
                    "UPDATE crm SET status = ?, revision = revision + 1 WHERE id = ?",
                    ("Closed", "C-01"),
                )
            outcome = apply(db)
            assert (outcome, read(db)) == ("no change", ("Closed", 8))
            print(f"{scenario}: {outcome}; Closed at revision 8")
        else:
            outcome = apply(db)
            assert (outcome, read(db)) == ("applied", ("Needs quote", 8))
            print(f"{scenario}: {outcome}; Needs quote at revision 8")
            outcome = apply(db)
            assert (outcome, read(db)) == ("no change", ("Needs quote", 8))
            print(f"approval replay: {outcome}; Needs quote at revision 8")
```

Expected output:

```text
current draft: applied; Needs quote at revision 8
approval replay: no change; Needs quote at revision 8
human edited first: no change; Closed at revision 8
```

The condition lives in the update itself. Reading the revision, comparing it in Python and then sending an unconditional update would leave time for another edit between the check and the write. This lab uses a local database where both paths increment the revision. Before proposing the same design for a real CRM, check whether its API supports a conditional write and whether edits made in its own UI change the version you can check. If you can't enforce that condition at the destination, keeping the proposal as a draft the reviewer applies by hand is an option for the first pilot.

![Hands on a laptop keyboard in a home office](https://images.pexels.com/photos/39219485/pexels-photo-39219485.jpeg)

## What to bring to the call

Bring a field name the team actually uses, plus an example of a manual edit that must survive. Use made-up values and record IDs. If the conversation is about one update, there's no need to export the CRM or share credentials to explain it. Bring the destination API docs if you have them. The specific question to settle is whether your writer can decline an update if the record has changed since review.

A zero-row update is deliberately ambiguous here: it can also mean the record went away. And if an external API times out after accepting an update, an unchanged result on retry isn't proof that the first attempt failed. Before wiring up retries, decide how you'll look up a write by a stable request ID or reconcile it with the destination's history. Leave a timeout unresolved if you can't tell what happened. This lab doesn't cover permissions, model accuracy or how to recover from a partial failure across several systems.

If the workflow only exists in someone's browser session, I put [a way to capture the current steps as a guide](https://matintellect.com/en/posts/ai-consulting-what-to-prepare) in my notes for the first call. The place to pause in that walkthrough is where a person decides whether to change the record. Ask them what they check before they click. That answer tells the developer what the review screen needs to show.

The case figures come from the Mat Intellect case study "AI Automation", under "Result". The lab is original sample code with synthetic inputs; it borrows no project code. The two stock photos are by Artem Podrez and Vitaly Gariev under the [Pexels license](https://www.pexels.com/license/).
