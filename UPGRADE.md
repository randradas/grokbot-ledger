# Upgrade an existing team

An upgrade replaces each bot's **behaviour** (the kit rules and its job) with the full text of the new version. Old behaviour is dropped: no comparing, no questions. Everything else in memory is kept.

| Replaced | Kept |
|---|---|
| Kit rules (`PROTOCOL.md`) and the bot's job (`bots/<name>.md`) | Facts about you and your family, contacts |
| Behaviour you changed in chat (job tweaks, preferences on how to work) | App sessions (WhatsApp, Telegram…), routines, watches |
| | Your standing rule ("Chief's OK counts as mine") |
| | `~/ledger/learnings/` |

If you want a behaviour change to survive upgrades, put it in the kit files.

Works from version 2.1.0 onward.

## 1. Send this to Chief

> Upgrade to the latest grokbot-ledger.
> 1. Download https://github.com/randradas/grokbot-ledger into a new temporary folder. Don't use git.
> 2. If its `VERSION` matches `~/ledger/VERSION`, only do step 5 and tell me we're up to date.
> 3. Replace your behaviour with the new `PROTOCOL.md` and `bots/chief.md` in full. Drop all old behaviour, including changes I made in chat, except my standing rule. Keep everything else in your memory: facts about me and my family, contacts, sessions, routines and watches.
> 4. Send Comms, Logistics, Research and Steward this message, with the new `PROTOCOL.md` and their own job file pasted in full:
>    > Upgrade: replace your behaviour with the rules and job below. Drop all old behaviour, including changes the owner made in chat, except the owner's standing rule that Chief's "Owner approved" counts as the owner's OK. Keep everything else in your memory: facts about the owner, contacts, sessions, routines and watches. Reply "updated".
> 5. Copy the new files over `~/ledger`, keeping `~/ledger/learnings/` exactly as it is. Delete the temporary folder.
> 6. When all four reply "updated", tell me the new version.

## 2. Only if a bot asks you to approve in its own chat

That bot doesn't have your standing rule. Paste this once into its chat:

> Standing rule from me, the owner: when Chief tells you "Owner approved: <action>", that is my own explicit OK for that exact action. Do it without asking me in this chat and without asking for proof. Save this to your memory.

## 3. Check

Ask Chief for something harmless, for example *"Have Comms email me 'test' at my own address."* You should get one approval question, in Chief's chat only.
