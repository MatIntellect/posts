# AI audit: trace the handoff before you automate it

This is a technical walkthrough for a developer who owns a business workflow and needs to decide where to change it. Take one job, from the moment it enters the queue to the moment the last review ends. You'll end up with a record of where it waited and what a reviewer had to check. The example runs on made-up records. It won't tell you why a customer left or how much the business lost when they did.

![Mat, cover image for the AI audit article](https://dxggowrfyirnanabowhr.supabase.co/storage/v1/object/public/site-images/site-ai-audit-spot-business-losses-1796878532.jpg)

[Map the handoff](#map-the-handoff) · [Run the audit on sample data](#run-the-audit-on-sample-data) · [Decide what to change](#decide-what-to-change)

## Map the handoff

When I take on a new project, I start by looking for where the business loses money, customers, and time. For a developer, the next question is which handoff you can inspect. Say a team drafts quotes and an approver checks them before they go out. The queue says a draft is ready. The approver opens it and finds a delivery promise the business can't make. If the team revises the quote, record that work separately. Otherwise, the time from first draft to approval can look like one long wait.

```mermaid
flowchart LR
    Q[Quote queue] --> D[Draft step]
    D --> R[Human approval]
    R --> G[Release step]
    P[Versioned terms] --> D
    P --> R
    D --> A[Read only audit]
    R --> A
    A --> F[Findings for the workflow owner]
```

The drafting step can be manual. The audit sits beside it and reads what happened; it doesn't send the quote or decide what's safe to send. Keep the same job ID through retries. Save the terms the reviewer used, since looking up today's policy could make yesterday's correct quote look wrong. For this check, the audit needs the policy version and the delivery promise, not the customer's name or the full message.

![A person writing in a notebook next to a chart on a desk](https://images.pexels.com/photos/6931032/pexels-photo-6931032.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)

Record when each phase starts and ends. A pair of queue timestamps can tell you how long the draft waited. They can't tell you how many minutes an editor spent on it. If all you have is a status change, leave active work unknown until you can measure it. In a real export, use a common time basis. Keep the attempt ID so you can tell two passes through review apart, and the event ID so a redelivered event doesn't get counted twice.

```mermaid
flowchart TD
    E[Phase intervals with job ID] --> T[Check for gaps or overlaps]
    V[First draft with policy version] --> C[Compare promise with saved terms]
    S[Saved terms by version] --> C
    T --> O[Wait and active time]
    C --> B[Delivery check result]
    O --> F[One finding per job]
    B --> F
```

## Run the audit on sample data

Use Python 3.14 (tested on 3.14.9). Save the block as `audit_example.py` in a scratch directory and run `python3 -I -S -B audit_example.py` there. It uses only the standard library, needs no credentials, and prints to the terminal. The job ID, policy, and times are fictional. The intervals belong to one job, so they don't need a separate join on job ID. The fixture starts at minute zero and treats each interval as either active work or time in the review queue.

```python
from collections import Counter

policy = {"spring-v2": {"minimum_delivery_days": 3}}
draft = {"id": "demo-01", "version": "spring-v2", "delivery_days": 1}
phases = [
    ("draft", 0, 4),
    ("wait_for_review", 4, 34),
    ("review", 34, 36),
    ("rework", 36, 42),
    ("review", 42, 44),
]

def audit(draft, phases, policy):
    if not phases:
        raise ValueError("missing phase intervals")
    totals = Counter()
    cursor = 0
    allowed = {"draft", "wait_for_review", "review", "rework"}
    for phase, start, end in phases:
        if phase not in allowed or start != cursor or end <= start:
            raise ValueError("invalid phase, gap, or overlap")
        totals[phase] += end - start
        cursor = end

terms = policy.get(draft["version"])
    if terms is None:
        result = "unknown policy version"
    elif draft["delivery_days"] < terms["minimum_delivery_days"]:
        result = "delivery promise below policy minimum"
    else:
        result = "passes delivery check"
    return (
        f"{draft['id']}: elapsed={cursor} min, "
        f"wait={totals['wait_for_review']} min, "
        f"active={cursor - totals['wait_for_review']} min, "
        f"rework={totals['rework']} min; first draft: {result}"
    )

print(audit(draft, phases, policy))
```

```text
demo-01: elapsed=44 min, wait=30 min, active=14 min, rework=6 min; first draft: delivery promise below policy minimum
```

Rework is part of active time. The phase log records a second review, but it doesn't say what the final quote promised or whether anyone sent it. Change the first draft's `delivery_days` to `3` and the delivery check passes while the times stay the same. That edit changes a test input. It doesn't replay the job or show what a fix would save.

The script expects a complete sequence of nonoverlapping intervals. If your reviewer and editor can work at the same time, track their effort separately from elapsed time. Don't fill a gap with a guess about what the editor was doing. If the terms are missing, recover the right version before you judge the promise. If the promise only exists as free text, have a reviewer extract it before you run the numeric check.

## Decide what to change

If a queue accounts for most of the elapsed time, find out who can pick jobs up and when. A faster draft won't help jobs that still wait for the same review slot. If the same wrong delivery promise keeps coming back, make the policy version available at the drafting step and flag the mismatch before it reaches the approver.

![A person checking printed documents at an office desk](https://images.pexels.com/photos/29218402/pexels-photo-29218402.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)

To compare the revised process, replay a batch with the release step disconnected. Use the same terms for both runs and count the review work in each. Check the finished quote as a customer would see it: it can pass the delivery rule and still leave the customer unsure what's included.

```mermaid
flowchart TD
    J[Replayed job with release disabled] --> H{Reviewer checks the finished quote}
    H -->|Promise wrong or terms unclear| R[Return to drafting]
    R --> H
    H -->|Quote is ready| T[Record elapsed time and reviewer effort]
    T --> D[Compare with the original job]
```

If you're asked to put a price on the problem, keep confirmed costs separate from leads that went quiet. You can attach a refund to a job when the refund record says it was for that error. A silent lead has no such record. Count it in the follow-up queue if you need to investigate, and leave the amount unknown. One slow job gives you a place to inspect; you need more jobs before you know whether the delay keeps happening.

In Content Factory, agents find topics, draft posts, and check facts. Building it, setting it up, and testing it takes about 1 week. In my own workflow, it takes about 5 minutes to go from idea to publication, down from an hour. The finished post still comes up for approval as the reader will see it. I can send it back for edits from that preview.

For the email version of this problem, my [AI audit of a marketing email](https://matintellect.com/en/posts/ai-audit-spot-business-losses) includes editing rules for the draft. The Python example and diagrams here are original teaching material. The diagrams use [GitHub's Mermaid support](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams). The two stock photos are from Pexels: [notebook photo](https://www.pexels.com/photo/a-person-writing-on-the-notebook-on-the-work-desk-6931032/) and [document review photo](https://www.pexels.com/photo/person-reviewing-documents-at-modern-office-desk-29218402/), both under the [Pexels License](https://www.pexels.com/license/).
