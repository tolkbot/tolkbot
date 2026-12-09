---
name: tolkbot
description: Translate and check an app's locale files with TolkBot, through the pull requests it opens on GitHub or its CLI (`npx tolkbot`). Use when adding, changing or removing user-facing strings in a project that keeps them in next-intl, i18next, react-i18next, vue-i18n or Expo locale files, especially one with a `tolkbot.json`; when asked to translate those strings, add or remove a language, or explain what a key means; or when asked to check the translation files. Never write the other languages' files by hand.
---

# TolkBot

TolkBot translates an app's locale files. The project keeps its glossary, its learnings (corrections people made) and a translation memory on TolkBot, which applies them whichever way it translates: in a pull request it opens on GitHub after a push, or through the CLI. You add strings in the base language; TolkBot writes every other language.

A project that uses TolkBot has a `tolkbot.json` in the app's directory: the repository root, or the app's own directory in a monorepo. Run every command below in that directory or one under it, or pass `--dir <path>` from anywhere: the command then runs as if it was started in `<path>` and uses the nearest `tolkbot.json` at or above it.

## Rules

- **Add and change strings in the base locale file only.** Never write, copy or machine-translate into the other locale files yourself. A value you write has none of the glossary, the learnings or the memory, and TolkBot has no record of it.
- **Never edit a plural's branches in a target language by hand.** Each language has its own plural forms (Polish needs `one`, `few`, `many` and `other`; Japanese only `other`), and `translate` writes the ones the language needs. That goes for ICU plurals (`{count, plural, ...}`) and for i18next suffix keys (`items_one`, `items_few`, ...).
- **Keep every placeholder exactly as the base string has it.** `{{name}}` and `{name}` are different placeholders.
- **Leave alone every key a person holds.** `npx tolkbot status --keys` lists them under `heldByPerson`. `translate` skips them on its own.
- **Do not fall back to translating by hand when a command fails.** Report the error and its hint to the user instead.

## After adding or changing strings

First find out how the project gets its translations. In the directory that holds `tolkbot.json`:

```shell
# What each language needs, and whether TolkBot opens pull requests on its own
npx tolkbot status
```

`project.autoCreatePR` in its JSON says which way:

- **`true`: TolkBot translates on GitHub.** Check the files, then commit the base locale file with the rest of the change and push. Once the change reaches the repository's default branch, TolkBot opens or updates a pull request for each language. Don't run `translate` unless the user wants the translations in this change; then follow the `false` case.

    ```shell
    npx tolkbot validate
    ```

    The new keys show up as missing from the other languages. That is a warning, and expected here. `languages[].pullRequest` in `status` links each language's open translation pull request, if there is one.

- **`false`: translate here,** and commit the locale files with the rest of the change:

    ```shell
    # Translate what is missing or changed, and write it into the locale files
    npx tolkbot translate --all

    # Check the files: placeholders, plurals, missing keys, broken files
    npx tolkbot validate
    ```

If `status` fails because nobody is logged in, ask the user which way the project works rather than guessing. `validate` needs no login either way.

To translate one language only, use `npx tolkbot translate --dst de`. `--dst` and `--all` can't be combined. `npx tolkbot translate --all --dry-run` prints what a run would translate, as counts per language, and starts nothing. Add `--keys` to list the keys by name, and only when you need them: a large project has thousands.

`translate` runs three languages at once, waits for each and writes it into its file, so it can take a few minutes. `--concurrency <n>` changes how many run at once. A run spends the project's credits, as the pull requests TolkBot opens do.

### A language the project doesn't have yet

`translate --dst` works only for the project's target languages. `npx tolkbot languages list` shows them. To add one:

```shell
npx tolkbot languages add de
npx tolkbot translate --dst de
```

Only an organization admin can add or remove a language. For anyone else `languages add` and `languages remove` exit `3` with `admin_required`; tell the user.

A language TolkBot translates is set up, so the dashboard tracks, syncs and checks it. When `npx tolkbot status` or `npx tolkbot languages list` reports one that isn't (`setup` other than `set-up`), its `setupHint` says what to run; setting one up also takes an organization admin.

To fix a language added under the wrong code, such as `no` where the files say `nb`, remove it and add the right one. Removing deletes nothing: the files and any open pull request stay.

```shell
npx tolkbot languages remove no
npx tolkbot languages add nb
```

### A key whose source text is ambiguous

"Close", "Post" or "Free" can mean several things, and the translator guesses. When you add such a string, give its key a note in the repository, beside the base locale file, and commit it with the string:

