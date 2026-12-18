# Review a DEV draft in Docker Sandboxes

The sandbox keeps your DEV session separate from your everyday browser and its signed-in accounts. Share a paragraph with Codex in the terminal to find the first step a reader might miss. You handle sign-in and make any edits yourself.

## Choose a sign-in method

These are local test instructions for the unpublished kits. Run the commands from the directory containing `devto-sbx-kit/README.md` and `github-signin-sbx-kit/provider.yaml`. You need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with `--display` available in `sbx create --help` and a [Codex login](https://developers.openai.com/codex/auth/).

Both examples disable browser tools. Codex still has shell access to the sandbox profile, including sign-in data. Only sign in if you trust the agent with that session. The kits add network rules to existing sandbox permissions. The GitHub option allows all sandbox processes to reach GitHub, including repository pages. The Google option adds access to Google Accounts.

**GitHub**

```sh
sbx create codex --name devto-github --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.4 --kit ./github-signin-sbx-kit/github-signin \
  --kit ./devto-sbx-kit/devto && sbx run --name devto-github
```

**Google**

```sh
sbx create codex --name devto-google --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.4 --kit docker.io/olegselajev241/sbx-google-signin:0.2.2 \
  --kit ./devto-sbx-kit/devto && sbx run --name devto-google
```

Each command creates a separate sandbox without mounting your current directory. Chromium opens on your desktop. If Codex prompts you to sign in, follow its instructions in the terminal. For an existing sandbox, run only `sbx run --name devto-github` or `sbx run --name devto-google`.

## Try a review before signing in

Paste this fictional example into Codex.

> My draft says "Start the app and visit localhost." What does a first-time contributor need to know? Suggest one change in chat. Leave the draft untouched.

## Check the sign-in flow


In the sandbox browser, open [dev.to/enter](https://dev.to/enter) and choose the provider already connected to your DEV account. Review any permissions yourself. If DEV asks you to create or link an account, close the tab and check which provider you normally use. Keep credentials and verification codes out of chat.

## Review your draft paragraph

Once you reach your existing DEV dashboard, open your draft yourself. Replace the sample sentence in the prompt with a paragraph you are comfortable sending to your model provider. Review the feedback in chat before making any edits yourself.
