## Set up SecondBrain

You’ll need access to Grok Bot, plus Obsidian and Python 3.9 or newer on the computer that holds your vault.

1. Add the [SecondBrain template](https://x.ai/bot/xIKs__0igb-_HNIBy0Bsq) in Grok Bot and connect that computer.
2. Open your vault in Obsidian and say **“Set up SecondBrain.”**
3. Your bot finds the vault, makes a local backup, and walks you through the first intake. It shows you what came in and asks before installing the schedule.

[Getting started guide](https://github.com/3Fold-Labs/secondbrain-bot/blob/main/docs/getting-started.md)

## Ask your second brain

- “What did I decide about this project last week? Link me to the notes.”
- “Watch this folder for new files.”
- “Put notes from this folder under Research.”
- “Move the nightly run to 10 PM.”
- “Send my morning report after 7 AM.”

Scheduled intake defaults to 11 PM local time. On Mac and Windows, the morning check starts at 5 AM and runs once the computer is awake. Ask your bot to change the report time, change what it covers, or turn it off.

## See where files landed

In the dashboard, choose **Replay intake** to see the latest recorded files reach their destinations. Select a file and choose **Open in Obsidian** to see its note or vault copy.

[Dashboard guide](https://github.com/3Fold-Labs/secondbrain-bot/blob/main/docs/dashboard.md) · [Watch the 600-file demo](https://github.com/3Fold-Labs/secondbrain-bot#replay-an-intake)

## Choose how private files are handled

Intake runs on your computer. Grok processes the content your bot opens to file notes or answer questions. In the default redaction mode, the bot can read a flagged file in full before writing a masked copy.

Say **“Hold private files back instead”** to have the bot list flagged files and wait for permission before opening them. Say **“Show the private list”** to review your privacy rules and any files being held back.

[Privacy details](https://github.com/3Fold-Labs/secondbrain-bot/blob/main/PRIVACY.md) · [Private file settings](https://github.com/3Fold-Labs/secondbrain-bot/blob/main/docs/private-list.md)

## Check a late or partial run

Ask **“Are you working?”** to see when the last intake finished, any errors, and how many files are waiting. The default cap is 50 new files per intake. For a large import, ask your bot to check the backlog or raise the cap.

[Run status guide](https://github.com/3Fold-Labs/secondbrain-bot/blob/main/docs/status.md) · [Report an issue](https://github.com/3Fold-Labs/secondbrain-bot/issues)