- For a JSON base file, a sidecar named after it: `messages/en.json` takes `messages/en.context.json`, with a note per key, nested like the locale file or with dotted keys:

    ```json
    { "dialog": { "close": "Verb: closes the dialog" } }
    ```

- For a TypeScript or JavaScript base file, a `// @context Verb: closes the dialog` comment on the line before the key.

`translate` sends each key's note with it. Where the strings can't carry a note, or the note is about the product rather than the code, set it on TolkBot instead:

```shell
npx tolkbot context set dialog.close "Verb: closes the dialog"
npx tolkbot context list
```

A key whose note is already in a sidecar or comment exits `1` with `context_in_file`; change the note in the file it names. After a run, `npx tolkbot context suggestions` lists notes TolkBot suggests for keys its translator found ambiguous; show them to the user before `npx tolkbot context accept <key>` or `npx tolkbot context dismiss <key>`.

### Correcting a translation

When the user says a translation is wrong, write their value with `tolkbot set` instead of editing the file:

```shell
npx tolkbot set common.save --locale nb --value "Lagre" --learn "Lagre, not Spare: it stores a file"
```

It checks the value's placeholders against the source, writes it into the file, and records it as written by a person, so TolkBot keeps it until the source text changes. `--learn` saves a note that later translations follow. The key is named as the dashboard names it, namespace first on a project with a file per namespace.

To apply several corrections in one command, pass a JSON array of `{ "key", "locale", "value" }` objects (`"learn"` and `"force"` are optional, and `--locale` sets a default locale for entries that omit it) via `--file` or `--stdin`:

```shell
npx tolkbot set --file edits.json
npx tolkbot set --stdin --locale nb
```

Every edit is validated atomically before anything is written. If any entry fails, nothing changes, stdout lists every failure under `invalid`, and the command exits `1` with `invalid_rows`.

### Tone and rules for every language

When the user gives a rule for the whole product, record it once, not once per language:

```shell
npx tolkbot learnings add --all-locales --note "Never imply residency status or legal advice"
```

