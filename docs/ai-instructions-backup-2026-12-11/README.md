# Backup of the AI instructions as they were before the flyer match (2026-12-11)

These are copies of what the AI was told **before** the December 2026 flyer update.

| Where | What it is |
|---|---|
| `lambda-system-prompt*.md` (this folder) | The older system: backup phone line, lead form, old chat and old text prompts |
| `lambda-function-live.zip` (this folder, on Carlos's computer only, not in git) | The exact bundle that was running on the older system |
| The private platform project, commit `8d1b2a9` | The facts and rules the site chat, text messages, DMs and the 877 phone line answered from (`client.config.ts`, `core/ai/prompt.ts`, `core/pricing.ts`). These files are private, so they are kept in that project's own history and not copied here. |

## How to go back

1. **Site chat, texts and the 877 line (the platform):** open vercel.com, pick the project
   `velonyx-platform`, click **Deployments**, find the deployment from before the update, click the
   three dots on its row, and click **Instant Rollback**. That takes about 10 seconds and the old
   answers are back. The 877 number itself is not touched by this.
2. **Backup phone line and lead form (the older system):** ask Claude to run
   `aws lambda update-function-code --function-name velonyx-chatbot --region us-east-1 --zip-file fileb://docs/ai-instructions-backup-2026-12-11/lambda-function-live.zip`
3. **Website:** on GitHub, open the merged pull request and click **Revert**.

## The 877 number

Nothing in Twilio was changed. The number still points to:
- Calls: `https://velonyx-platform.vercel.app/api/voice` (backup: the older system's `/voice`)
- Texts: `https://velonyx-platform.vercel.app/api/sms/inbound`
