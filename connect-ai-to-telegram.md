# AI development for Telegram: Keep the result when delivery fails

This implementation note is for developers who already have a private Telegram bot on a server and want it to handle work that outlasts a chat turn. The goal is to recover a saved draft after a failed send without calling the model again. You'll need Python 3.12 with the `sqlite3` module for the exercise. It runs offline with one worker, a fixed draft in place of a model, and a fake Telegram sender.

![Mat in a mountain meadow beside a phone on a closed laptop](https://dxggowrfyirnanabowhr.supabase.co/storage/v1/object/public/site-images/site-connect-ai-to-telegram-1797053191.jpg)

## Put the job on the server

A quick chat reply can go straight back through the gateway. A draft that takes a few minutes needs somewhere to land. Suppose you ask your bot for a draft, the model finishes, and Telegram is unreachable when the bot tries to send it. If the draft only exists in the worker's memory, restarting the worker loses it. Save the finished draft before you send it. The next delivery attempt can pick up from there.

In my AI Agent Team case, the marketer sent 80 briefs in 91 days. The analyst returns 20 live questions and 10 topics after scanning industry chats each morning. Those are outputs of different jobs. If the analyst's notification fails, check whether that run saved the questions and topics. A working chat with the marketer won't tell you that. The example below shows how to make that distinction in a small bot; it isn't the code from the case.

```mermaid
flowchart LR
    Phone[Telegram chat] --> API[Telegram Bot API]
    API --> Intake[Gateway and sender allowlist]
    Intake --> Store[(Job and result store)]
    Store --> Worker[Draft worker]
    Worker <--> Model[Model provider]
    Worker --> Store
    Store --> Sender[Delivery loop]
    Sender --> API
```

The phone is where you ask for the draft. The server holds the job record and runs the worker and delivery loop, so the laptop can be off. This is the server option in [my notes on connecting AI to Telegram](https://matintellect.com/en/posts/connect-ai-to-telegram), where I also cover the desktop setup for a personal chat. A gateway such as Hermes can handle the Telegram connection and restrict incoming messages to an allowlist. The database and delivery loop here belong to the sample application; enabling Telegram in Hermes won't create them for you.

## Keep the original destination

For a new text message in a private chat, read the update ID, sender ID, chat ID and text from the Telegram update. Check the sender before you save the request. Use the chat ID from the update as the destination; don't let the model choose it. If you use polling, Telegram considers an update confirmed when a later poll passes an offset greater than its update ID. In your own poller, save the accepted jobs in a batch before advancing past that batch. Otherwise a crash between advancing and saving can leave you with no job and no update to replay.

![Hands over the keyboard of a silver laptop](https://images.pexels.com/photos/5385525/pexels-photo-5385525.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)

Use the update ID as the job key for a single bot. If you share the store across bots, scope the key by bot ID. Two messages with identical text are still two requests. What you want to catch is the same Telegram update arriving again. Keep enough of the completed job's record to recognize a replay after the draft itself expires.

```mermaid
sequenceDiagram
    participant T as Telegram Bot API
    participant G as Gateway
    participant D as Job store
    participant W as Draft worker
    participant S as Delivery loop
    T-->>G: Update ID, sender ID, chat ID, text
    G->>D: Save request for allowed sender
    D-->>G: Commit
    G->>T: Next poll can confirm the saved update
    W->>D: Read queued request
    W->>D: Save completed draft
    S->>D: Read saved draft and chat ID
    S->>T: Send draft to original chat
    T-->>S: Message ID on success
    S->>D: Record delivery
```

## Run the failure case offline

Save the Python block as `telegram_job.py` and run `python3 telegram_job.py` with Python 3.12. No packages, keys or network access are needed. The script creates a temporary SQLite database and removes it at the end. The fixture starts after the sender check, with a synthetic update ID and chat ID. The first send fails before the fake sender accepts anything. Then the script reopens the database, replays the input and retries the send. Expect one draft call and one successful send to the saved chat.

```python
from contextlib import closing
from pathlib import Path
import sqlite3
from tempfile import TemporaryDirectory

def accept(db, update):
    with db:
        db.execute(
            "INSERT INTO jobs (id, chat, request) VALUES (?, ?, ?) "
            "ON CONFLICT(id) DO NOTHING",
            update,
        )

def run_draft(db, draft):
    job = db.execute(
        "SELECT id, request FROM jobs WHERE result IS NULL ORDER BY id LIMIT 1"
    ).fetchone()
    if job is None:
        return
    job_id, request = job
    result = draft(request)
    with db:
        db.execute("UPDATE jobs SET result = ? WHERE id = ?", (result, job_id))

def deliver(db, send):
    job = db.execute(
        "SELECT id, chat, result FROM jobs "
        "WHERE result IS NOT NULL AND sent_id IS NULL ORDER BY id LIMIT 1"
    ).fetchone()
    if job is None:
        return
    job_id, chat, result = job
    sent_id = send(chat, result)
    with db:
        db.execute("UPDATE jobs SET sent_id = ? WHERE id = ?", (sent_id, job_id))

drafts, attempts, sent = [], [], []

def fake_draft(request):
    drafts.append(request)
    return "Pick a date and write the invite."

def fake_send(chat, text):
    attempts.append((chat, text))
    if len(attempts) == 1:
        raise ConnectionError("simulated failure before acceptance")
    sent.append((chat, text))
    return 501

update = (101, 42, "Draft a project kickoff note")
with TemporaryDirectory() as folder:
    path = Path(folder) / "jobs.db"
    with closing(sqlite3.connect(path)) as db:
        with db:
            db.execute(
                "CREATE TABLE jobs (id INTEGER PRIMARY KEY, chat INTEGER NOT NULL, "
                "request TEXT NOT NULL, result TEXT, sent_id INTEGER)"
            )
        accept(db, update)
        run_draft(db, fake_draft)
        try:
            deliver(db, fake_send)
        except ConnectionError:
            pass
        else:
            raise AssertionError("first send should fail")
        assert db.execute("SELECT sent_id FROM jobs").fetchall() == [(None,)]
    with closing(sqlite3.connect(path)) as db:
        accept(db, update)
        run_draft(db, fake_draft)
        deliver(db, fake_send)
        deliver(db, fake_send)
        assert db.execute("SELECT id, sent_id FROM jobs").fetchall() == [(101, 501)]
assert drafts == [update[2]]
assert len(attempts) == 2
assert sent == [(42, "Pick a date and write the invite.")]
print("1 draft, 2 send attempts, 1 delivered message to chat 42")
```

The expected line is `1 draft, 2 send attempts, 1 delivered message to chat 42`. The second call to delivery after reopening the database must leave the attempt count unchanged. Reopening checks that the next pass reads the draft from disk instead of relying on a variable left in the worker.

## Decide what you can retry

![A data center aisle lined with server racks](https://images.pexels.com/photos/4508751/pexels-photo-4508751.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)

A real send can fail in a way the fixture doesn't cover. Telegram might accept the message and the connection might drop before you see the response. Or the process can die after Telegram returns a message ID, but before you record it. The Bot API's send method has no caller-supplied idempotency key. If a duplicate would matter, mark the job as sending before the API call. If you find it still in that state after a crash, record “delivery unknown” and let the operator check the chat before retrying. A recorded message ID means the API accepted the send; it doesn't mean anybody read it.

```mermaid
stateDiagram-v2
    [*] --> Queued: Request saved
    Queued --> Ready: Draft saved
    Ready --> Sending: Record attempt before API call
    Sending --> Ready: Known failure before acceptance
    Sending --> Delivered: Message ID recorded
    Sending --> Unknown: Acceptance cannot be confirmed
    Unknown --> Ready: Operator authorizes retry
    Unknown --> Delivered: Operator verifies message ID
```

The last diagram is a policy for a real sender. The exercise only stores the queued, ready and delivered states. It doesn't claim jobs across multiple workers, keep a retry schedule or mark uncertain sends. If the model finishes and the worker dies before saving the draft, a retry can call the model again. Keep that call free of side effects. Booking a meeting is a separate operation that needs its own approval and duplicate protection.

On a test server, use a separate bot and a private chat with synthetic text. Configure the numeric user allowlist before sending anything, and keep the bot token on the host out of logs and screenshots. Start with a normal draft request. Then make the delivery adapter fail before its API call and restart the worker after the draft appears in the store. Resume delivery and check for one new message in the original chat. In the logs, match the failed attempt and successful send by job ID. The logs need the state change and error category, not the request text. Set an expiry for stored drafts and apply a retention policy to database backups too.

## References

The [Telegram Bot API](https://core.telegram.org/bots/api#getupdates) documents poll offsets, and the [send method](https://core.telegram.org/bots/api#sendmessage) documents the returned message. [Hermes's Telegram setup](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram) covers token and allowlist configuration. The exercise uses the transaction and connection behavior in the [Python standard-library docs](https://docs.python.org/3.12/library/sqlite3.html). The sample and diagrams were written for this note; they don't copy adapter code.

Stock photos: TREEDEO.ST and Brett Sayles, under the [Pexels license](https://www.pexels.com/license/).
