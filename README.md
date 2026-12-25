<p align="center">
  <img src="design/gomon/gomon-icon.png" alt="GoMon, a green leaf with two eyes" width="112" />
</p>

<h1 align="center">GoMon</h1>

<p align="center"><strong>A voice teammate for design calls that remembers what the team decided.</strong></p>

<p align="center">
  <img src="apps/worker/public/cards/listening.jpg" alt="GoMon's camera tile in a call. It says Listening, and asks people to say Hey Gomon." width="720" />
</p>

GoMon joins an engineering design call on Google Meet. It writes down decisions, requirements and risks as people say them, and checks each one against what the team has already agreed. If a new idea would break a locked decision or a customer requirement, it says so out loud. When the team agrees on something, GoMon can lock the decision, open a GitHub issue and post to Slack.

Three of us built it in a day at Agents in Context Toronto, a MongoDB hackathon, on November 14, 2026. All company data in this repo is synthetic.

## An example

This is the design review we demo, using a made-up customer called Globex.

1. The team chats. GoMon transcribes and stays quiet.
2. Someone asks, "Hey Gomon, what did we discuss in our previous meetings about Globex?" It answers from past calls, including a question about EU data residency that was left open.
3. Someone suggests keeping Globex in a US region with a read replica in the EU. GoMon speaks up, because a stored requirement says Globex data stays in the EU.
4. The team settles on a separate EU cluster. GoMon posts in the meeting chat that it's locking the decision. Anyone can say "wait" in the next 10 seconds to stop it.
5. The decision is saved with a short decision record, and the GitHub issue and Slack post are queued.

The full script is in [`docs/demo-script.md`](docs/demo-script.md).

## How it works

```mermaid
flowchart LR
    Meet[Google Meet] -->|tab audio and mic| Ears[Ears page<br/>ElevenLabs Scribe]
    Ears -->|finished sentences| Worker[Agent worker<br/>Claude]
    Worker <-->|memory and state| Atlas[(MongoDB Atlas)]
    Worker -->|ElevenLabs speech| Bot[Recall.ai bot]
    Bot -->|voice and camera tile| Meet
    Atlas -->|change streams| Web[Live workspace]
    Atlas -->|actions outbox| Out[Connectors]
    Out --> GitHub
    Out --> Slack
```

The default setup needs no public URL. A page on one laptop in the call captures the audio, and ElevenLabs Scribe transcribes it. If you have a stable public URL, Recall.ai can send transcripts to `apps/bot-page` instead.

| Folder | What it does |
|---|---|
| [`apps/worker`](apps/worker/README.md) | The agent. Listens, searches memory, answers, locks decisions |
| [`apps/bot-page`](apps/bot-page/README.md) | Recall.ai webhook and voice server, with no npm dependencies |
| [`apps/web`](apps/web/README.md) | Next.js workspace that shows the call, memory and actions live |
| [`apps/connectors`](apps/connectors/README.md) | The only code that writes to GitHub or Slack |

## The parts worth reading

**Memory has rules, and the database enforces some of them.** A decision made on a call can't be saved as active without a record of who locked it, when, and who was there. That check is an Atlas validator, so a bug in the app can't skip it. See [`setup.ts`](apps/worker/scripts/setup.ts).

**Correcting and forgetting keep history.** A correction adds a new version and retires the old one. Forgetting marks a memory as forgotten. Each runs in one transaction with its audit entry, and the old text drops out of search because every query asks for active memories only. See [`governance.ts`](apps/worker/src/governance.ts).

**Search is filtered before it runs.** GoMon combines vector search and text search with `$rankFusion`. The team and project filters sit inside both searches, so another team's memory never enters the results. See [`retrieve.ts`](apps/worker/src/retrieve.ts).

**Agreement alone can't override a requirement.** If a proposal has a serious conflict with team memory, "agreed, let's do that" won't lock it. Someone has to tell GoMon to lock it in. See [`agent.ts`](apps/worker/src/agent.ts).

**GitHub and Slack writes go through an outbox.** Each action is claimed once, checked against a policy that denies by default, then sent. A retry first looks for the earlier attempt, so a crash doesn't file the same issue twice. See [`outbox.ts`](apps/connectors/src/outbox.ts).

**The wake word is matched by sound.** Recall's fast transcription never spelled "Gomon" correctly in our live tests. We got "goman", "gourmand" and "so man". So the code compares consonants and edit distance, and is looser after a "hey". See [`wake.ts`](apps/worker/src/wake.ts).

## Run it

You need Node 22 or later, Chrome, and accounts for MongoDB Atlas, Anthropic, ElevenLabs and Recall.ai. The Atlas cluster has to support Automated Embedding and `$rankFusion`. We used MongoDB 9.0.

Copy `.env.example` to `.env` in the repo root and fill in:

| For | Variables |
|---|---|
| Memory and answers | `MONGODB_URI`, `LLM_API_KEY` (Anthropic) |
| Voice and meetings | `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `RECALL_API_KEY`, `RECALL_REGION` |
| GitHub and Slack (optional) | `GITHUB_TOKEN`, `GITHUB_REPO`, `SLACK_BOT_TOKEN`, `SLACK_CHANNEL_ID` |

Set `GITHUB_REPO` and `SLACK_CHANNEL_ID` to your own. The example file has ours.

Create the database, load the sample data and start the worker:

```bash
cd apps/worker
npm install
npm run setup
npm run seed
VOICE_OUT=recall npm start
```

In a second terminal, start the workspace at `http://localhost:3000`:

```bash
cd apps/web
npm install
npm run dev
```

In a third, start the connectors if you want GitHub and Slack. `workflows:seed` makes every locked decision file an issue and post to Slack:

```bash
cd apps/connectors
npm install
npm run workflows:seed
npm start
```

Then send GoMon to a meeting:

```bash
cd apps/worker
npm run join -- https://meet.google.com/<code> my-call "Design review"
```

Admit GoMon in Meet. Open `http://localhost:3001/ears?callId=my-call` in Chrome on a laptop in the call and share the Meet tab with audio. Headphones help.

### Try it without a meeting

This plays a short typed conversation about API rate limits. Start the worker with plain `npm start` so it doesn't try to speak into a call, then run:

```bash
cd apps/worker
npm run say -- my-call --script
```

### Tests

These two suites need no keys or network:

```bash
cd apps/bot-page && npm test
cd apps/worker && npm install && npm test
```

The tests in `apps/web` and `apps/connectors` also need a local MongoDB replica set.

## Limits

This is a hackathon build.

- We only tested it in Google Meet.
- The default setup needs a laptop in the call to share the meeting audio.
- Saying "stop" cuts GoMon off. Talking over it doesn't, unless you set `BARGE_TALK_OVER=on`. We turned that off because it kept cutting answers short in our demo.
- Search can take up to a minute to index a new memory, so the worker also reads recent ones directly.

## Team

- **[Tamir Azbel](https://github.com/WagerWarrior)** built the Recall.ai bot server in `apps/bot-page`: signed webhooks, speech streamed from ElevenLabs into the call, and the first version of the wake word matcher.
- **[Max Naidenov](https://github.com/naidx0)** built the workspace and connectors, and much of how the worker behaves on a live call.
- **[Robert Reder](https://github.com/Roppax)** built the Atlas schema, search and the agent worker.

Thanks to MongoDB and Cerebral Valley for hosting, and to ElevenLabs and Recall.ai for the APIs.
