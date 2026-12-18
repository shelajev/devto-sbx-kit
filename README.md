# Review a DEV draft in Docker Sandboxes

Open your own DEV draft in a separate Chromium profile. Share a paragraph with Codex in the terminal to find the first step a reader might miss. You handle sign-in and make any edits yourself.

## Choose a sign-in method

These kits are unpublished. For local testing, start in the parent directory of this checkout. The GitHub example also needs a sibling checkout named `github-signin-sbx-kit`. Ask the maintainer for both directories if you only have this file. You'll need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with `--display` available in `sbx create --help` and a [Codex login](https://developers.openai.com/codex/auth/).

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

Each command creates a separate sandbox without mounting your current directory. Codex starts in the terminal and Chromium opens on your desktop. For an existing sandbox, run only `sbx run --name devto-github` or `sbx run --name devto-google`.

## Try a review before signing in

Paste this fictional example into Codex.

> My draft says "Start the app and visit localhost." What does a first-time contributor need to know? Suggest one change in chat. Leave the draft untouched.

## Check the sign-in flow

Both commands disable the Chromium kit's browser tools. Codex still has shell access to the sandbox profile, including sign-in data. The GitHub option allows all sandbox processes to reach GitHub, including repository pages. The Google option adds access to Google Accounts. Only sign in if you trust the agent with that session.

In the sandbox browser, open [dev.to/enter](https://dev.to/enter) and choose the provider already connected to your DEV account. Review any permissions yourself. If DEV asks you to create or link an account, close the tab and check which provider you normally use. Keep credentials and verification codes out of chat.

Once you reach your existing DEV dashboard, open your draft yourself. Replace the sample sentence in the prompt with a paragraph you are comfortable sending to your model provider. Review the feedback in chat before making any edits yourself.
