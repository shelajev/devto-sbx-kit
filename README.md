# Review a DEV draft in Docker Sandboxes

Keep a separate DEV login for writing. When you reopen the sandbox, you get the same Chromium profile alongside Codex, with none of the tabs or saved logins from your everyday browser. You can remove the sandbox when you no longer need that profile.

In this example you open a draft yourself and paste a paragraph into Codex to find the first step a new reader might miss.

## Choose the sign-in method you use for DEV

You need [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) with `--display` available in `sbx create --help` and a [Codex login](https://developers.openai.com/codex/auth/).

These community kits come from `olegselajev241` on Docker Hub. Chromium opens with its own profile. The DEV kit adds access to dev.to and its asset and media hosts. The GitHub option also allows access to github.com, including repository pages. The Google option adds access to Google Accounts.

All three commands disable browser tools (`--kit-arg automation=off`) and shared skills (`--skills off`). Codex still has shell access to the profile, including sign-in data. Only sign in if you trust both the agent and the kits with that session.

**GitHub**

```sh
sbx create codex --name devto-github --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 --kit docker.io/olegselajev241/sbx-github-signin:0.1.0 \
  --kit docker.io/olegselajev241/sbx-devto:0.1.0 && sbx run --name devto-github
```

**Google**

```sh
sbx create codex --name devto-google --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 --kit docker.io/olegselajev241/sbx-google-signin:0.2.2 \
  --kit docker.io/olegselajev241/sbx-devto:0.1.0 && sbx run --name devto-google
```

**Email and DEV password**

```sh
sbx create codex --name devto-email --display --skills off --kit-arg automation=off \
  --kit docker.io/olegselajev241/sbx-chromium-display:2.2.5 \
  --kit docker.io/olegselajev241/sbx-devto:0.1.0 && sbx run --name devto-email
```

Each command creates a separate sandbox without mounting your current directory. Chromium opens on your desktop. If Codex prompts you to sign in, follow its instructions in the terminal. For an existing sandbox, run only the `sbx run` part after `&&` with the same name (`devto-github`, `devto-google` or `devto-email`).

## Try a review before signing in

Paste this fictional example into Codex.

> My draft says "Start the app and visit localhost." What does a first-time contributor need to know? Suggest one change in chat.

## Sign in to DEV

In the sandbox browser, open [dev.to/enter](https://dev.to/enter) and use your usual sign-in method. Review any permissions yourself. If you expected your drafts and see "Build your profile," stop and check which sign-in method you normally use. Keep credentials and verification codes out of chat.

## Review your draft paragraph

Once you reach your existing DEV dashboard, open your draft yourself. Replace the sample sentence in the prompt with a paragraph you are comfortable sending to your model provider. Review the feedback in chat before making any edits yourself.