Every translation into every language reads it, languages added later included. `npx tolkbot project show` prints the tone each translation is told (`tone`: a `preset` and its `instructions`, the organization's while `inherited` is `true`). To change it, ask the user first, then run `npx tolkbot project update --tone formal --tone-instructions "<at most 150 characters>"`; `--org-tone` goes back to the organization's. `tone.formality` is how translations address the reader (Sie or du), apart from the tone; `--formality formal|informal|auto` changes it.

A new tone, formality or glossary term applies to translations made from then on; `translate` treats the ones in the files as up to date. To translate a language again with it, run `npx tolkbot translate --dst de --retranslate --dry-run` to see how many keys that sends, ask the user (it spends credits for every key), then run it without `--dry-run`. Keys a person locked are left alone.

### Glossary terms

A glossary term tells every translation how to say a word, or to leave it as it is. The project has its own terms, and inherits the organization's, which every project of the organization uses: put a term several apps share there, with `--scope org`.

A term needs no translation for every language. A product term with its meaning (`npx tolkbot glossary create --term tracker --locale en --context "<what it means in this app>"`) gets one word per language the first time TolkBot translates it, and every string uses that word. `glossary show` marks such a word `chosenBy: "tolkbot"`; ask the user before you change it.

```shell
npx tolkbot glossary create --term "TolkBot" --locale en --do-not-translate --scope org
npx tolkbot glossary list --scope org
```

To bring in a terminology list, or to copy one glossary into another, use CSV. Check the file with `--dry-run` first:

```shell
npx tolkbot glossary export --scope org --output glossary.csv
npx tolkbot glossary import glossary.csv --scope org --dry-run
npx tolkbot glossary import glossary.csv --scope org
```

A row that disagrees with a stored term is skipped and listed under `conflicts`; ask the user before running it again with `--replace`. When a row is invalid, nothing is imported and the command exits `1` with `invalid_rows`, listing each one under `invalid`.

## Setup

The CLI runs with `npx tolkbot` and needs Node.js 22.22.0 or later. Nothing else to install.

**No `tolkbot.json`:** the directory isn't linked to a TolkBot project. Ask the user before running `npx tolkbot init`: it links the directory to a TolkBot project, or creates one, and writes `tolkbot.json`. Without the TolkBot GitHub App on the repository (or without a GitHub remote) it creates a CLI-only project from the files in the directory, with `cliOnly: true` in its JSON: `translate` and the other commands work on it, and TolkBot opens no pull requests for it. `npx tolkbot init --agents-file` also adds these instructions to `AGENTS.md`; in a directory that already has `tolkbot.json` it adds only them, with no login. If the user belongs to more than one TolkBot organization, `npx tolkbot org list` shows them; ask which one, then pass it as `npx tolkbot init --org <slug>`. `init`'s JSON names the organization it linked in under `organization`.

**A monorepo:** each app is its own project, with its own `tolkbot.json` in its directory. `npx tolkbot project list` shows the projects of the user's organizations with their repository and directory (`subpath`), and whether the TolkBot GitHub App reaches the repository (`github` is `connected`). Run in the checkout, its `repository` field says whether this repository is connected at all; when `connected` is `false`, `init` creates a CLI-only project, and installing the GitHub App first gets pull requests too; ask the user which they want. To link an app, ask the user first, then run `npx tolkbot init --dir apps/web`: it links the project whose directory holds `apps/web`, or creates one named `<repo>-<directory>` (for example `commorant-native` for `apps/native`; pass `--name <name>` to override it). When that would link a project at the repository root instead, `npx tolkbot project create --dir apps/web` creates the app's own project, and `npx tolkbot init --dir apps/web --project <slug>` links it. `npx tolkbot project show --dir apps/web` shows the linked project's settings.

**Login:** `validate` and `--help` need no login and no network. Every other command needs a token.

- `npx tolkbot auth login` signs in once and stores the token, on the user's machine or a remote one. Without a terminal it opens no browser and prints a JSON line with `url` and `code`. Pass both to the user, who opens the URL in any browser, types the code and approves, and keep the command running: a second line, `"status":"authenticated"`, says it is done. The code lasts ten minutes; on `login_expired` or `login_cancelled`, run it again.
- In CI or a sandbox, set `TOLKBOT_TOKEN` to the contents of `~/.tolkbot/token` from a machine where the user logged in. The token lasts 30 days and acts as the user, so keep it in a secret store.
- `npx tolkbot auth whoami` shows who is logged in and when the token expires.

## Reading the output

Without a terminal, nothing prompts and every command prints JSON on stdout. Warnings go to stderr. Read the JSON instead of parsing text.

`translate --all` prints each language's outcome:

```json
{
    "srcLocale": "en",
    "languages": [
        {
            "dstLocale": "nb",
            "status": "succeeded",
            "keys": 11,
            "failed": 0,
            "written": { "files": 1, "keys": 11 },
            "notApplied": [],
            "error": null
        }
    ]
}
```

`languages` keeps the project's order, whichever language finished first. A language is done when its `status` is `succeeded` or `up-to-date`. Any other status (`failed`, `cancelled`, `timed-out`, `not-started`) means its file is not complete; `error` says why. `failed` counts keys that did not translate, and `notApplied` lists results the file had moved on from, with the reason. `translate` exits `0` only when every language is done.

`validate` prints `valid`, `counts` and `issues`. Each issue has `level` (`error`, `warning`, `info`), `rule`, `message`, `file`, `locale` and `key`. It exits `1` on an error. A language that is still missing keys is a warning, not an error; `--strict` makes warnings fail too.

A failure goes to stderr in one shape:

```json
{
    "error": {
        "code": "not_authenticated",
        "message": "Not logged in.",
        "hint": "Run 'tolkbot auth login', or set $TOLKBOT_TOKEN for CI."
    }
}
```

Branch on `code`; codes are added, never renamed. `hint` says what to do next, or is `null`. The exit code says which kind of failure it was:

| Exit | Meaning                                                  | What to do                                                                       |
| ---- | -------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `0`  | Success                                                  |                                                                                  |
| `1`  | The command ran and the result is a failure              | Read `code` and `hint`. `validate` and `translate` also print a report on stdout |
| `2`  | Usage: a wrong flag, or a choice with no safe default    | Fix the command, or ask the user to choose                                       |
| `3`  | Not logged in, the token expired, or not allowed         | Ask the user to log in (`npx tolkbot auth login`), or for access                 |
| `4`  | Billing: no subscription, out of credits, payment failed | Tell the user. Don't retry                                                       |
| `5`  | Could not reach TolkBot                                  | Retry once, then tell the user                                                   |

## More

- Every command, flag and JSON shape: https://docs.tolkbot.ai/docs/cli-commands
- The agent guide, with every error code: https://docs.tolkbot.ai/docs/for-agents
- Every docs page as one Markdown file: https://docs.tolkbot.ai/llms-full.txt
- `npx tolkbot <command> --help`
- A bug in TolkBot or this skill: https://github.com/tolkbot/tolkbot/issues. An error with the code `internal` is one; its hint says so.
