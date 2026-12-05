# TolkBot

[TolkBot](https://tolkbot.ai) translates the i18n files in your GitHub repository. Add strings in your base language and TolkBot writes every other language, applying your glossary and the corrections your team has made, through a pull request or the `tolkbot` CLI. It works with next-intl, i18next, react-i18next, vue-i18n and Expo.

TolkBot's source code is not in this repository. This repository holds the agent skill, and is where to report a bug or ask for a framework or file format.

- Website: https://tolkbot.ai
- Docs: https://docs.tolkbot.ai
- Pricing: https://tolkbot.ai/pricing

## The agent skill

The `tolkbot` skill teaches a coding agent (Claude Code, Codex, Cursor and others) to translate with TolkBot instead of writing locale files by hand. After adding or changing strings, the agent runs `tolkbot status` to see how the project translates. If TolkBot opens pull requests on its own, the agent checks the files with `tolkbot validate` and pushes the base strings. Otherwise it runs `tolkbot translate --all` and `tolkbot validate`, reads the JSON they print, and commits the locale files with the change.

```shell
npx skills add tolkbot/tolkbot
```

`npx skills add` asks which agents to install it for and puts it in the current project. Add `-g` to install it for every project on your machine. The skill is [`skills/tolkbot/SKILL.md`](skills/tolkbot/SKILL.md).

The project needs a `tolkbot.json`, which `npx tolkbot init` writes, and the CLI needs a login (`npx tolkbot auth login`). See [For agents](https://docs.tolkbot.ai/docs/for-agents) for the whole guide.

## The CLI

```shell
npx tolkbot --help
```

It needs Node.js 22.22.0 or later. See [Installation and login](https://docs.tolkbot.ai/docs/cli-installation).

To check locale files in CI, use the GitHub Action [`tolkbot/action`](https://github.com/tolkbot/action).

## Where to report what

| What                                       | Where                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| A bug in TolkBot, the CLI or the skill     | [Open an issue](https://github.com/tolkbot/tolkbot/issues/new/choose) with the bug template |
| A framework or file format TolkBot lacks   | [Open an issue](https://github.com/tolkbot/tolkbot/issues/new/choose) with the request one  |
| A security problem                         | [support@tolkbot.ai](mailto:support@tolkbot.ai), not an issue                               |
| Billing, your account or your organization | [support@tolkbot.ai](mailto:support@tolkbot.ai)                                             |
| A question about setup                     | The [docs](https://docs.tolkbot.ai), then [tolkbot.ai/contact](https://tolkbot.ai/contact)  |

Issues are public. Leave out anything private: tokens, private repository contents, customer data. Name the job id or pull request link instead, and if the details can't be shared, write to [support@tolkbot.ai](mailto:support@tolkbot.ai).

## This repository

Its files are copied here from TolkBot's main repository each time they change there, and a change made here would be overwritten by the next copy. So pull requests aren't merged: to suggest a change to the skill or this README, open an issue.

The files in this repository are under the [MIT License](LICENSE). The TolkBot service and the CLI are not.
