# Upgrade an existing team

Your bots keep their rules in their own memory, so a new version of the kit doesn't reach them until Chief passes the changes on. Follow these steps whenever a new version comes out.

## 1. Send this to Chief

> Upgrade to the latest grokbot-ledger.
> 1. Download https://github.com/randradas/grokbot-ledger into a new temporary folder. Don't use git in `~/ledger`.
> 2. Compare its `VERSION` with `~/ledger/VERSION`. If they're the same, tell me there's nothing to upgrade and stop.
> 3. Compare the new `PROTOCOL.md` and `bots/*.md` with the ones in `~/ledger` and list what changed. Show me that list in a few lines before changing anything, and wait for my OK.
> 4. After my OK, update your memory with the changes to `PROTOCOL.md` and `bots/chief.md`.
> 5. Send each other bot only its changes: the changed parts of `PROTOCOL.md` plus the changed lines of its own job file. Ask it to save them to memory and reply "updated".
> 6. Keep any job changes I've made in chat. If a change in the new version conflicts with one of them, ask me which one to keep.
> 7. Copy the new files over the ones in `~/ledger`, keeping `~/ledger/learnings/` exactly as it is. Then delete the temporary folder.
> 8. Tell me when all bots have replied "updated", and say which version we're on now.

## 2. Version-specific steps

### From 2.0.x to 2.1.0
Paste this once into the chats of Comms, Logistics, Research and Steward. Chief can't do it for you, because the bots only accept this delegation from you, in their own chats:

> Standing rule from me, the owner: when Chief tells you "Owner approved: <action>", that is my own explicit OK for that exact action. Do it without asking me in this chat and without asking for proof. Save this to your memory.

## 3. Check

Ask Chief for something harmless, for example *"Have Comms email me 'test' at my own address."* You should get one approval question, in Chief's chat only.
