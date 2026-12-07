# AI agents on a Mac: tracing the model request in Telegram Dictator

Field guide for developers deciding whether Dictator fits a local workflow. Start with one typed request in the built-in AI Assistant chat and work out which parts stay on the Mac, which can reach a provider, and where to look when the reply stops. The expected result is a record you can compare across two model setups. This is a manual smoke test with synthetic text, not a network audit or an installation guide.

![Mat with a laptop and phone, illustrating the Mac and Telegram setup](https://dxggowrfyirnanabowhr.supabase.co/storage/v1/object/public/site-images/site-ai-agents-mac-telegram-dictator-1796628454.jpg)

## Map the three connections

You need an Apple silicon Mac with macOS 14 or later, Dictator paired with Telegram for macOS, and a working model. Use the built-in AI Assistant for this check. The phone bot takes a different route, and the Option key dictation shortcut puts text at the cursor without starting an agent turn. Neither is an equivalent test input.

Dictator starts Hermes inside a Linux virtual machine on the same Mac. Telegram's `LocalAgentClient` connects to the Dictator host app over a local socket. The host passes the turn to Hermes through a virtual socket, a channel between the host and the guest. When Hermes needs the model, it calls back through the host proxy. What the proxy does next depends on the selected provider. For API key based cloud inference, the host adds the real key; Hermes gets a placeholder. Keeping the key out of the guest says nothing about where the text goes.

```text
MAC HOST                                       LINUX GUEST ON THE MAC
Telegram AI Assistant                          Hermes
        | local socket                           ^  |
        v                                        |  | model request
Dictator host app --------- host to guest -------+  |
        |                                           |
Host model proxy <----------- guest to host --------+
        |
        +-- configured local model process (Mac)
        `-- configured cloud provider (network)
```

The guest's Internet access setting controls its virtual network device. The host proxy uses a separate channel. You can therefore turn guest Internet access off and still reach a cloud provider as long as the Mac can reach it. The implementation is easy to spot in `HarnessVirtualMachine.swift`: the VM gets a NAT device when networking is enabled and an empty network device list otherwise. `LLMProviders.swift` separately defines loopback endpoints for local model providers. A loopback address belongs to the machine that makes the connection; in this path the proxy runs on the Mac.

![An iMac and laptop on a desk, showing the kind of workstation that hosts the VM and a local model](https://images.pexels.com/photos/245032/pexels-photo-245032.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)

## Compare two runs with the same input

1. With the VM ready, open a fresh AI Assistant conversation. Leave the phone bot out of the test and skip plugins. Pick a cloud model you already have access to, if you want to run that branch. Under Dictator's Model settings, turn guest Internet access off and wait for the VM to restart. Leave the Mac online. Record the Dictator build, provider, model and guest network setting so you can repeat the test later.
2. Type this synthetic request: "The label on the test box is violet-otter. Return the label as two words separated by one space. Reply in this chat only." Expect the reply `violet otter` in AI Assistant. The exact casing doesn't matter for this smoke test. A reply with the cloud model selected and the guest network off is consistent with the host proxy path. The words alone can't tell you which model answered, so check the selected provider and the corresponding turn in Dictator's Activity view.
3. If you have a model running on the Mac, select it and check that its server has loaded the intended model. Keep the guest setting unchanged. Open a fresh conversation and submit the same request. If your local model server shows incoming requests, check that a new one appeared at the time of the turn. Once you've loaded everything you need, you can repeat the local run with the Mac disconnected from the Internet, provided doing so won't interrupt other work. If it fails, record that outcome. The test doesn't assume every build and provider setup can start or finish offline.

```text
Typed text in AI Assistant
  -> local socket to Dictator
  -> Hermes prepares the model input
  -> host proxy sends it to the selected provider
  <- provider returns the text through the proxy
  <- Hermes returns the answer to AI Assistant
```

Starting a fresh conversation keeps the previous reply out of the comparison. It doesn't reset every setting or prove there's no shared memory. Use made-up text even on the local branch. If you later ask Hermes to read a Telegram chat or pass it a document, the resulting text can become part of the next model input. The fact that this turn only returned two words tells you very little about that later turn.

## Find the failed hop

```text
Where does the check stop?
  AI Assistant missing       -> pairing and Telegram client support
  AI Assistant shows setup    -> VM readiness, before model diagnosis
  Plain turn fails            -> selected provider, then Activity
    Cloud branch only         -> Mac connection and provider status
    Local branch only         -> model server and loaded model
  Plain turn works, tool fails -> that tool's policy and dependencies
```

A permission to send a Telegram message won't fix a model error. Telegram applies its own action policy when Hermes asks it to read, search or make a change. The defaults allow read and search and ask before writes; check the actual settings on a machine you've already configured. A successful reply in AI Assistant exercises the reply path, not the permission to post into a different chat.

![Hands at a laptop keyboard, illustrating the typed check in the desktop client](https://images.pexels.com/photos/1181675/pexels-photo-1181675.jpeg?auto=compress&cs=tinysrgb&h=650&w=940)

If you're comparing results with someone else, start with the build, model and failure stage. You don't need to paste the diagnostic archive into an issue. Telegram's support docs say the export can contain chat titles and agent activity even though it strips keys and passwords from the config. Inspect the archive before sharing any of it.

## What an awake Mac doesn't prove

A smoke test at your desk doesn't tell you whether a job will run while your Mac is asleep. Adding a phone bot gives you another way to reach the agent, but the VM still runs on the Mac. The difference shows up with scheduled work. My server setup runs 8 agents on one machine, with the work separated into Telegram topics. In the AI Agent Team case, the marketer sent 80 briefs in 91 days, and the analyst's morning scan returned 20 live questions from industry chats. Those are server workflow figures, not Dictator benchmarks. I put the [Linux service monitoring skill in my Dictator write-up](https://matintellect.com/en/posts/ai-agents-mac-telegram-dictator) for that setup. It checks server processes and doesn't apply to the Dictator VM on your Mac.

## Sources

Telegram's [Dictator architecture notes](https://github.com/TelegramMessenger/Dictator/blob/main/docs/architecture.md) document the socket, model proxy and action rules. The [setup guide](https://github.com/TelegramMessenger/Dictator/blob/main/docs/setup.md) covers the supported host and model choices; the [support notes](https://github.com/TelegramMessenger/Dictator/blob/main/docs/support.md) list what's in the diagnostics export. The diagrams are simplified views of those paths; no upstream code is copied here. The workstation photos are by Tranmautritam and Christina Morillo and are used under the [Pexels license](https://www.pexels.com/license/).
